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
- **Auto-remove from Watchlist** – When you finish a movie (STOP at or above your threshold), CrossWatch will automatically remove that title from your Watchlist. It’s currently movies-only. It honors your filters (username/server). If the movie isn’t on your Watchlist, nothing happens—your libraries and other services remain untouched.

---
## Quick start
1. **Link Trakt in CrossWatch** (Settings → Authentication → Trakt). Tokens auto-refresh.
2. **Enable “Webhook” mode** in CrossWatch → Settings → **Scrobble → Webhook**.
3. **Auto-remove from Watchlist** – Enable or disable. CrossWatch will automatically remove that title from your Watchlist. 
4. **Copy the endpoints** shown in the UI and paste them into your server:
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
  _- Playback Progress — mid‑play updates;_ optional, as this will increase network traffic
4. **Users:** select the Jellyfin user(s) to scrobble.
5. **Send all properties (ignores template):** **ON** (recommended).
6. **Request headers:** add one header — **Content-Type: application/json**
7. **Save**.

Jellyfin will POST a JSON body per event.

---
## Configure Emby → `/webhook/embytrakt`
Requires the **Webhook** plugin and **Emby Premiere**. Please **Don’t use the Emby webhook; use the watcher instead.** The webhook currently doesn’t work.
**Steps (Server Dashboard):**  
1. **Dashboard → Plugins → Catalog → Webhook** (install/enable if needed)  
2. **User Preferences → Notifations → Add Notification → Webhooks**  
3. **Name** CrossWatch 
4. **Webhook URL:** `http://<your-crosswatch-host>/webhook/embytrakt`  
5. **Request content type:** application/json
6. **Events - Playback**
   - Start, Pause, Unpause, Stop
7. **Limit User Events:** select the Emby user(s) to scrobble.
8. **Add Notification**.

Emby will POST a JSON body per event.

---
## UI fields

### Endpoints
- Three boxes (Plex/Jellyfin/Emby) with **Copy**. Paste each into its server’s webhook config.

### Filters (Plex only)
- **Username whitelist** – only scrobble events from listed Plex usernames.  
- **Server UUID** – restrict to one Plex server. **Fetch** can auto-fill it from incoming events.

### Advanced

<img width="752" height="102" alt="image" src="https://github.com/user-attachments/assets/e63e0158-fec1-4458-9a2a-10e6640cb762" />

Pause debounce (sec) (default **5**)
- Ignores rapid, duplicate **pause** events within N seconds.
- Mapping: scrobble.webhook.pause_debounce_seconds

Suppress start @ (%) (default **99**)
- If a **play/resume** arrives at or above this %, **don’t send /scrobble/start**.
- Avoids noisy “starts” near end credits.
- Mapping: scrobble.webhook.suppress_start_at

Regress tol % (default **5**)
- Anti-rollback clamp: if new progress drops by > this %, keep the last higher value.
- Protects against 0%/backseek glitches. (Not applied on a true fresh start.)
- Mapping: scrobble.trakt.regress_tolerance_percent

Stop pause ≥ (%) (default **80**)
- When a **STOP** comes in **below** this %, treat it as **PAUSE** (don’t mark watched).
- “Minimum progress before a STOP is even considered.”
- Mapping: scrobble.trakt.stop_pause_threshold

Force stop @ (%) (default **80**)
- At or above this %, a **STOP** is sent as **/scrobble/stop** → marks watched.
- Between the two thresholds, STOPs are still demoted to PAUSE.
- Mapping: scrobble.trakt.force_stop_at

Result: STOP <80% → PAUSE; STOP ≥80% → STOP (watched). No “start” spam near the end, small backseek glitches are clamped.

---
## ID handling (why Trakt finds the right item)
- **Plex:** reads GUIDs in payload (IMDb/TMDb/TVDb). If missing, falls back to **Trakt title+year** search; episodes can resolve via **show IDs** and episode numbers.
- **Jellyfin:** uses `ProviderIds` (and common flattened keys like `Provider_tmdb/imdb/tvdb` if present). Episodes carry season/episode; show‑scoped resolution is supported.
- **Emby:** same approach as Jellyfin — reads `ProviderIds` and episode context when available; falls back to title+year when IDs are missing.

---
## Plex autoplay quarantine (PLEX‑only)

**Problem it solves**  
With Plex **credits‑skip + autoplay**, Plex **doesn’t send a fresh “play/resume”** for the next episode.  
Result: Trakt shows nothing “Now Watching” until the final **STOP** hits or the user paused/play. 

**How it works**  
When a new item starts **0–5%** right after a finished one, CrossWatch:
1. **Quarantines** that start for a few seconds,  
2. **Probes Plex /status/sessions** to confirm the player is actually *playing*,  
3. If yes → sends **`/scrobble/start`** so Trakt shows “Now Watching”; if not → the event is **dropped**.

## Defaults & tuning
- `scrobble.webhook.suppress_autoplay_seconds` → **15**  
  *Tip:* set to your Plex autoplay countdown **+ 3–5s** (e.g., autoplay 10s ⇒ set 13–15).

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
