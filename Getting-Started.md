# Getting Started

<div align="center">
<strong>⚠️ EARLY DEVELOPMENT</strong><br>
This project is unstable and may break.<br>
<strong>Always back up your data before use. For Plex, Emby and Jellyfin in /scripts i've created some snapshot/backup tools.</strong>
<strong>Use both the provider specific backups (SIMKL, TRAKT etc) and the internal CrossWatch tracker for snapshots</strong>
</div>

## 🐳 Run as Container

    docker run -d \
      --name crosswatch \
      -p 8787:8787 \
      -v /path/to/config:/config \
      -e TZ=Europe/Amsterdam \
      ghcr.io/cenodude/crosswatch:latest

or

    # docker-compose.yml
    services:
      crosswatch:
        image: ghcr.io/cenodude/crosswatch:latest
        container_name: crosswatch
        ports:
          - "8787:8787"          # host:container
        environment:
          TZ: Europe/Amsterdam
        volumes:
          - /path/to/config:/config
        restart: unless-stopped

> The container exposes the web UI at:  
> 👉 http://localhost:8787

By default `CONFIG_BASE` will be `/config` inside the container.  
Your `config.json`, `state.json`, `statistics.json`, etc. will all be stored there.

### Optional environment variables

You normally only need `TZ`, but you can override these:
- `CONFIG_BASE` — base path for `config.json`, `state.json`, `statistics.json`, etc.  
  *Default:* `/config`
- `WEB_HOST` — bind address for the web UI inside the container.  
  *Default:* `0.0.0.0`
- `WEB_PORT` — port for the web UI inside the container.  
  *Default:* `8787`
- `APP_USER` — username created inside the container that runs CrossWatch.  
  *Default:* `appuser`
- `APP_GROUP` — group name created inside the container.  
  *Default:* `appuser`
- `APP_UID` — numeric UID used for `APP_USER` (helps match your host user).  
  *Default:* `1000`
- `APP_GID` — numeric GID used for `APP_GROUP`.  
  *Default:* `1000`
- `APP_DIR` — application directory inside the container.  
  *Default:* `/app` (usually leave this alone)
- `RUNTIME_DIR` — runtime/config directory used by the entrypoint.  
  *Default:* `/config` (normally kept in sync with `CONFIG_BASE`)
- `RELOAD` — enable Python auto-reload for development.  
  *Default:* `no` (set to `yes` for dev only)

Example `docker-compose.yml` with UID/GID override:

    services:
      crosswatch:
        image: ghcr.io/cenodude/crosswatch:latest
        container_name: crosswatch
        ports:
          - "8787:8787"
        environment:
          TZ: Europe/Amsterdam
          CONFIG_BASE: /config
          APP_UID: "1000"   # match your host user
          APP_GID: "1000"   # match your host group
        volumes:
          - /path/to/config:/config
        restart: unless-stopped

> Minimal steps to see the UI and run a test sync.

1. **Launch** the FastAPI app (docker/venv). Open `http://localhost:8787/`.
2. **Connect providers** via **Settings → Authentication Providers** (Plex, Trakt, SIMKL, Jellyfin).
3. **Create a pair** in **Settings → Synchronization Providers** (e.g., `PLEX → TRAKT`). Pick **One-way** or **Two-way** (when supported). Enable a feature (start with *Watchlist*).
4. **Connect MetaData** via **Settings → Metadata Providers** (Tmdb) – Optional.
5. **Dry-run first**: turn on **Dry run** under *Globals*, then **Synchronize** from **Main** and inspect the plan.
6. **Apply for real**: turn off **Dry run**, keep **Verify after write** on, and sync again.

> Tip: Don’t enable everything on day one. Start small; verify; expand.