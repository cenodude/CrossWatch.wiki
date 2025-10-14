# Getting Started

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

<div align="center">
<strong>⚠️ EARLY DEVELOPMENT</strong><br>
This project is unstable and may break.<br>
<strong>What works (mostly):</strong> most <strong>Plex</strong> and <strong>Trakt</strong> features, including live scrobbling (Plex → Trakt).<br>
<strong>Still maturing:</strong> <strong>SIMKL</strong> and <strong>Jellyfin</strong> remain in active testing.<br>
<strong>Always back up your data before use.</strong>
</div>


> Minimal steps to see the UI and run a test sync.

1. **Launch** the FastAPI app (docker/venv). Open `http://localhost:8787/`.
2. **Connect providers** via **Settings → Authentication Providers** (Plex, Trakt, SIMKL, Jellyfin).
3. **Create a pair** in **Settings → Synchronization Providers** (e.g., `PLEX → TRAKT`). Pick **One‑way** or **Two‑way** (when supported). Enable a feature (start with *Watchlist*).
4. **Connect MetaData** via **Settings → Metadata Providers** (Tmdb) - Optional
4. **Dry‑run first**: turn on **Dry run** under *Globals*, then **Synchronize** from **Main** and inspect the plan.
5. **Apply for real**: turn off **Dry run**, keep **Verify after write** on, and sync again.

> Tip: Don’t enable everything on day one. Start small; verify; expand.
