What each file is and does

This page explains the runtime files CrossWatch writes under your `/config` volume.

## Directory tree (/config/)
```
sync_reports/*
.cw_state/
.cw_state/jellyfin.health.shadow.json
.cw_state/jellyfin_watchlist.flap.json
.cw_state/simkl.activities.shadow.json
.cw_state/simkl.history.shadow.json
.cw_state/simkl.watchlist.shadow.json
.cw_state/simkl.watermarks.json
.cw_state/simkl_history.flap.json
.cw_state/simkl_history.unresolved.pending.json
.cw_state/simkl_watchlist.flap.json
.cw_state/trakt_watchlist.flap.json
.cw_state/trakt_watchlist.shadow.json
last_sync.json
state.json
statistics.json
tombstones.json
config.json
```

## Files & purpose

| Path | Size | What it is | Safe to delete? | Notes |
|---|---:|---|:---:|---|
| `.cw_state/jellyfin.health.shadow.json` | 236.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/jellyfin_watchlist.flap.json` | 386.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl.activities.shadow.json` | 57.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl.history.shadow.json` | 557.8 KB | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl.watchlist.shadow.json` | 871.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl.watermarks.json` | 424.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl_history.flap.json` | 118.9 KB | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl_history.unresolved.pending.json` | 270.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/simkl_watchlist.flap.json` | 1.5 KB | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/trakt_watchlist.flap.json` | 386.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `.cw_state/trakt_watchlist.shadow.json` | 565.0 B | Internal state snapshot / cache (TTL, ETags, or shadow data). Used to make syncs fast and incremental. | yes | Safe to wipe; next run will rebuild it (first sync may be slower). |
| `last_sync.json` | 132.0 B | Project-generated file. Purpose unknown from heuristics. | maybe |  |
| `state.json` | 1.4 MB | Project-generated file. Purpose unknown from heuristics. | maybe |  |
| `statistics.json` | 1.1 MB | Project-generated file. Purpose unknown from heuristics. | maybe |  |
| `tombstones.json` | 9.1 KB | Project-generated file. Purpose unknown from heuristics. | maybe |  |

## Best practices

- **Back up** `config.json` and provider tokens before upgrades.
- **Rotate logs**: keep recent ones, prune the rest.
- **Caches are disposable**: `.cw_state/`, `metadata/meta/`, `art/tmdb/` can be wiped to reclaim space.
- **Tombstones** prevent re-add loops. Delete only if you know what you’re doing.
- **Locks**: if the app crashed and a `*.lock` remains, stop the app and delete the lock.
- **Permissions**: ensure the container user can write to `/config`.
