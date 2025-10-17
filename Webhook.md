# Webhook Scrobbling (Plex, Emby, Jellyfin)

Real-time, low-noise scrobbling from your media server to Trakt. Works with **Plex (via Webhooks; Plex Pass)** and **Jellyfin**. Smart rules smooth noisy events so Trakt stays clean.

---
## What it does
- Listens on two URLs:  
  - **Plex →** `http://YOUR_HOST:8787/webhook/plextrakt`  
  - **Jellyfin →** `http://YOUR_HOST:8787/webhook/jellyfintrakt`
  - **Emby→** `http://YOUR_HOST:8787/webhook/embytrakt`
- Maps server events to Trakt: **play/resume → start**, **pause → pause**, **stop → stop**. :contentReference[oaicite:0]{index=0} :contentReference[oaicite:1]{index=1}
- Stabilizes progress: debounces quick pauses, clamps regress jumps, and demotes sketchy **STOP** events to **PAUSE** until you’re really done. Defaults: pause debounce **5s**, suppress **start ≥99%**, demote **STOP <80%**, hard **STOP @95%+**, regress tolerance **5%**. :contentReference[oaicite:2]{index=2} :contentReference[oaicite:3]{index=3}

---
## Quick start
1. **Link Trakt in CrossWatch** (Settings → Authentication → Trakt). Tokens auto-refresh. :contentReference[oaicite:4]{index=4}
2. **Enable “Webhook” mode** in CrossWatch → Settings → **Scrobble → Webhook** (toggle at the top).
3. **Copy the endpoints** shown in the UI:
   - **Plex**: paste the Plex URL into *Plex Account → Webhooks* (Plex Pass required).
   - **Jellyfin and Emby*: read Configure Jellyfin/Emby below

> **Jellyfin and Emby user filters:** do your **whitelisting in Jellyfin’s or Emby Webhook settings** (recommended). CrossWatch will also honor an optional username allow-list if you set it, but server-side filtering is cleaner. :contentReference[oaicite:5]{index=5}

---
## Configure Jellyfin → /webhook/jellyfintrakt
Requires the **Webhook** plugin.
**Steps (Server Dashboard):**  
1. **Dashboard → Plugins → Webhook → Add Generic Destination**  
2. **Webhook URL:**  
   `http://<your-crosswatch-host>/webhook/jellyfintrakt`  
3. **Notification types (enable):**
   - *Playback Start*
   - *Playback Stop*
   - *(Optional)* Playback Progress — only if you want mid‑play updates; not required for scrobbling.
4. **Users:** select the Jellyfin user(s) to scrobble.
5. **Send all properties (ignores template):** **ON** (recommended).
6. **Request headers:** add one header  
   - **Key:** `Content-Type`  
   - **Value:** `application/json`
7. **Save**.

That’s it — Jellyfin will POST a JSON body per event.

---
## UI fields

### Endpoints
- Three boxes (Plex/Jellyfin/Emby) with **Copy**. Paste each into its server’s webhook config.

### Filters (Plex only)
- **Username whitelist** – only scrobble events from listed Plex usernames.  
- **Server UUID** – restrict to one Plex server. **Fetch** can auto-fill it from incoming events. :contentReference[oaicite:6]{index=6}

### Advanced
- **Pause debounce (s)** – ignore back-to-back pauses (default **5**).  
- **Suppress start @ (%)** – skip “start” when progress is already near the end (default **99**).  
- **Regress tol (%)** – ignore small position jumps backward (default **5**).  
- **Stop pause ≥ (%)** – treat STOP as PAUSE below this progress (default **80**).  
- **Force stop @ (%)** – always STOP at/after this progress (default **95**). :contentReference[oaicite:7]{index=7} :contentReference[oaicite:8]{index=8}

### Optional: Plex signature check
- If you configure a **webhook secret**, CrossWatch will verify Plex’s `X-Plex-Signature`. Leave blank to accept unsigned payloads. :contentReference[oaicite:9]{index=9}

---
## ID handling (why Trakt finds the right item)
- **Plex:** reads GUIDs from the payload (IMDb/TMDb/TVDb). If missing, it tries a **Trakt title+year search**, and for episodes can resolve using the **show’s IDs**; there’s a last-chance **episode search by show ID**. :contentReference[oaicite:10]{index=10}
- **Jellyfin:** uses `ProviderIds` (and even flat `Provider_tmdb/imdb/tvdb` if that’s what your server sends). Episodes include season/episode numbers; it will build show-scoped bodies when needed. :contentReference[oaicite:11]{index=11}

---
## Expected behavior
- **Near the end?** A “start” at 99% is ignored.  
- **Tiny backtracks?** Progress regression is clamped to avoid flip-flopping.  
- **Trigger-happy remotes?** Rapid pause/unpause is debounced.  
- **Weird STOPs?** Below 80% (or <95%) many STOPs are treated as PAUSE to avoid accidental completions. :contentReference[oaicite:12]{index=12} :contentReference[oaicite:13]{index=13}

---
## Troubleshooting
- **Nothing happens:** Check that **Scrobble → mode = Webhook** and **Enabled** is on. Verify Trakt client ID/token are set. :contentReference[oaicite:14]{index=14}
- **Plex firing from the wrong server:** Set **Server UUID** (or hit **Fetch**) in the Plex Filters box. :contentReference[oaicite:15]{index=15}
- **Wrong item on Trakt:** Ensure your server sends proper external IDs. Plex will fall back to search; Jellyfin should include `ProviderIds`. :contentReference[oaicite:16]{index=16} :contentReference[oaicite:17]{index=17}
- **Signature error (Plex):** Either remove the secret in CrossWatch or make sure it matches what Plex signs with. :contentReference[oaicite:18]{index=18}

---
## Notes
- **Plex Pass** is required for Plex Webhooks. No Plex Pass? Use the **Watcher** instead. 
- **Emby Premiere** is required for Emby Webhooks. No Premiere? Use the **Watcher** instead. 
- Jellyfin and Emby user filtering is best configured **in Webhook/Notification** settings (source of truth). :contentReference[oaicite:19]{index=19}
