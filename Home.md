**CrossWatch** is a lightweight synchronization engine that keeps your **Plex, Jellyfin, Emby, Simkl, Trakt and Mdblist** in sync. It runs locally with a clean web UI to link accounts, configure sync pairs, run them manually or on schedule, and track stats/history. CrossWatch aims to become a one-for-all synchronization system for locally hosted environments. Its modular architecture allows new providers to be added easily. This approach keeps the system maintainable, testable, and easy to extend as new platforms emerge.

<h2 align="center">🚀 Features</h2>

<div align="center">
  <table style="display:inline-block;text-align:left;">
    <tr>
      <td valign="top">
        <ul style="margin:0;padding-left:1.1em">
          <li>Sync watchlists (one-/two-way)</li>
          <li>Live scrobble (Plex/Jellyfin/Emby → Trakt)</li>
          <li>Sync ratings (one-/two-way)</li>
          <li>Sync watch history (one-/two-way)</li>
          <li>Sync playlists (one-/two-way — disabled)</li>
          <li>Auto-remove from watchlist after finish</li>
        </ul>
      </td>
      <td valign="top">
        <ul style="margin:0;padding-left:1.1em">
          <li>Analyzer - finds broken or missing matches/IDs</li>
          <li>Exporter - CSV files for popular service</li>
          <li>Stats, history, live logs</li>
          <li>Headless scheduled runs</li>
          <li><strong>Trackers:</strong>
            <img alt="SIMKL" src="https://img.shields.io/badge/SIMKL-0AAEEF?labelColor=1f2328" />
            &nbsp;<img alt="Trakt" src="https://img.shields.io/badge/Trakt-ED1C24?logo=trakt&logoColor=white&labelColor=1f2328" />
            &nbsp;<img alt="MDBList" src="https://img.shields.io/badge/MDBList-3B73B9?labelColor=1f2328" />
          </li>
          <li><strong>Media servers:</strong>
            <img alt="Plex" src="https://img.shields.io/badge/Plex-FFA620?logo=plex&logoColor=black&labelColor=1f2328" />
            &nbsp;<img alt="Jellyfin" src="https://img.shields.io/badge/Jellyfin-946AD9?logo=jellyfin&logoColor=white&labelColor=1f2328" />
            &nbsp;<img alt="Emby" src="https://img.shields.io/badge/Emby-52B54B?logo=emby&logoColor=white&labelColor=1f2328" />
          </li>
        </ul>
      </td>
    </tr>
  </table>
</div>

---

<h2 align="center">🧩 Architecture</h2>

<div align="center">
  <table style="margin:0 auto;text-align:left;">
    <tr>
      <td width="60%" valign="top">
        <ul>
          <li><strong>FastAPI</strong> backend (<code>crosswatch.py</code>) at port <code>8787</code></li>
          <li><strong>FastAPI</strong> frontend (<code>FastAPI.py</code>)</li>
          <li><strong>Vanilla JS/CSS</strong> UI served from <code>/assets/</code></li>
          <li>Pluggable <strong>providers</strong>:
            <ul>
              <li><code>auth</code> (Plex, Jellyfin, Emby, SIMKL, TRAKT, Mdblist)</li>
              <li><code>sync</code> (PLEX ⇄ Jellyfin ⇄ Emby ⇄ SIMKL ⇄ TRAKT ⇄ Mdblist)</li>
              <li><code>metadata</code> (TMDb enrichment)</li>
            </ul>
          </li>
          <li>All state/config stored as JSON in <code>CONFIG_BASE</code></li>
        </ul>
      </td>
      <td width="40%" valign="top" align="center">
        <img width="268" height="408" alt="architecture diagram" src="https://github.com/user-attachments/assets/c3461874-e1e3-4b3a-b4ed-c4fab0e7bc5b" />
      </td>
    </tr>
  </table>
</div>

---

## ⚠️ Limitations
CrossWatch is intentionally lightweight: no database, JSON files only. That keeps it simple but caps scale.
- **Not for very large libraries.** JSON state and provider rate limits become the bottleneck.
- **Soft size guidance** (varies by hardware; SSD + 2 GB RAM recommended for):
  - **Watchlist:** stable up to ~2,500 items total across providers.
  - **History (plays):** stable up to ~10,000 play events total.
  - **Ratings:** stable up to ~10,000 ratings total.
- Above these ranges you may see slower planning, large state files, and long first-run times.
- Heavy backfills (full history/ratings) can take hours. Prefer incremental windows when possible.
- **Ratings** can take a long time; we don’t cache ratings (by design).
- **Only for Movies and Shows** currently there is no Anime support.

> Small/medium home setups = fine. Massive media hoards = use with caution.

---

## 🐛 Known Issues

- Some UI sections don’t auto-refresh reliably. When in doubt, **Ctrl+F5** (Windows) for a clean reload.
- Sync progress bar can behave oddly due to real-time updates. **Ctrl+F5** helps.
- Stale UI data after long runs: **Ctrl+F5** again.
- **Plex libraries:** Not seeing them in Settings? Verify the server URL—use your LAN IP with `http://&lt;IP&gt;:32400` to avoid SSL issues. Still blank? Hard-refresh.
- **Emby webhooks** require **Emby Premiere**. If you don’t have it, use the **Watcher** instead.
- **Jellyfin/Emby/Mdblist** integrations are still maturing; edge cases are expected.
- **Statistics** may not always display the exact numbers yet.

---

### Next steps
- Read the wiki: [[Getting Started]]
- File issues here: https://github.com/cenodude/CrossWatch/issues  
- Back up before experiments. Don’t say I didn’t warn you. 😉
