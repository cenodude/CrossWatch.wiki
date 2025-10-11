What each file is and does

This page explains the runtime files CrossWatch writes under your `/config` volume.

## Directory tree (/config/)
```
cache/*
sync_reports/*
.cw_state/
last_sync.json
state.json
statistics.json
tombstones.json
config.json
```

## Files & purpose
| Path | What it is | Safe to delete? |
|---|---|:---:|
| `.cw_state/jellyfin.health.shadow.json` | Shadow snapshot/cache for JELLYFIN (speeds up comparisons). | yes |
| `.cw_state/jellyfin_watchlist.flap.json` | Project-generated state or cache file. | maybe |
| `.cw_state/simkl.activities.shadow.json` | Shadow snapshot/cache for SIMKL (speeds up comparisons). | yes |
| `.cw_state/simkl.history.shadow.json` | Shadow snapshot/cache for SIMKL (speeds up comparisons). | yes |
| `.cw_state/simkl.watchlist.shadow.json` | Shadow snapshot/cache for SIMKL (speeds up comparisons). | yes |
| `.cw_state/simkl.watermarks.json` | Watermarks for incremental sync (per-bucket `from_date` cursors) for SIMKL. | yes |
| `.cw_state/simkl_history.flap.json` | Project-generated state or cache file. | maybe |
| `.cw_state/simkl_history.unresolved.pending.json` | Tombstones (do-not-readd markers). | maybe |
| `.cw_state/simkl_watchlist.flap.json` | Project-generated state or cache file. | maybe |
| `.cw_state/trakt_watchlist.flap.json` | Project-generated state or cache file. | maybe |
| `.cw_state/trakt_watchlist.shadow.json` | Shadow snapshot/cache for TRAKT (speeds up comparisons). | yes |
| `last_sync.json` | Summary of the last synchronization (timings, counts, exit code). | yes |
| `state.json` | Provider snapshot: movies/shows per provider (used to plan sync deltas). | yes |
| `statistics.json` | Project-generated state or cache file. | maybe |
| `tombstones.json` | Global tombstones (do-not-readd markers) to avoid re-add loops. | maybe |

### Notes
- **Shadows** = snapshot/cache files that speed up planning.
- **Watermarks** = per‑bucket cursors (e.g., `from_date`) used for incremental syncs (e.g., SIMKL watchlist/ratings/history).
- **.flap** = blackbox “flapper” protection markers to avoid rapid re‑runs; remove only if sure nothing is running.
- **last_sync.json** = one‑page summary of the last run.
- **tombstones.json** = prevents re‑add loops; delete with care.
- **state.json** = rolled‑up catalog (movies/shows per provider) used for diffs; fully rebuildable.