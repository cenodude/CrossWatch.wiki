# Webhook Scrobbling (Plex, Emby, Jellyfin)

Real-time, low-noise scrobbling from your media server to Trakt. Works with **Plex (via Webhooks; Plex Pass)**, **Emby (Webhook plugin; Emby Premiere)**, and **Jellyfin (Webhook plugin)**. Smart rules smooth noisy events so Trakt stays clean.

---
## What it does
- Listens on three URLs:  
  - **Plex →** `http://YOUR_HOST:8787/webhook/plextrakt`  
  - **Jellyfin →** `http://YOUR_HOST:8787/webhook/jellyfintrakt`  
  - **Emby →** `http://YOUR_HOST:8787/webhook/embytrakt`
- Maps server events to Trakt: **play/resume → start**, **pause → pause**, **stop → stop**.
- Stabilizes progress: debounces quick pauses, clamps small regress jumps, and demotes sketchy **STOP** events to **PAUSE** until you’re really done.  
  Defaults — pause debounce **5s**, suppress **start ≥99%**, demote **STOP <80%**, hard **STOP @95%+**, regress tolerance **5%**.

---
## Quick start
1. **Link Trakt in CrossWatch** (Settings → Authentication → Trakt). Tokens auto-refresh.
2. **Enable “Webhook” mode** in CrossWatch → Settings → **Scrobble → Webhook**.
3. **Copy the endpoints** shown in the UI and paste them into your server:
   - **Plex**: *Plex Account → Webhooks* (Plex Pass required).
   - **Jellyfin**: see **Configure Jellyfin** below.
   - **Emby**: see **Configure Emby** below.

> **User filters (Jellyfin/Emby):** Prefer whitelisting users in the server’s Webhook/Notification settings. CrossWatch also supports an optional username allow‑list, but source‑side filtering is cleaner.

---
## Configure Jellyfin → `/webhook/jellyfintrakt`
Requires the **Webhook** plugin.
**Steps (Server Dashboard):**  
1. **Dashboard → Plugins → Webhook → Add Generic Destination**  
2. **Webhook URL:** `http://<your-crosswatch-host>/webhook/jellyfintrakt`  
3. **Notification types (enable):**
   - Playback Start
   - Playback Stop
   - *(Optional)* Playback Progress — only if you want mid‑play updates.
4. **Users:** select the Jellyfin user(s) to scrobble.
5. **Send all properties (ignores template):** **ON** (recommended).
6. **Request headers:** add one header — **Content-Type: application/json**
7. **Save**.

Jellyfin will POST a JSON body per event.

---
## Configure Emby → `/webhook/embytrakt`
Requires the **Webhook** plugin and **Emby Premiere**.
**Steps (Server Dashboard):**  
1. **Dashboard → Plugins → Catalog → Webhook** (install/enable if needed)  
2. **Dashboard → Plugins → Webhook → Add Destination**  
3. **Webhook URL:** `http://<your-crosswatch-host>/webhook/embytrakt`  
4. **Events (enable):**
   - Playback Start
   - Playback Stop
   - *(Optional)* Playback Progress — mid‑play updates; not required.
5. **Users:** select the Emby user(s) to scrobble.
6. **Headers:** **Content-Type: application/json**
7. **Save**.

Emby will POST a JSON body per event.

---
## UI fields

### Endpoints
- Three boxes (Plex/Jellyfin/Emby) with **Copy**. Paste each into its server’s webhook config.

### Filters (Plex only)
- **Username whitelist** – only scrobble events from listed Plex usernames.  
- **Server UUID** – restrict to one Plex server. **Fetch** can auto-fill it from incoming events.
- **Auto-remove from Plex Watchlist** – When you finish a movie (STOP at or above your threshold), CrossWatch will automatically remove that title from your Plex Watchlist. It’s Plex-only and currently movies-only. It honors your Plex filters (username/server). If the movie isn’t on your Watchlist, nothing happens—your Plex library and other services remain untouched.

### Advanced
- **Pause debounce (s)** – ignore back-to-back pauses (default **5**).  
- **Suppress start @ (%)** – skip “start” when progress is already near the end (default **99**).  
- **Regress tol (%)** – ignore small position jumps backward (default **5**).  
- **Stop pause ≥ (%)** – treat STOP as PAUSE below this progress (default **80**).  
- **Force stop @ (%)** – always STOP at/after this progress (default **95**).

### Optional: Plex signature check
- If you configure a **webhook secret**, CrossWatch verifies Plex’s `X-Plex-Signature`. Leave blank to accept unsigned payloads.

---
## ID handling (why Trakt finds the right item)
- **Plex:** reads GUIDs in payload (IMDb/TMDb/TVDb). If missing, falls back to **Trakt title+year** search; episodes can resolve via **show IDs** and episode numbers.
- **Jellyfin:** uses `ProviderIds` (and common flattened keys like `Provider_tmdb/imdb/tvdb` if present). Episodes carry season/episode; show‑scoped resolution is supported.
- **Emby:** same approach as Jellyfin — reads `ProviderIds` and episode context when available; falls back to title+year when IDs are missing.

---
## Expected behavior
- **Near the end?** A “start” at 99% is ignored.  
- **Tiny backtracks?** Regressions are clamped to avoid flip‑flopping.  
- **Trigger-happy remotes?** Rapid pause/unpause is debounced.  
- **Weird STOPs?** Below 80% (or until 95%), many STOPs are treated as PAUSE to avoid accidental completions.

---
## Troubleshooting
- **Nothing happens:** Ensure **Scrobble → mode = Webhook** is enabled and Trakt auth is valid.
- **Plex firing from the wrong server:** Set **Server UUID** (or hit **Fetch**) in the Plex Filters box.
- **Wrong item on Trakt:** Make sure your server sends external IDs. Plex can fall back to search; Jellyfin/Emby should provide `ProviderIds`.
- **Signature error (Plex):** Either clear the secret in CrossWatch or ensure it matches Plex’s signing secret.

---
## Notes
- **Plex Pass** is required for Plex Webhooks. No Plex Pass? Use the **Watcher** instead.
- **Emby Premiere** is required for Emby Webhooks. No Premiere? Use the **Watcher** instead.
- For Jellyfin/Emby, user filtering is best configured **in the server’s Webhook/Notification settings**.
