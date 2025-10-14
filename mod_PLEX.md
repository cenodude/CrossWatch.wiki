# Plex Synchronization Module

This module provides fast, robust synchronization between a Plex Media Server and other provider(s) in CrossWatch. It can read your Plex state (history, ratings, watchlist) and—where enabled—write back to Plex (scrobble/unscrobble, rate/unrate, watchlist add/remove). It’s designed around **present-state indices** and resilient ID resolution with optional, **experimental** GUID fallback.

---
## Capabilities
- **Features**: Watchlist (via Plex Discover), History (PMS), Ratings (PMS). Playlists are currently disabled in the manifest.
- **Bidirectional**: Supports two-way sync where applicable; writes are supported for ratings/history/watchlist.
- **Health checks**: Probes Discover and PMS endpoints and reports per-feature readiness.

---
## How it works (high level)
1. **Connect**
   - Uses a single instrumented HTTP session and optional PMS connection (base URL + token). Also scopes the active Plex user/profile (Plex Home aware).

2. **Build indices (present state)**
   - **Watchlist**: pulled from Plex Discover; writes also go through Discover, with an optional PMS fallback path. “GUID-first, ID-true matching (tmdb/imdb/tvdb), no fuzzy titles.”
   - **History**: gathered from PMS `/history`, filtered to a user (by `accountID` or username), and normalized.
   - **Ratings**: iterates libraries (movies, shows, seasons, episodes), fetches only items with `userRating`, and normalizes.

3. **Apply plan**
   - The orchestrator computes adds/removes and calls feature writers (scrobble/unscrobble; rate/unrate; add/remove watchlist).

4. **Freeze unresolved**
   - Items that can’t be matched or written are *frozen* to a local JSON “unresolved” file, preventing repeated noisy retries. (Per-feature files live under `/config/.cw_state/`.)

---
## Configuration

### Connection & Identity
- **Token / Account** – Plex account token (for Discover + PMS). If `baseurl` is set, the module also binds to your PMS with that token. User scope is resolved automatically and persisted (username + `accountID`).

### Feature toggles (UI / config keys)
- **Workers** – `plex.rating_workers`, `plex.history_workers` (1–64). 
- **Library filters** – Limit scanning to specific library section IDs: `plex.ratings.libraries`, `plex.history.libraries`.
- **History filters**
  - `plex.history_ignore_local_guid` + `plex.history_ignore_guid_prefixes` (e.g. `local://`) to skip local-only metadata.
  - `plex.history_require_external_ids` to require imdb/tmdb/tvdb.
- **Watchlist options**
  - `plex.watchlist_allow_pms_fallback` (optional PMS fallback if Discover write fails).
  - `plex.watchlist_query_limit` (search breadth), `plex.watchlist_write_delay_ms` (rate-limit friendly).
- **Experimental: `plex.fallback_GUID`** – Enables GUID fallback when PMS hydration fails or when external IDs are missing. See **Fallback GUID** below.

---

## Feature details

### History

**Indexing**

- Fetch rows from PMS history, filter to chosen user (`accountID` if available; else username match), de-dup, and sort by time.
- Parallel-fetch metadata for missing keys; normalize to a minimal form including `type`, `title/series_title`, `year`, external IDs, library id, and (for episodes) `season/episode` + `show_ids`.
- Optional filters drop items with local GUIDs or lacking external IDs, per config.

**Writes**

- **Add** = scrobble at a specific timestamp (requires `watched_at`).
- **Remove** = unscrobble.

### Ratings

**Indexing**

- Walk movie/show libraries; include shows, seasons, and episodes.
- For each item, fetch via ratingKey and keep only those with `userRating`, carrying `rated_at`.
- When external IDs are missing and GUID fallback is enabled, the module tries to *enrich* IDs (see **Fallback GUID**).

**Writes**

- **Add** = `/:/rate?rating=1..10`.
- **Remove** = rating `0` (clear).

### Watchlist

**Discover-first**

- Resolve by GUID/IDs (tmdb/imdb/tvdb) using Plex Discover; perform `add`/`remove` via Discover actions. No fuzzy title matching.

**Optional PMS fallback**

- If enabled, builds a GUID index from your PMS libraries and uses it when Discover fails.

---

## Experimental: Fallback GUID

> Turn on with `plex.fallback_GUID`. Use only if you understand the trade-offs.

**When does it run?**
- **History**: After parallel fetches, any ratingKey that could not be hydrated from PMS (e.g., 404) triggers the fallback path. The module attempts to reconstruct a *minimal* item from the **raw history row** and **enrich** it with external IDs. You’ll see logs like `event=fallback_guid action=try|ok|miss`.
- **Ratings**: If a rated item lacks external IDs, the module attempts to **enrich** the normalized row’s IDs before emitting it. Logs include `feature=ratings event=fallback_guid action=enrich_try|enrich_ok|enrich_miss`.

**What extra steps are tried?**
1. Hydrate by `ratingKey` via the Plex Metadata service to extract external IDs (separate from PMS). A `404` is a miss on that path.
2. For episodes, also hydrate the **show** external IDs using the `grandparentRatingKey`.
3. Optionally (when allowed by the caller), search **Plex Discover** by title/year to fill in missing external IDs and episode structure (season/episode/series title).

All of the above builds a minimal record from the history row, then progressively enriches IDs.

<img width="416" height="547" alt="image" src="https://github.com/user-attachments/assets/239f83b8-d7d8-47ea-8f91-04cbd40ceba1" />


**Risks / Caveats**
- **False matches**: Discover search can return a close—but wrong—title, especially for regional remakes, specials, or alternate cuts. When that happens, the propagated external IDs may point to the wrong item.
- **Episodes**: Even with show IDs enriched, season/episode inference from Discover can still be wrong for specials or mis-tagged content.
- **Propagation**: Fallback affects *snapshot indices* used to sync to other providers. If a fallback match is wrong, downstream adds/scrobbles may target the wrong title.
- **Network load**: Extra calls to Plex Metadata and Discover when PMS hydration fails.

If you require **strict PMS-backed IDs only**, keep `fallback_GUID` **off**.

---
## Performance
- History and Ratings use thread pools; tune with `plex.history_workers` and `plex.rating_workers` (default ~12; clamped 1–64).
- Watchlist requests support retry, small write delays, and a bounded Discover query size (`watchlist_query_limit`).

---
## Unresolved queues (freeze files)
Per-feature “frozen” items are stored under `/config/.cw_state/` so the module won’t spam repeat failures:
- `plex_watchlist.unresolved.json` (watchlist)
- `plex_history.unresolved.json` (history)
- `plex_ratings.unresolved.json` (ratings)

Each entry records the minimal item, first/last attempt times, reason(s), and attempt count.

---
## API Notes
- **History writes** use `/:/scrobble` and `/:/unscrobble` (PMS).
- **Ratings** use `/:/rate` (0 clears).
- **Watchlist** uses Discover actions and may fall back to PMS watchlist methods if enabled.

---
## Troubleshooting
- Seeing `hydrate … -> 404` in logs means the Metadata service didn’t return GUIDs for that ratingKey; if `fallback_GUID` is on, a follow-up `fallback_guid try/ok/miss` will indicate whether we could enrich from history + Discover.
- No history results? Verify `account_id` or `username` scoping and library filters.
- Watchlist writes failing via Discover? Consider enabling PMS fallback, or increase Discover query limit modestly.