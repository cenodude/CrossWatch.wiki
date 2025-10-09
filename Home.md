---
**CrossWatch** is a lightweight synchronization engine that keeps your Plex, Jellyfin, Simkl, and Trakt in sync. It runs locally with a clean web UI to link accounts, configure sync pairs, run them manually or on schedule, and track stats/history. It also fully replaces my previous project **Plex2SIMKL**, with a more modular architecture and broader multi-provider support.

CrossWatch aims to become a one-for-all synchronization system for locally hosted environments. Its modular architecture allows new providers to be added easily. This approach keeps the system maintainable, testable, and easy to extend as new platforms emerge.

<div align="center">
<strong>⚠️ EARLY DEVELOPMENT</strong><br>
This project is unstable and may break.<br>
<strong>What works (mostly):</strong> most <strong>Plex</strong> and <strong>Trakt</strong> features, including live scrobbling (Plex → Trakt).<br>
<strong>Still maturing:</strong> <strong>SIMKL</strong> and <strong>Jellyfin</strong> remain in active testing.<br>
<strong>Always back up your data before use.</strong>
</div>

---

<h2 align="center">🚀 Features</h2>

<div align="center">
  <table style="display:inline-block;text-align:left;">
    <tr>
      <td valign="top">
        <ul style="margin:0;padding-left:1.1em">
          <li>Sync watchlists (one-/two-way)</li>
          <li>Live scrobbling (Plex → Trakt)</li>
          <li>Sync ratings (one-/two-way)</li>
          <li>Sync watch history (one-/two-way)</li>
          <li>Sync playlists (one-/two-way — disabled)</li>
        </ul>
      </td>
      <td valign="top">
        <ul style="margin:0;padding-left:1.1em">
          <li>Simple web UI — JSON state</li>
          <li>TMDb metadata & posters</li>
          <li>Stats, history, live logs</li>
          <li>Headless scheduled runs</li>
          <li><strong>Trackers:</strong>
            <img alt="SIMKL" src="https://img.shields.io/badge/SIMKL-0AAEEF?labelColor=1f2328" />
            &nbsp;<img alt="Trakt" src="https://img.shields.io/badge/Trakt-ED1C24?logo=trakt&logoColor=white&labelColor=1f2328" />
          </li>
          <li><strong>Media servers:</strong>
            <img alt="Plex" src="https://img.shields.io/badge/Plex-FFA620?logo=plex&logoColor=black&labelColor=1f2328" />
            &nbsp;<img alt="Jellyfin" src="https://img.shields.io/badge/Jellyfin-946AD9?logo=jellyfin&logoColor=white&labelColor=1f2328" />
          </li>
        </ul>
      </td>
    </tr>
  </table>
</div>


---

## 🐳 Run as Container

```bash
docker run -d   --name crosswatch   -p 8787:8787   -v /path/to/config:/config   -e TZ=Europe/Amsterdam   ghcr.io/cenodude/crosswatch:latest
```

or

```yaml
# docker-compose.yml
services:
  crosswatch:
    image: ghcr.io/cenodude/crosswatch:latest
    container_name: crosswatch
    ports:
      - "8787:8787"          # host:container
    environment:
      - TZ=Europe/Amsterdam
    volumes:
      - /path/to/config:/config
    restart: unless-stopped
```
> The container exposes the web UI at:  
> 👉 http://localhost:8787

By default `CONFIG_BASE` will be `/config` inside the container.  
Your `config.json`, `state.json`, `statistics.json`, etc. will all be stored there.

---
## 🧩 Architecture

- **FastAPI** backend (`crosswatch.py`) at port `8787`
- **FastAPI** frondent (`FastAPI.py`)
- **Vanilla JS/CSS** UI served from `/assets/`
- Pluggable **providers**:  
  - `auth` (Plex, Jellyfin, SIMKL, TRAKT)
  - `sync` (PLEX ⇄ Jellyfin ⇄ SIMKL ⇄ TRAKT)
  - `metadata` (TMDb enrichment)
- All state/config stored as JSON in `CONFIG_BASE`

---
## ⚠️ Limitations

CrossWatch is intentionally lightweight: no database, JSON files only. That keeps it simple but caps scale.
- **Not for very large libraries.** JSON state and provider rate limits become the bottleneck.
- **Soft size guidance** (varies by hardware; SSD + 2 GB RAM recommended):
  - **Watchlist:** stable up to ~2,500 items total across providers.
  - **History (plays):** stable up to ~10,000 play events total.
  - **Ratings:** stable up to ~10,000 ratings total.
- Above these ranges you may see slower planning, large state files, and long first-run times.
- Heavy backfills (full history/ratings) can take hours. Prefer incremental windows when possible.

> TL;DR: small/medium home setups = fine. Massive media hoards = use with caution.

---

## 🐛 Known Issues

- **Sync progress bar** can behave oddly due to real-time updates. Use **CTRL + F5** to hard refresh.
- **Stale UI data**: sometimes sections don’t update instantly. **CTRL + F5** helps.
- **Container can freeze** on heavy backfills or low-memory hosts. **Restart the container**.
- **SIMKL & Jellyfin** are still maturing; edge cases are expected.
- **Two-way modes** are provider-capability dependent; conflict policies are evolving.

---

### Next steps
- Read the wiki: [[Getting Started]] · [[Pairs & Features]] · [[Configuration]]  
- File issues here: https://github.com/cenodude/CrossWatch/issues  
- Back up before experiments. Don’t say I didn’t warn you. 😉
