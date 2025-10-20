# CrossWatch Configuration (config.json)

> **Recommendation:** Use the **UI** to configure CrossWatch. It validates values, persists the right shapes, and protects you from foot‑guns. Hand‑editing is for power users—double‑check spelling and types.

---

## Providers

### `plex` (object)
Settings for Plex (PMS). Required for Plex‑based sync.

- **`server_url`** (`string`, default `""`)
  - **What:** Base URL to your PMS, e.g. `https://192.168.1.10:32400` or `http://pms.local:32400`.
  - **When to change:** Always set if the UI didn’t auto‑discover.
  - **Gotchas:** If empty, CrossWatch tries to discover and then persist it. HTTPS + valid cert is best.

- **`verify_ssl`** (`boolean`, default `false`)
  - **What:** Verify TLS certificates for HTTPS.
  - **When to change:** Set `true` in production; keep `false` for self‑signed NAS certs.

- **`account_token`** (`string`, default `""`)
  - **What:** Plex auth token. Obtained via the UI (PIN login or manual token).
  - **Gotchas:** Treat like a password.

- **`client_id`** (`string`, default `""`)
  - **What:** Client identifier set during PIN login; sent in headers.

- **`machine_id`** (`string`, default `""`)
  - **What:** PMS `machineIdentifier` (UUID).
  - **When to change:** The UI fills this after first connect.

- **`username`** (`string`, default `""`)
  - **What:** Preferred Plex Home **user/profile** name.
  - **When to change:** Set if you have multiple profiles; empty lets CrossWatch choose and persist.

- **`account_id`** (`string`, default `""`)
  - **What:** Server‑local account ID for the selected user.
  - **When to change:** Let the UI resolve it; only set manually if you know it.

- **`timeout`** (`float`, default `10.0`)
  - **What:** HTTP timeout (seconds).

- **`max_retries`** (`integer`, default `3`)
  - **What:** Retry budget for PMS calls.

- **`fallback_GUID`** (`boolean`, default `false`)
  - **What:** Opt‑in GUID/Discover fallback for **missing library items** in history/ratings flows.

- **`history.libraries`** (`array[string]`, default `[]`)
  - **What:** Whitelist of Plex library sections for **history**. Empty = use **all**.
  - **Gotchas:** The UI writes the right identifiers; avoid typos if editing by hand.

- **`ratings.libraries`** (`array[string]`, default `[]`)
  - **What:** Whitelist for **ratings**. Empty = all.

- **`rating_workers`** (`integer`, default `12`)
  - **What:** Parallelism for Plex **ratings** indexing (12–16 good on a local NAS).

- **`history_workers`** (`integer`, default `12`)
  - **What:** Parallelism for Plex **history** indexing (12–16 typical).

- **`watchlist_allow_pms_fallback`** (`boolean`, default `false`)
  - **What:** Allow fallback to PMS watchlist when Discover isn’t usable.
  - **When to change:** Only if Discover is flaky in your region/server.

- **`watchlist_query_limit`** (`integer`, default `25`)
  - **What:** Max search results per Discover query. Lower = faster, higher = safer coverage.

- **`watchlist_write_delay_ms`** (`integer`, default `0`)
  - **What:** Optional delay between Discover writes (ms). Set `50–150` if you hit 429/5xx.

- **`watchlist_guid_priority`** (`array[string]`)
  - **What:** ID match order: `tmdb`, `imdb`, `tvdb`, then agent‑style IDs (`agent:themoviedb:en`, `agent:themoviedb`, `agent:imdb`).

---

### `simkl` (object)
Simkl account/API access.

- **`access_token` / `refresh_token`** (`string`)
  - **What:** OAuth tokens. The UI handles login/refresh.

- **`token_expires_at`** (`integer`, default `0`)
  - **What:** Epoch when `access_token` expires.

- **`client_id` / `client_secret`** (`string`)
  - **What:** From your Simkl app (developer settings).

- **`date_from`** (`string`, default `""`)
  - **What:** Optional **YYYY‑MM‑DD** to limit the very first full sync window.
  - **When to change:** Speed up initial import on huge accounts.

---

### `trakt` (object)
Trakt account/API access + sync tuning.

- **`client_id` / `client_secret`** (`string`)
  - **What:** From your Trakt app.

- **`access_token` / `refresh_token`** (`string`), **`token_type`** (`string`), **`scope`** (`string`), **`expires_at`** (`integer`)
  - **What:** OAuth data. The UI manages device flow & refresh.

- **`timeout`** (`integer`, default `10`) / **`max_retries`** (`integer`, default `5`)
  - **What:** HTTP budget & backoff.

**Watchlist**

- **`watchlist_use_etag`** (`boolean`, default `true`)
  - **What:** Use ETag + local shadow to skip unchanged lists.
- **`watchlist_shadow_ttl_hours`** (`integer`, default `168`)
  - **What:** Force a fresh baseline weekly even if Trakt keeps returning 304.
- **`watchlist_batch_size`** (`integer`, default `100`)
  - **What:** Chunk add/remove to avoid 429s.
- **`watchlist_log_rate_limits`** (`boolean`, default `true`)
  - **What:** Log `X‑RateLimit‑*`/`Retry‑After` headers for visibility.
- **`watchlist_freeze_details`** (`boolean`, default `true`)
  - **What:** Persist last watchlist status/IDs for debugging.

**Ratings**

- **`ratings_per_page`** (`integer`, default `100` | max 100)
  - **What:** Page size when indexing ratings.
- **`ratings_max_pages`** (`integer`, default `50`)
  - **What:** Cap for very large accounts (>2k ratings/type: raise this).
- **`ratings_chunk_size`** (`integer`, default `100`)
  - **What:** Batch size for POST/REMOVE ratings.

**History**

- **`history_per_page`** (`integer`, default `100`)
  - **What:** Page size for history pulls (max allowed by Trakt).
- **`history_max_pages`** (`integer`, default `10000`)
  - **What:** Safety cap for huge libraries.
- **`history_unresolved`** (`boolean`, default `false`)
  - **What:** Handling of items that can’t be mapped immediately.
  - **Behavior:** When **false** (default), unresolved items are written to a *freeze file* for review. When **true**, they are surfaced inline (more noise, faster triage).
- **`history_number_fallback`** (`boolean`, default `false`)
  - **What:** Allow **SxxEyy** episode‑number fallback when explicit episode IDs are missing.
- **`history_collection`** (`boolean`, default `false`)
  - **What:** Mirror **history adds** into your **Trakt Collection**.

**Device flow scratch space**

- **`_pending_device`** (object)
  - **What:** Temporary fields used during Trakt PIN login (`user_code`, `device_code`, `verification_url`, `interval`, `expires_at`, `created_at`). The UI manages this; ignore in normal use.

---

### `tmdb` (object)

- **`api_key`** (`string`)
  - **What:** TMDb API key for metadata resolution.
  - **When to change:** Provide your key to enable enriched matching/fallbacks.

---

### `jellyfin` (object)
Jellyfin server/API settings.

- **`server`** (`string`, default `""`)
  - **What:** Base URL, e.g. `https://jellyfin.local:8096`.
- **`access_token`** (`string`, default `""`) / **`user_id`** (`string`, default `""`)
  - **What:** Required auth details.
- **`device_id`** (`string`, default `"crosswatch"`)
  - **What:** Client device ID sent to Jellyfin.
- **`username`** (`string`, default `""`) / **`user`** (`string`, default `""`)
  - **What:** Optional login/display names (UI hydrates `user` after auth).
- **`verify_ssl`** (`boolean`, default `false`)
  - **What:** Verify TLS certificates for HTTPS.
- **`timeout`** (`float`, default `15.0`) / **`max_retries`** (`integer`, default `3`)
  - **What:** HTTP budgets.

**Watchlist** (`jellyfin.watchlist`)

- **`mode`** (`string`, default `"favorites"`)
  - **What:** Where to keep the watchlist:
    - `"favorites"` → use Favorites flag
    - `"playlist"` → use a named playlist
    - `"collections"` → use Collections
- **`playlist_name`** (`string`, default `"Watchlist"`)
  - **What:** Playlist name when `mode="playlist"`.
- **`watchlist_query_limit`** (`integer`, default `25`)
  - **What:** Batch size for list operations.
- **`watchlist_write_delay_ms`** (`integer`, default `0`)
  - **What:** Delay between writes (ms) to reduce rate spikes.
- **`watchlist_guid_priority`** (`array[string]`)
  - **What:** ID match order (same semantics as Plex).

**History** (`jellyfin.history`)

- **`history_query_limit`** (`integer`, default `25`)
  - **What:** Batch size for history writes.
- **`history_write_delay_ms`** (`integer`, default `0`)
  - **What:** Delay between writes (ms).
- **`history_guid_priority`** (`array[string]`)
  - **What:** ID match order.
- **`libraries`** (`array[string]`, default `[]`)
  - **What:** Whitelist of library GUIDs (from `/api/jellyfin/libraries.key`); empty = all.

**Ratings** (`jellyfin.ratings`)

- **`ratings_query_limit`** (`integer`, default `2000`)
  - **What:** How many ratings to fetch per query.
- **`libraries`** (`array[string]`, default `[]`)
  - **What:** Whitelist of library GUIDs; empty = all.

---

### `emby` (object)
Emby server/API settings. Mirrors Jellyfin.

- **`server`** (`string`, default `""`)
- **`access_token`** (`string`, default `""`) / **`user_id`** (`string`, default `""`)
- **`device_id`** (`string`, default `"crosswatch"`)
- **`username`** (`string`, default `""`) / **`user`** (`string`, default `""`)
- **`verify_ssl`** (`boolean`, default `false`)
- **`timeout`** (`float`, default `15.0`) / **`max_retries`** (`integer`, default `3`)

**Watchlist** (`emby.watchlist`)
- **`mode`** (`"favorites" | "playlist" | "collections"`, default `"favorites"`)
- **`playlist_name`** (`string`, default `"Watchlist"`)
- **`watchlist_query_limit`** (`integer`, default `25`)
- **`watchlist_write_delay_ms`** (`integer`, default `0`)
- **`watchlist_guid_priority`** (`array[string]` same semantics as Plex)

**History** (`emby.history`)
- **`history_query_limit`** (`integer`, default `25`)
- **`history_write_delay_ms`** (`integer`, default `0`)
- **`history_guid_priority`** (`array[string]`)
- **`libraries`** (`array[string]`, default `[]`, from `/api/emby/libraries.key`)

**Ratings** (`emby.ratings`)
- **`ratings_query_limit`** (`integer`, default `2000`)
- **`libraries`** (`array[string]`, default `[]`)

---

## Sync / Orchestrator (`sync` object)
Global behavior; pair/feature settings can override writes.

- **`enable_add`** (`boolean`, default `true`)
  - **What:** Allow additions by default.
- **`enable_remove`** (`boolean`, default `false`)
  - **What:** Allow removals by default.
  - **Gotchas:** Keep `false` until you fully trust mappings.

- **`verify_after_write`** (`boolean`, default `true`)
  - **What:** Re‑check destination after writes (when supported).

- **`dry_run`** (`boolean`, default `false`)
  - **What:** Plan and log only; do not perform writes. Great for first runs.

- **`drop_guard`** (`boolean`, default `false`)
  - **What:** Protects against sudden inventory drops by pausing deletes.

- **`allow_mass_delete`** (`boolean`, default `true`)
  - **What:** If `false`, block large delete plans (>~10%).

- **`tombstone_ttl_days`** (`integer`, default `1`)
  - **What:** How long observed deletes stay valid.

- **`include_observed_deletes`** (`boolean`, default `true`)
  - **What:** If `false`, ignore observed deletes and disable delta‑delete providers to avoid accidental removals.

**Bidirectional** (`sync.bidirectional`)

- **`enabled`** (`boolean`, default `false`)
  - **What:** Turn on the *two‑way* framework (actual mode is pair‑specific).
- **`mode`** (`string`, default `"two-way"`)
  - **What:** Placeholder default; pairs decide the real mode.
- **`source_of_truth`** (`string`, default `""`)
  - **What:** Optional tie‑breaker provider id when enforcing strict authority.

**Blackbox** (`sync.blackbox`)
Automatic flapper protection and failure quarantine.

- **`enabled`** (`boolean`, default `true`)
  - **What:** Master switch.
- **`promote_after`** (`integer`, default `1`)
  - **What:** Promote item to blackbox after N consecutive unresolved/fail events.
- **`unresolved_days`** (`integer`, default `0`)
  - **What:** Minimum unresolved age before it counts (0 = immediate).
- **`pair_scoped`** (`boolean`, default `true`)
  - **What:** Track per source→target pair.
- **`cooldown_days`** (`integer`, default `30`)
  - **What:** Auto‑prune/decay entries after this period.
- **`block_adds`** (`boolean`, default `true`) / **`block_removes`** (`boolean`, default `true`)
  - **What:** What to block while blackboxed.

---

## Runtime / Diagnostics (`runtime` object)
Operational knobs and logging.

- **`debug`** (`boolean`, default `false`)
  - **What:** Enable debug logs for the app.
- **`debug_http`** (`boolean`, default `false`)
  - **What:** Extra verbose HTTP/uvicorn access logs.
- **`debug_mods`** (`boolean`, default `false`)
  - **What:** Verbose logs for provider modules.
  - **Tip:** UI “on / on + MOD / on – full” maps to these three flags.

- **`state_dir`** (`string`, default `""`)
  - **What:** Override the state directory.
  - **Gotchas:** This **breaks container setups** if pointed outside the mounted volume.

- **`telemetry.enabled`** (`boolean`, default `true`)
  - **What:** Anonymous usage stats.

**Progress & stability**

- **`snapshot_ttl_sec`** (`integer`, default `300`)
  - **What:** Reuse snapshots within 5 minutes to accelerate runs.
- **`apply_chunk_size`** (`integer`, default `100`)
  - **What:** Batch size for apply operations.
- **`apply_chunk_pause_ms`** (`integer`, default `50`)
  - **What:** Pause between chunks (ms).

**Suspect guard (shrinking inventories)**

- **`suspect_min_prev`** (`integer`, default `20`)
  - **What:** Minimum previous size to enable the guard.
- **`suspect_shrink_ratio`** (`float`, default `0.10`)
  - **What:** Trigger when current size < (1 – ratio) × previous.

---

## Metadata (`metadata` object)

- **`locale`** (`string`, default `""`)
  - **What:** Locale for metadata resolution (e.g., `en-US`, `nl-NL`). Empty = provider default.
- **`ttl_hours`** (`integer`, default `6`)
  - **What:** Cache TTL for metadata lookups.

---

## Scrobble (`scrobble` object)
Real‑time watcher → Trakt sink.

- **`enabled`** (`boolean`, default `false`)
  - **What:** Master toggle.
- **`mode`** (`string`, default `"watch"`)
  - **What:** `"watch"` (real‑time watcher) or `"webhook"` (sync‑time only).

**Watcher** (`scrobble.watch`)

- **`autostart`** (`boolean`, default `false`)
  - **What:** Start watcher on boot when enabled.
- **`provider`** (`string`, default `"plex"`)
  - **What:** Source of real‑time events: `"plex"` or `"emby"`.
- **`pause_debounce_seconds`** (`integer`, default `5`)
  - **What:** Ignore micro‑pauses right after start.
- **`suppress_start_at`** (`integer`, default `99`)
  - **What:** Drop near‑end “start” flaps (credits) at ≥ this percent.
- **`filters.username_whitelist`** (`array[string]`, default `[]`)
  - **What:** Limit events to specific users (`"name"`, `"id:123"`, `"uuid:abcd"`).
- **`filters.server_uuid`** (`string`, default `""`)
  - **What:** Restrict events to a specific PMS UUID.

**Webhook** (`scrobble.webhook`)

- **`pause_debounce_seconds`** (`integer`, default `5`)
- **`suppress_start_at`** (`integer`, default `99`)
- **`filters_plex.username_whitelist`** (`array[string]`, default `[]`)
- **`filters_plex.server_uuid`** (`string`, default `""`)

**Trakt sink** (`scrobble.trakt`)

- **`stop_pause_threshold`** (`integer`, default `80`)
  - **What:** `< threshold` STOP becomes PAUSE (keeps progress bar accurate).
- **`force_stop_at`** (`integer`, default `95`)
  - **What:** Always send STOP at or above this percent.
- **`regress_tolerance_percent`** (`integer`, default `5`)
  - **What:** Small progress regress is tolerated without noise.

---

## Scheduling (`scheduling` object)
Periodic syncs.

- **`enabled`** (`boolean`, default `false`)
  - **What:** Master switch for scheduled runs.
- **`mode`** (`string`, default `"hourly"`)
  - **What:** `"hourly"` or `"daily"`.
- **`every_n_hours`** (`integer`, default `2`)
  - **What:** When hourly, run every N hours (1–12 typical).
- **`daily_time`** (`string`, default `"03:30"`)
  - **What:** When daily, run at this 24h time (local TZ unless otherwise configured).

---

## Pairs (`pairs` array)
UI‑driven connections, e.g. PLEX → JELLYFIN, with **feature toggles** per pair.

- **What:** Each item defines `source`, `target`, `mode` (one‑way/two‑way), `enabled`, and a `features` map like:
  ```json
  {
    "watchlist": {"enable": true, "add": true, "remove": false},
    "history":   {"enable": true, "add": true, "remove": false},
    "ratings":   {"enable": true, "add": true, "remove": false},
    "playlists": {"enable": false, "add": true, "remove": false}
  }
  ```
- **Notes:**
  - Values can be plain booleans (`true`/`false`) or objects. Booleans are normalized to an object with sensible defaults.
  - **Ratings** supports extras:
    - **`types`**: subset of `["movies","shows","seasons","episodes"]` or `"all"`.
    - **`mode`**: `"only_new"` (default), `"from_date"`, or `"all"`.
    - **`from_date`**: `YYYY‑MM‑DD` (used only when `mode="from_date"`).
- **Tip:** Let the **UI** manage pairs. It computes valid modes and guards dangerous removes.

---

## File location & overrides

- CrossWatch stores config at: `CONFIG_BASE/config.json`.
- In containers, `CONFIG_BASE` defaults to **`/config`** (mounted volume).
- Override with env var **`CONFIG_BASE=/your/path`** if you know what you’re doing.