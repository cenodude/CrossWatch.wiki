# Configuration

CrossWatch reads and writes a single `config.json`. Most settings are editable in the UI (**Settings**). This page documents the schema.

## Location
- Docker: `/config/config.json`
- Bare‑metal/dev: project root (auto‑resolved)

## Top‑level layout
```jsonc
{
  "plex": {}, "simkl": {}, "trakt": {}, "tmdb": {"api_key": ""}, "jellyfin": {},
  "sync": {}, "runtime": {}, "metadata": {}, "scrobble": {}, "scheduling": {},
  "pairs": []
}
```

## Provider essentials

### Plex
- `server_url`, `account_token`, `client_id`, `machine_id`, `username`, `account_id`
- Parallelism: `rating_workers`, `history_workers`
- Watchlist: `watchlist_allow_pms_fallback`, `watchlist_query_limit`, `watchlist_write_delay_ms`, `watchlist_guid_priority`
- History: `history_query_limit`, `history_write_delay_ms`, `history_guid_priority`
- Ratings: `ratings_query_limit`

### Trakt
- OAuth: `client_id`, `client_secret`, `access_token`, `refresh_token`, `expires_at`
- Watchlist: `watchlist_use_etag`, `watchlist_shadow_ttl_hours`, `watchlist_batch_size`, `watchlist_log_rate_limits`, `watchlist_freeze_details`
- Ratings: `ratings_per_page`, `ratings_max_pages`, `ratings_chunk_size`
- History: `history_per_page`, `history_max_pages`, `history_unresolved`

### SIMKL
- OAuth: `client_id`, `client_secret`, `access_token`, `refresh_token`, `token_expires_at`
- Optional sync anchors (internal): `date_from`

### Jellyfin
- `server`, `access_token`, `user_id`, `verify_ssl`, `timeout`, `max_retries`
- Watchlist: `watchlist_query_limit`, `watchlist_write_delay_ms`, `watchlist_guid_priority`, plus **mode** (`favorites|playlist|collection`) and `playlist_name`
- History: `history_query_limit`, `history_write_delay_ms`, `history_guid_priority`
- Ratings: `ratings_query_limit`

## Global sync knobs (`sync.*`)
- Gates: `enable_add` (default **true**), `enable_remove` (default **false**)
- Safety: `verify_after_write`, `dry_run`, `drop_guard`, `allow_mass_delete`,
  `tombstone_ttl_days`, `include_observed_deletes`
- Two‑way defaults: `bidirectional.enabled`, `bidirectional.mode`, `bidirectional.source_of_truth`
- **Blackbox**: `enabled`, `promote_after`, `unresolved_days`, `pair_scoped`, `cooldown_days`, `block_adds`, `block_removes`

## Runtime & metadata
- `runtime.debug`, `debug_http`, `debug_mods`, `snapshot_ttl_sec`, `apply_chunk_size`, `apply_chunk_pause_ms`
- `metadata.locale`, `metadata.ttl_hours`

## Scrobbler
- `scrobble.enabled`, `mode` (`watch|webhook`), watcher filters & thresholds, Trakt sink thresholds

## Scheduling
- `scheduling.enabled`, `mode` (`hourly|every_n_hours|daily_time`), `every_n_hours`, `daily_time` (HH:MM, 24h), `timezone`
