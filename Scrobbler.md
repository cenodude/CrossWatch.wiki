# Scrobbler (optional)

Real‑time **Plex watcher → Trakt** sink.

- **Mode**: `watch` (live events) or `webhook` (sync‑time only)
- **Watcher**: `autostart`, `pause_debounce_seconds`, `suppress_start_at`, filters for username/server
- **Trakt sink**: thresholds to PAUSE under‑progress, force STOP near completion, tolerate minor regress

Only use Watcher at the moment, webhook is not stable.
