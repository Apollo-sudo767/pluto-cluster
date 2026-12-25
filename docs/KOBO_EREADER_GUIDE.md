# 📚 Kobo Clara E-Reader Backend Guide (Kavita + Shelfmark + Kapowarr)

This guide covers the complete e-book and comic backend running in the `media` namespace on the **Pluto Cluster**, sharing the exact same UniFi UNAS Pro 4 NFS storage (`media-storage` PVC) used by Jellyfin and the `*arr` stack.

---

## 🏛️ Architecture Overview

```text
                       ┌──────────────────────────────────────┐
                       │   Cloudflare Tunnel (apollan.cc)     │
                       └────┬─────────────┬──────────────┬────┘
                            │             │              │
                 books.apollan.cc   book-requests.    comics.apollan.cc
                (kavita.apollan.cc)   apollan.cc     (kapowarr.apollan.cc)
                            │      (shelfmark.*)         │
                            ▼             ▼              ▼
                  ┌──────────────────┐ ┌───────────┐ ┌──────────┐
                  │ Kavita + Nginx   │ │ Shelfmark │ │ Kapowarr │
                  │ (Kobo Sync +     │ │ (Books)   │ │ (Comics) │
                  │  kepubify + OPDS)│ └─────┬─────┘ └────┬─────┘
                  └────────┬─────────┘       │            │
                           │                 ▼            ▼
                           │       ┌─────────────────────────────┐
                           │       │ Prowlarr + qBittorrent VPN  │
                           │       │  (Direct + Torrent Sources) │
                           │       └──────────────┬──────────────┘
                           │                      │
                           ▼                      ▼
                 ┌──────────────────────────────────────────┐
                 │  UniFi UNAS Pro 4 NFS (`media-storage`)  │
                 │   ├── /media/books      (EPUB/PDF)       │
                 │   ├── /media/comics     (CBZ/CBR)        │
                 │   └── /media/downloads  (Shared Staging) │
                 └──────────────────────────────────────────┘
                                       ▲
                                       │ Wi-Fi Kobo Sync (HTTPS)
                             ┌─────────┴─────────┐
                             │    Kobo Clara     │
                             └───────────────────┘
```

### Services Deployed (`apps/books/`)

| App | Purpose | Primary URL (Alias) | Internal Service | Storage Mounts |
| :--- | :--- | :--- | :--- | :--- |
| **Kavita** | Book & comic library + native Kobo Sync (auto-converts EPUB ➔ KEPUB & CBZ for Kobo) | `https://books.apollan.cc` (`kavita.apollan.cc`) | `http://kavita.media.svc.cluster.local:80` | `/books`, `/comics`, `/media`, `/kavita/config` (10Gi) |
| **Shelfmark** | On-demand book request & download hub (direct sources + Prowlarr/qBittorrent) | `https://book-requests.apollan.cc` (`shelfmark.apollan.cc`) | `http://shelfmark.media.svc.cluster.local:8084` | `/books`, `/downloads`, `/media`, `/config` (5Gi) |
| **Kapowarr** | Comic volume tracker & downloader (GetComics DDL + qBittorrent) | `https://comics.apollan.cc` (`kapowarr.apollan.cc`) | `http://kapowarr.media.svc.cluster.local:5656` | `/comics`, `/downloads`, `/app/temp_downloads` (local `emptyDir`), `/app/db` (5Gi) |
| **slskd (Soulseek + VPN)** | Peer-to-peer book source for Shelfmark via Gluetun Surfshark VPN | Internal only (SSH port-forward `:5030`) | `http://slskd.media.svc.cluster.local:5030` | `/downloads/slskd`, `/books` (read-only share), `/app` (5Gi) |
| **kavita-autosort** | CronJob (`*/30 * * * *`) auto-sorting books into Promoted Genre & Series Collections via Kavita API + Open Library | N/A (background job) | Calls `kavita:80` | `/kavita-config` (RO), `/books` (RO), `/media/.kavita-autosort-cache.json` |

> [!NOTE]
> All three deployments run in `namespace: media`, mount the existing `media-storage` `ReadWriteMany` PVC, keep their SQLite config databases on `local-path`, and are pinned to `hydra`/`styx` (never `pluto`).
> Kavita includes an `nginx:alpine` sidecar listening on port `80` and proxying to `127.0.0.1:5000` so Kavita trusts `X-Forwarded-Proto: https` and `Host` headers from `cloudflared` automatically without manual `KnownProxies` IP tuning.

---

## 1. Cloudflare DNS Records

In the **Cloudflare Dashboard** for `apollan.cc` ➔ **DNS ➔ Records**, add CNAME records pointing to your existing `pluto-cluster` tunnel target (`<TUNNEL_ID>.cfargotunnel.com`, **Proxied / Orange Cloud ON**) for each hostname (skip if you already have a wildcard `*` CNAME to the tunnel):

- `books`
- `kavita`
- `book-requests`
- `shelfmark`
- `comics`
- `kapowarr`

---

## 2. Verify Deployment on the Cluster

Once pushed to `main`, Flux reconciles `./apps` and `./infrastructure` within 1 minute:

```bash
# Force immediate Flux reconciliation (optional):
flux reconcile kustomization infrastructure --with-source
flux reconcile kustomization apps --with-source

# Verify pods and PVCs in the media namespace:
kubectl get pods,pvc,svc -n media -o wide
```

---

## 3. Configure Kavita (`https://books.apollan.cc`)

1. Open **`https://books.apollan.cc`** and create your Admin account.
2. **Set the Public Hostname (Required for Kobo Sync)**:
   - Go to **Server Settings ➔ General (Basic)**.
   - Set **Hostname** to `https://books.apollan.cc` (no trailing slash) and save.
3. **Add Libraries**:
   - Go to **Server Settings ➔ Libraries ➔ Add Library**:
     - **Books**: Type = `Book` (or `Light Novel`), Folder = `/books`
     - **Comics**: Type = `Comic`, Folder = `/comics`
   - Enable **Folder Watching** on both libraries so newly downloaded books/comics appear automatically without manual scans.
4. **Configure Kobo Sync**:
   - Click your user profile ➔ **Account ➔ Kobo Sync**.
   - Choose which libraries/collections/reading lists should sync to your Kobo (enabling **On Deck** and syncing a **Reading List** or **Collection** keeps the device tidy as your library grows).
   - Copy your personal **Kobo Sync URL** — it looks like:
     ```text
     https://books.apollan.cc/kobo/<YOUR_AUTH_KEY>
     ```

---

## 4. Pair Your Kobo Clara (Native Wireless Kobo Sync)

No jailbreak or custom firmware is required — this uses the Kobo Clara's built-in sync engine:

1. Connect your **Kobo Clara** to your computer via USB and tap **Connect** on the e-reader.
2. Open the mounted Kobo drive and navigate to the hidden folder:
   - macOS (press `Cmd + Shift + .` in Finder to show hidden files): `/Volumes/KOBOeReader/.kobo/Kobo/`
3. Open **`Kobo eReader.conf`** in a plain text editor.
4. Find the `[OneStoreServices]` section and replace the `api_endpoint` line with your Kavita Kobo Sync URL:
   ```ini
   [OneStoreServices]
   api_endpoint=https://books.apollan.cc/kobo/<YOUR_AUTH_KEY>
   ```
   *(Make sure it starts with `https://` and has no trailing slash.)*
5. Save the file, safely eject your Kobo Clara, connect to Wi-Fi, and tap **Sync**.

### What Works Automatically
- **EPUB ➔ KEPUB**: Kavita uses its bundled `kepubify` binary to convert EPUBs on the fly for faster page turns, native Kobo reading stats, and intra-chapter progress sync.
- **CBZ/CBR Comics**: Kavita converts comic archives on the fly for your Kobo screen during Kobo Sync.
- **2-Way Sync**: Reading progress, highlights/annotations, and ratings sync back to Kavita; Kavita Collections and Reading Lists appear as tags/collections on your Kobo.
- **Store Pass-Through**: Leaving **Forward to Kobo** enabled in Kavita's Kobo Sync settings keeps official Kobo Store purchases working alongside your self-hosted library.
- **Optional KOReader**: If you ever install KOReader on your Kobo Clara, point its OPDS catalog to Kavita's OPDS URL found under **Account ➔ 3rd Party Clients**.

---

## 5. Configure Shelfmark — Book Requests (`https://book-requests.apollan.cc`)

1. Open **`https://book-requests.apollan.cc`**.
2. Direct download sources work out of the box and save directly to `/books` (which is `/media/books` on the UNAS Pro 4 — immediately picked up by Kavita).
3. **Optional — Connect Your Existing Prowlarr & qBittorrent VPN Stack**:
   - In Shelfmark **Settings**:
     - **Prowlarr URL**: `http://prowlarr.media.svc.cluster.local:9696`
     - **Prowlarr API Key**: Found in `https://prowlarr.apollan.cc` ➔ **Settings ➔ General**.
     - **Download Client (qBittorrent)**:
       - URL: `http://qbittorrent.media.svc.cluster.local:8080`
       - Category: `books`
       - Because both `qbittorrent` and `shelfmark` mount `/media/downloads` at `/downloads`, completed torrents move/hardlink straight into `/books` with zero path-mapping hacks.

---

## 6. Configure Kapowarr — Comic Requests (`https://comics.apollan.cc`)

1. Open **`https://comics.apollan.cc`**.
2. **Add a Free ComicVine API Key (Required for Search/Metadata)**:
   - Create a free account at [comicvine.gamespot.com/api](https://comicvine.gamespot.com/api/) and copy your API key.
   - Paste it into Kapowarr **Settings ➔ General ➔ ComicVine API Key** and save.
3. **Add Your Comics Root Folder**:
   - Go to **Settings ➔ Media Management ➔ Root Folders** ➔ Add `/comics`.
   - Recommended: Enable **Convert to `.cbz`** under **Settings ➔ Media Management** so comics always land in clean `.cbz` archives for Kavita & Kobo Sync.
4. **Download Sources**:
   - **GetComics (Direct Downloads)**: Works out of the box — search any comic volume, click **Add Volume**, and hit **Search Monitored** / **Manual Search**.
   - **Optional — qBittorrent**: Under **Settings ➔ Download Clients**, add qBittorrent at `http://qbittorrent.media.svc.cluster.local:8080` with category `comics` (both pods share `/downloads` cleanly).

---

## 7. Configure slskd (Soulseek + VPN) for Shelfmark

`slskd` runs behind its own Gluetun Surfshark WireGuard VPN sidecar (routed via Switzerland, separate from qBittorrent's Netherlands tunnel) and stays internal-only (not exposed publicly).

1. **Open `slskd` locally via SSH port-forward (`http://localhost:5030`)**:
   ```bash
   ssh -t -L 5030:127.0.0.1:5030 apollo@100.111.24.38 "sudo kubectl port-forward -n media svc/slskd 5030:5030"
   ```
   - Default first-run login: `slskd` / `slskd`.
2. **Configure Soulseek credentials & API key** in `slskd` (**Options ➔ YAML**):
   - Set a Soulseek `username` & `password` (Soulseek creates accounts automatically on first login — just pick a unique username and password!).
   - Under `web.authentication`, change the web UI password and add an `api_keys` entry with `role: "administrator"` (any 16+ char secret string), then save & restart `slskd`.
3. **Connect `slskd` in Shelfmark (`https://book-requests.apollan.cc`)**:
   - Go to **Settings ➔ Soulseek (slskd)**:
     - Toggle **Enable Soulseek source** **ON**
     - **slskd URL**: `http://slskd.media.svc.cluster.local:5030`
     - **API Key**: paste your `slskd` API key
     - **Downloads Path**: `/downloads/slskd`
     - Click **Test Connection** ➔ **Save**.
