# Watcher Scrobbling (Plex & Emby, no Pass/Premiere required)

Real-time, low-noise scrobbling **without Plex Pass or Emby Premiere**. The Watcher attaches directly to your server (Plex Alerts / Emby Sessions) and maps play/pause/stop to Trakt and/or SIMKL, no webhooks needed.

> **Note (Plex users):** I strongly recommend using the **Plex Watcher** instead of the **Webhook**.  
> The Watcher runs in real time and handles tricky Plex behaviors, like **Skip Credits**, **Autoplay**, and similar playback issues far more reliably than webhook events.

---
## What it does
- **Plex:** connects via `AlertListener` and consumes real-time “Playing” alerts.
- **Emby:** polls `/Sessions?ActiveWithinSeconds=15` to detect active playback and status. 
- **Auto-remove from Watchlist** – Enable or disable. CrossWatch will automatically remove that title from your Watchlist. 
- Translates activity into **start / pause / stop** events and runs it through the same smart pipeline used by webhooks.
- Keeps Trakt and SIMKL clean with stabilizers: pause debounce, near-end start suppression, regress tolerance, and smart STOP handling.  
  Defaults: debounce **5s**, suppress start **99%**, regress **5%**, demote STOP **<80%**, hard STOP **@95%**.


## Quick start
1. **Link Trakt and/or SIMKL** in CrossWatch (Settings → Authentication → Trakt and/or SIMKL). Tokens auto-refresh for Trakt
2. **Configure Plex and/or Emby** (Settings → Authentication). The Watcher reads these from config.
3. Go to **Settings → Scrobbler → Watcher** and **Enable** it.
4. (Optional) Toggle **Autostart** so Watcher runs automatically when CrossWatch starts.
5. (Optional) Toggle **Auto-remove from Watchlist** – CrossWatch will automatically remove that title from your Watchlist. 

> No Plex Pass or Emby Premiere required. Webhooks are optional and separate; Watcher works with any account.

---
## UI fields

<img width="765" height="84" alt="image" src="https://github.com/user-attachments/assets/91f8199d-5f16-4723-876c-9bfe3376a63d" />

- **sink** - trakt, SIMKL or both 
- **provider** - Plex or Emby

when using Trakt you can see realtime what you're watching in Trakt app or website.
when using SIMKL you can see you stopped/paused sessions at the [SIMKL website](https://simkl.com/7649769/history/playback-progress-manager/)
Manage your playback progress pause\stop data for unfinished watches. At the moment SIMKL does not provide realtime status in SIMKL app or website.

### Filters (Plex & Emby)
- **Username whitelist** – only scrobble listed users. Supports plain names and IDs: `id:<accountID>` or `uuid:<accountUUID>`.
- **Server UUID** – restrict to one server. Plex can auto-fill from incoming events; Emby’s watcher auto-detects the server ID.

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
## How it keeps IDs and progress accurate
- **Plex enrichment:** For each alert, Watcher may fetch the `ratingKey` item and harvest IMDb/TMDb/TVDb GUIDs (and show-level IDs for episodes). It also resolves the username from the active session when needed.
- **Emby mapping:** Uses `ProviderIds` (Imdb/Tmdb/Tvdb) and episode context (`SeriesProviderIds`, `ParentIndexNumber`, `IndexNumber`) when available. Progress is derived from ticks (`PositionTicks`/`RunTimeTicks`).
- **Progress probe (Plex):** In debug, Watcher can probe `/status/sessions` to refine progress if the alert looked off.
- **Duplicate/early STOP guards:** Drops duplicates and debounces early STOPs unless past the force-stop threshold.
- **Trakt/SIMKL side smarts:** If Trakt/SIMKL can’t match an episode by IDs, the sink retries using a GUID/title search as a last resort.

---
## Expected behavior
- **Near the end?** “Start @ 99%” is ignored to avoid end-credit noise.
- **Tiny backtracks?** Regress tolerance prevents flip-flopping progress.
- **Weird STOPs?** Below 80% many STOPs are demoted to PAUSE; at ≥95% STOP always goes through.

---
## Troubleshooting
- **Watcher not connecting:** Verify **Server URL** and **Token** are set (Plex API / Emby base URL + token).
- **No scrobbles:** Ensure **Scrobbler → Watcher → Enabled**, **Mode = Watch**, and filters aren’t excluding the user/server.
- **Wrong item on Trakt/Simkl:** Ensure your server exposes external IDs. Plex can fall back to search; Emby should provide `ProviderIds`.
- **Token expired (Trakt):** It refreshes automatically and is persisted when possible.

---
## Notes
- Watcher and Webhooks can coexist, but the UI blocks enabling both as a safety measure—use one scrobble mode.
- Changing thresholds is safe; they only affect **noise suppression**, not ID matching.
