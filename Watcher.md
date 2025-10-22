# Watcher Scrobbling (Plex & Emby — no Pass/Premiere)

Real-time, low-noise scrobbling **without Plex Pass or Emby Premiere**. The Watcher attaches directly to your server (Plex Alerts / Emby Sessions) and maps play/pause/stop to Trakt — no webhooks needed.

---
## What it does
- **Plex:** connects via `AlertListener` and consumes real-time “Playing” alerts.
- **Emby:** polls `/Sessions?ActiveWithinSeconds=15` to detect active playback and status.
- Translates activity into **start / pause / stop** events and runs it through the same smart pipeline used by webhooks.
- Keeps Trakt clean with stabilizers: pause debounce, near-end start suppression, regress tolerance, and smart STOP handling.  
  Defaults: debounce **5s**, suppress start **99%**, regress **5%**, demote STOP **<80%**, hard STOP **@95%**.

---
## Quick start
1. **Link Trakt** in CrossWatch (Settings → Authentication → Trakt). Tokens auto-refresh.
2. **Configure Plex and/or Emby** (Settings → Authentication). The Watcher reads these from config.
3. Go to **Settings → Scrobbler → Watcher** and **Enable** it.
4. (Optional) Toggle **Autostart** so Watcher runs automatically when CrossWatch starts.

> No Plex Pass or Emby Premiere required. Webhooks are optional and separate; Watcher works with any account.

---
## UI fields

### Filters (Plex & Emby)
- **Username whitelist** – only scrobble listed users. Supports plain names and IDs: `id:<accountID>` or `uuid:<accountUUID>`.
- **Server UUID** – restrict to one server. Plex can auto-fill from incoming events; Emby’s watcher auto-detects the server ID.
- **Auto-remove from Plex Watchlist** – When you finish a movie (STOP at or above your threshold), CrossWatch will automatically remove that title from your Plex Watchlist. It’s Plex-only and currently movies-only. It honors your Plex filters (username/server). If the movie isn’t on your Watchlist, nothing happens—your Plex library and other services remain untouched.

### Advanced
- **Pause debounce (s)** – ignore rapid pause/unpause flaps (default **5**).
- **Suppress start @ (%)** – skip “start” when you’re already near the end (default **99**).
- **Regress tol (%)** – allow small position backtracks without spamming Trakt (default **5**).
- **Stop pause ≥ (%)** – treat STOP as PAUSE below this progress (default **80**).
- **Force stop @ (%)** – always send STOP at/after this progress (default **95**).

---
## How it keeps IDs and progress accurate
- **Plex enrichment:** For each alert, Watcher may fetch the `ratingKey` item and harvest IMDb/TMDb/TVDb GUIDs (and show-level IDs for episodes). It also resolves the username from the active session when needed.
- **Emby mapping:** Uses `ProviderIds` (Imdb/Tmdb/Tvdb) and episode context (`SeriesProviderIds`, `ParentIndexNumber`, `IndexNumber`) when available. Progress is derived from ticks (`PositionTicks`/`RunTimeTicks`).
- **Progress probe (Plex):** In debug, Watcher can probe `/status/sessions` to refine progress if the alert looked off.
- **Duplicate/early STOP guards:** Drops duplicates and debounces early STOPs unless past the force-stop threshold.
- **Trakt side smarts:** If Trakt can’t match an episode by IDs, the sink retries using a GUID/title search as a last resort.

---
## Expected behavior
- **Near the end?** “Start @ 99%” is ignored to avoid end-credit noise.
- **Tiny backtracks?** Regress tolerance prevents flip-flopping progress.
- **Weird STOPs?** Below 80% many STOPs are demoted to PAUSE; at ≥95% STOP always goes through.

---
## Troubleshooting
- **Watcher not connecting:** Verify **Server URL** and **Token** are set (Plex API / Emby base URL + token).
- **No scrobbles:** Ensure **Scrobbler → Watcher → Enabled**, **Mode = Watch**, and filters aren’t excluding the user/server.
- **Wrong item on Trakt:** Ensure your server exposes external IDs. Plex can fall back to search; Emby should provide `ProviderIds`.
- **Token expired (Trakt):** It refreshes automatically and is persisted when possible.

---
## Notes
- Watcher and Webhooks can coexist, but the UI blocks enabling both as a safety measure—use one scrobble mode.
- Changing thresholds is safe; they only affect **noise suppression**, not ID matching.
