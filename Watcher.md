# Watcher Scrobbling (Plex, no Plex Pass / Emby, no Premiere)

Real-time, low-noise scrobbling **without Plex Pass or Premiere**. The Watcher listens directly to your Plex Server and maps play/pause/stop to Trakt—no webhooks needed. :contentReference[oaicite:0]{index=0}

---
## What it does
- Connects to Plex using **AlertListener** and consumes “Playing” alerts in real time. :contentReference[oaicite:1]{index=1}
- Translates alerts into **start / pause / stop** events and forwards them through the same smart pipeline used by webhooks. :contentReference[oaicite:2]{index=2}
- Keeps Trakt clean with the same stabilizers: pause debounce, near-end start suppression, regress tolerance, and smart STOP handling. Defaults: debounce **5s**, suppress start **99%**, regress **5%**, demote STOP **<80%**, hard STOP **@95%**. :contentReference[oaicite:3]{index=3} :contentReference[oaicite:4]{index=4}

---
## Quick start
1. **Link Trakt** in CrossWatch (Settings → Authentication → Trakt). Tokens auto-refresh when needed. :contentReference[oaicite:5]{index=5}  
2. **Configure Plex** (Settings → Authenticaion → Plex). Watcher reads these from config. :contentReference[oaicite:6]{index=6}  
3. Go to **Settings → Scrobbler → Watcher** and **Enable** it.  
4. (Optional) Toggle **Autostart** so Watcher runs by itself when CrossWatch starts. It activates only if `scrobble.enabled=true`, `mode=watch`, and `watch.autostart=true`. :contentReference[oaicite:7]{index=7}

> No Plex Pass required. Webhooks are optional and separate; Watcher works with any Plex account. :contentReference[oaicite:8]{index=8}

---
## UI fields

### Filters (Plex)
- **Username whitelist** – only scrobble listed Plex users (supports plain names, `id:<accountID>`, `uuid:<accountUUID>`). :contentReference[oaicite:9]{index=9} :contentReference[oaicite:10]{index=10}  
- **Server UUID** – restrict events to one Plex server. :contentReference[oaicite:11]{index=11}

### Advanced
- **Pause debounce (s)** – ignore rapid pause/unpause flaps (default **5**). :contentReference[oaicite:12]{index=12}  
- **Suppress start @ (%)** – skip “start” when you’re already near the end (default **99**). :contentReference[oaicite:13]{index=13}  
- **Regress tol (%)** – allow small position backtracks without spamming Trakt (default **5**). :contentReference[oaicite:14]{index=14}  
- **Stop pause ≥ (%)** – treat STOP as PAUSE below this progress (default **80**). :contentReference[oaicite:15]{index=15}  
- **Force stop @ (%)** – always send STOP at/after this progress (default **95**). :contentReference[oaicite:16]{index=16}

---
## How it keeps IDs and progress accurate
- **Plex enrichment:** For each alert, Watcher may fetch the **ratingKey** item from Plex and harvest IMDb/TMDb/TVDb GUIDs (and show-level IDs for episodes). It also resolves the **username** from the active session when needed. :contentReference[oaicite:17]{index=17}  
- **Progress probe:** In debug, Watcher can probe `/status/sessions` to refine progress if the alert looked off. :contentReference[oaicite:18]{index=18}  
- **Duplicate/early STOP guards:** Drops duplicate STOPs and debounces STOPs that arrive too soon unless you’re past the force-stop threshold. :contentReference[oaicite:19]{index=19}  
- **Trakt side smarts:** If Trakt can’t match an episode by IDs, the sink will retry using a GUID search as a last resort. :contentReference[oaicite:20]{index=20}

---
## Expected behavior
- **Near the end?** “Start @ 99%” is ignored to avoid end-credit noise. :contentReference[oaicite:21]{index=21}  
- **Tiny backtracks?** Regress tolerance prevents flip-flopping progress. :contentReference[oaicite:22]{index=22}  
- **Weird STOPs?** Below 80% many STOPs are demoted to PAUSE; at ≥95% STOP always goes through. :contentReference[oaicite:23]{index=23}

---
## Troubleshooting
- **Watcher not connecting:** Verify **Server URL** and **Token** are set; Watcher uses `plexapi.PlexServer` + `AlertListener`. :contentReference[oaicite:24]{index=24}  
- **No scrobbles:** Ensure **Scrobbler → Watcher → Enabled**, **Mode = Watch**, and your filters aren’t excluding the user/server. :contentReference[oaicite:25]{index=25} :contentReference[oaicite:26]{index=26}  
- **Wrong item on Trakt:** Check Plex library GUIDs; enrichment adds external IDs when possible. The Trakt sink will also try a fallback search for episodes. :contentReference[oaicite:27]{index=27} :contentReference[oaicite:28]{index=28}  
- **Token expired (Trakt):** We’ll refresh it automatically and persist the new one when possible. :contentReference[oaicite:29]{index=29}

---
## Notes
- Watcher and Webhooks can technically coexist, but the UI blocks enabling both as a safety measure—use one scrobble mode (override if needed)
- Changing thresholds is safe; they only affect **noise suppression**, not ID matching. :contentReference[oaicite:30]{index=30}