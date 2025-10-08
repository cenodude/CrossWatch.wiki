# Getting Started

> Minimal steps to see the UI and run a test sync.

1. **Launch** the FastAPI app (docker/venv). Open `http://localhost:8787/`.
2. **Connect providers** via **Settings → Authentication Providers** (Plex, Trakt, SIMKL, Jellyfin).
3. **Create a pair** in **Settings → Synchronization Providers** (e.g., `PLEX → TRAKT`). Pick **One‑way** or **Two‑way** (when supported). Enable a feature (start with *Watchlist*).
4. **Connect MetaData** via **Settings → Metadata Providers** (Tmdb) - Optional
4. **Dry‑run first**: turn on **Dry run** under *Globals*, then **Synchronize** from **Main** and inspect the plan.
5. **Apply for real**: turn off **Dry run**, keep **Verify after write** on, and sync again.

> Tip: Don’t enable everything on day one. Start small; verify; expand.
