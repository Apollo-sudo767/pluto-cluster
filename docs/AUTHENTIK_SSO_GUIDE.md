# 🔐 Authentik SSO & Proxy Outpost Guide (`auth.apollan.cc`)

**Authentik** (2025.10+ PostgreSQL-only, no Redis required) runs in `namespace: infrastructure` at **`https://auth.apollan.cc`** (replacing Pocket ID) and automatically provisions **14 applications** via GitOps Blueprints (`infrastructure/authentik/blueprints.yaml`).

---

## 1. Architecture Overview

- **Admin & Infrastructure Apps (Proxy SSO via Embedded Outpost):**
  `cloudflared` routes public requests directly to `authentik-server.infrastructure.svc.cluster.local:9000`, which verifies Authentik SSO + MFA + membership in **`authentik Admins`** and reverse-proxies to the internal ClusterIP Service. Internal cluster traffic (`Shelfmark → Prowlarr/qBittorrent`, `Radarr/Sonarr → qBittorrent`, `Jellyseerr → Radarr/Sonarr`) stays direct over ClusterIP and is never affected.
  - `https://prowlarr.apollan.cc` (Prowlarr)
  - `https://radarr.apollan.cc` (Radarr)
  - `https://sonarr.apollan.cc` (Sonarr)
  - `https://torrents.apollan.cc` / `https://qbittorrent.apollan.cc` (qBittorrent)
  - `https://comics.apollan.cc` / `https://kapowarr.apollan.cc` (Kapowarr)
  - `https://home.apollan.cc` (Homepage — Solar Fleet HUD)
  - `https://k8s.apollan.cc` (Headlamp Kubernetes Dashboard)

- **Native OIDC Apps (Direct `cloudflared` routing — preserves Kobo Sync, TV/mobile apps & Matrix federation):**
  - **Kavita** (`https://books.apollan.cc`, `https://kavita.apollan.cc`)
  - **Shelfmark** (`https://book-requests.apollan.cc`, `https://shelfmark.apollan.cc`)
  - **Jellyfin** (`https://jellyfin.apollan.cc`, `https://jellyfin2.apollan.cc`, `https://styx.apollan.cc`)
  - **Jellyseerr / Seerr** (`https://requests.apollan.cc`, `https://jellyseerr.apollan.cc`)
  - **Matrix / Tuwunel** (`https://matrix.apollan.cc`, `https://chat.apollan.cc`)

- **Intentionally Direct (Incompatible with SSO/Proxy):**
  - `joplin.apollan.cc`, `zotero.apollan.cc`, `rtc.apollan.cc`, `slskd` (internal VPN only), game servers.

---

## 2. Cloudflare DNS Records

`auth.apollan.cc` already exists (reused from Pocket ID). Add **2 new Proxied CNAMEs** in Cloudflare DNS pointing to `17984f9e-b81c-4884-ace1-5347716a0928.cfargotunnel.com`:
- `home` → `home.apollan.cc`
- `k8s` → `k8s.apollan.cc`

---

## 3. Initial Admin Setup (`akadmin`)

1. Open **`https://auth.apollan.cc/if/flow/initial-setup/`** to set your `akadmin` email & password (and enroll a passkey/TOTP authenticator!).
2. Verify all Blueprints applied cleanly under **Admin Interface ➔ System ➔ Blueprints** (`Pluto Cluster - Apps, OIDC, Proxy Outpost & RBAC` should show **Applied**).
3. Assign users into the 4-tier RBAC hierarchy under **Directory ➔ Groups**:
   - **`authentik Admins`** *(Tier 0 — break-glass superuser)*: `akadmin` **only** (full Authentik superuser).
   - **`Cluster Admins`** *(Tier 1 — cluster owner)*: Apollo (`root` / `librarian`) — all apps including **Headlamp K8s (`k8s.apollan.cc`)**, without Authentik superuser.
   - **`Co-Admins`** *(Tier 2 — server co-hosts)*: `rockslide` — Homepage, read-only Headlamp K8s (`k8s.apollan.cc`), `*arr` / qBittorrent / Kapowarr, & Media apps (**blocked** from Authentik Admin / user management).
   - **`Media Users`** *(Tier 3 — friends & family)*: Books (Kavita), Shelfmark, Jellyfin, Jellyseerr, and Matrix only.

---

## 4. Wiring the 5 Native OIDC Apps

Every OIDC Provider's auto-generated **Client ID** and **Client Secret** is found in Authentik under **Admin Interface ➔ Applications ➔ Providers ➔ `<App> OIDC`**.

### A. Kavita (`https://books.apollan.cc`)
1. Go to **Server Settings ➔ OIDC** (or **3rd Party Clients ➔ OpenID Connect**):
   - **Authority / Discovery URL**: `https://auth.apollan.cc/application/o/kavita/.well-known/openid-configuration`
   - **Client ID** & **Client Secret**: from Authentik `Kavita OIDC`
   - Enable **Auto Login** (optional) and **Provision Accounts** (assign default `Download` role + `Book`/`Comic` libraries).
2. Existing Kobo Sync URLs (`/Kobo/<AuthKey>`) continue working without any changes.

### B. Shelfmark (`https://book-requests.apollan.cc`)
1. Go to **Settings ➔ Security ➔ Authentication Method ➔ OIDC**:
   - **Discovery URL**: `https://auth.apollan.cc/application/o/shelfmark/.well-known/openid-configuration`
   - **Client ID** & **Client Secret**: from Authentik `Shelfmark OIDC`
   - **Scopes**: `openid email profile`
   - **Group Claim**: `groups`
   - **Admin Group**: `authentik Admins`
   - Enable **Auto-Provision Users** ➔ **Test Connection** ➔ **Save**.

### C. Jellyfin (`https://jellyfin.apollan.cc` & `https://jellyfin2.apollan.cc`)

#### Option 1 — Web OIDC (`SSO-Auth` Plugin)
1. Go to **Dashboard ➔ Plugins ➔ Repositories** and add the official SSO-Auth repo:
   `https://raw.githubusercontent.com/9p4/jellyfin-plugin-sso/manifest-release/manifest.json`
2. Install **SSO-Auth** from the Catalog and restart Jellyfin.
3. Under **Plugins ➔ SSO-Auth ➔ OpenID Connect**:
   - **Provider Name**: `authentik`
   - **OID Endpoint**: `https://auth.apollan.cc/application/o/jellyfin/`
   - **Client ID** & **Client Secret**: from Authentik `Jellyfin OIDC`
   - **Enabled**: Checked
   - **Enable Authorization**: Checked
   - **Roles**: `Media Users`, `Co-Admins`, `Cluster Admins`, `authentik Admins` | **Admin Roles**: `Cluster Admins`, `authentik Admins`
   - **Role Claim**: `groups`
4. Add a login button under **Dashboard ➔ General ➔ Branding ➔ Login Disclaimer** pointing to `/sso/OID/start/authentik`.

#### Option 2 — Native TV / Mobile Apps via Authentik LDAP Outpost (`LDAP Authentication` Plugin)
The Blueprint (`infrastructure/authentik/blueprints.yaml`) automatically provisions `pluto-ldap-authentication-flow`, `Jellyfin LDAP` (`dc=ldap,dc=apollan,dc=cc`), `LDAP Searchers`, and `Pluto LDAP Outpost`, served internally at **`authentik-ldap.infrastructure.svc.cluster.local:389`** (`infrastructure/authentik/ldap-outpost.yaml`).

1. **Create the Outpost Token Secret (one-time):**
   - In Authentik, go to **Applications ➔ Outposts ➔ Pluto LDAP Outpost ➔ View Deployment Info** and copy the **`AUTHENTIK_TOKEN`**.
   - Create the cluster secret (never commit tokens to Git):
     ```bash
     kubectl -n infrastructure create secret generic authentik-ldap-secret \
       --from-literal=AUTHENTIK_TOKEN='PASTE_OUTPOST_TOKEN_HERE'
     kubectl -n infrastructure rollout restart deploy/authentik-ldap-outpost
     ```
2. **Create the LDAP Bind Service Account (one-time):**
   - In Authentik, go to **Directory ➔ Users ➔ Create Service Account**:
     - **Username**: `ldap-service`
     - **Create group**: Unchecked → add `ldap-service` to the **`LDAP Searchers`** group.
     - Copy the generated **App Password** (keep `Expiring` unchecked so Jellyfin never loses LDAP search access).
   - Grant directory search permission:
     - Go to **Applications ➔ Providers ➔ Jellyfin LDAP ➔ Permissions ➔ User Object Permissions ➔ Assign to users** → select `ldap-service` → check **`Search full LDAP directory`**.
3. **Configure Jellyfin's `LDAP Authentication` Plugin:**
   - Install **LDAP Authentication** from **Dashboard ➔ Plugins ➔ Catalog** (official Jellyfin repo) and restart Jellyfin.
   - Under **Dashboard ➔ Plugins ➔ LDAP Authentication**:

   | Field | Value |
   | :--- | :--- |
   | **LDAP Server** | `authentik-ldap.infrastructure.svc.cluster.local` |
   | **LDAP Port** | `389` |
   | **Secure LDAP / StartTLS** | Unchecked (internal ClusterIP traffic only) |
   | **LDAP Bind User** | `cn=ldap-service,ou=users,dc=ldap,dc=apollan,dc=cc` |
   | **LDAP Bind User Password** | *(generated `ldap-service` password from step 2)* |
   | **LDAP Base DN for searches** | `dc=ldap,dc=apollan,dc=cc` |
   | **LDAP Search Filter** | `(\|(memberOf=cn=Media Users,ou=groups,dc=ldap,dc=apollan,dc=cc)(memberOf=cn=Co-Admins,ou=groups,dc=ldap,dc=apollan,dc=cc)(memberOf=cn=Cluster Admins,ou=groups,dc=ldap,dc=apollan,dc=cc)(memberOf=cn=authentik Admins,ou=groups,dc=ldap,dc=apollan,dc=cc))` |
   | **LDAP Admin Base DN** | `dc=ldap,dc=apollan,dc=cc` |
   | **LDAP Admin Filter** | `(\|(memberOf=cn=Cluster Admins,ou=groups,dc=ldap,dc=apollan,dc=cc)(memberOf=cn=authentik Admins,ou=groups,dc=ldap,dc=apollan,dc=cc))` |
   | **LDAP Search Attributes** | `cn, mail` |
   | **LDAP Uid Attribute** | `cn` |
   | **LDAP Username Attribute** | `cn` |
   | **Allow Password Change** | Unchecked (users change passwords in Authentik) |
   | **Enable User Creation** | Checked |

   - Click **Save & Test LDAP Server Settings** — every Apple TV, Roku, Android TV, Swiftfin, and mobile client can now log in directly with Authentik credentials, and **Seerr** (`requests.apollan.cc`) automatically accepts those exact accounts via Jellyfin sign-in or native OIDC.

### D. Jellyseerr / Seerr (`https://requests.apollan.cc`)
- Users signing into Jellyfin via Authentik can already sign into Jellyseerr seamlessly via Jellyfin auth, **or** enable Seerr's native OIDC in `/app/config/settings.json` with issuer `https://auth.apollan.cc/application/o/jellyseerr/`.

### E. Matrix / Tuwunel (`https://matrix.apollan.cc`)
- In `apps/matrix/configmap.yaml` (`tuwunel.toml`), add the upstream OIDC provider block referencing `https://auth.apollan.cc/application/o/matrix/` with the `Matrix Tuwunel OIDC` Client ID & Secret (mounted from a Kubernetes Secret — never commit secrets to `configmap.yaml`).
- **Note:** Before disabling password login on Matrix, verify existing users' `preferred_username` in Authentik matches their existing Matrix localpart so E2EE keys remain intact.

---

## 5. Remove Double-Login on Proxy-Protected `*arr` Apps (Recommended)

Once you confirm `prowlarr.apollan.cc`, `radarr.apollan.cc`, and `sonarr.apollan.cc` redirect cleanly through Authentik SSO:
- In **Prowlarr / Radarr / Sonarr ➔ Settings ➔ General ➔ Security**:
  - Change **Authentication** from `Forms` to **`External`** (or **Authentication Required**: `Disabled for Local Addresses`).
  - Now you only log in once via Authentik instead of typing a second password!
