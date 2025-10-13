# Webhooks (Plex & Jellyfin → Trakt)

Real‑time notifications from your media server to CrossWatch. No polling — your server POSTs a small payload and CrossWatch updates Trakt immediately.

---

## Quick checklist
1) **Trakt is connected** (tokens present).  
2) **CrossWatch running over HTTP(s)
3) **Pick ONE path** per server:
   - Plex users: use `/webhook/plextrakt` **or** the built‑in Watcher (if you don’t have Plex Pass, use the Watcher).
   - Jellyfin users: use `/webhook/jellyfintrakt` (Webhook plugin).

---

## Configure Plex → /webhook/plextrakt

- **Webhook URL:**  
  `https://<your-crosswatch-host>/webhook/plextrakt`

No extra headers needed — Plex sends `multipart/form-data` with a `payload` part automatically.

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

## Behavior & rules
- **Debounce pauses:** ignore micro‑pauses shorter than `scrobble.webhook.pause_debounce_seconds` (default **5s**).
- **Late start suppression:** drop *start* when progress ≥ `scrobble.webhook.suppress_start_at` (default **99%**).
- **STOP demotion:**  
  - if progress `< scrobble.trakt.stop_pause_threshold` (default **80%**) → send **pause** instead of stop;  
  - **always stop** when progress ≥ `scrobble.trakt.force_stop_at` (default **95%**);  
  - large last‑minute jumps may still be demoted to pause.
- **Regression clamp:** small backwards jumps up to `scrobble.trakt.regress_tolerance_percent` (default **5%**) are tolerated.
- **Dedup:** identical events within **1s** are ignored.
- **ID resolution:** smart fallbacks to avoid Trakt 404s (episode IDs → show IDs + S/E → title/year; final guid search).

---

## Troubleshooting
- **Plex 401/403**: wrong/missing signature. Set `plex.webhook_secret` in CrossWatch and keep it private; Plex will add `X-Plex-Signature` automatically.
- **Trakt 404**: ID mismatch. Ensure your items have tmdb/tvdb/imdb IDs; we auto‑retry with fallbacks.
- **200 + ignored**: filtered by username/server or disabled in config.
- **No logs**: check that your route is reachable, `scrobble.enabled=true`, and use the API log tail above.
- **429/5xx**: we back off and retry once automatically.

---

## Screenshots
<img width="815" height="154" alt="image" src="https://github.com/user-attachments/assets/2107a998-7591-472d-b63c-9b89c6ebe710" />

