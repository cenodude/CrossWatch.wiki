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
   - **Watchlist**: pulled from Plex Discover; writes also go through Discover, with an optional PMS fallback path. “GUID-first, ID-true matching (tmdb/imdb/tvdb).”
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

### What it is 
Sometimes Plex can’t fully identify something you watched or rated (for example, the item was removed from your PMS or a lookup returns **404**).  
**Fallback GUID** tries a few extra ways to figure out what that item is so your sync can still work.

> Enable with `plex.fallback_GUID = true`. or enable in UI (Edit Pairs --> Providers)
> **Only use this if you accept the trade-offs below.**

### When it kicks in
- **History:** If a history row’s `ratingKey` can’t be hydrated from PMS, we rebuild a **minimal** item from the raw history row and try to **enrich** it with external IDs (IMDb/TMDb/TVDb).
- **Ratings:** If a rated item has **no external IDs**, we try to **enrich** its IDs before using it in sync.

### What it tries (in this order)
1. **Plex Metadata by ratingKey** – ask the Plex *Metadata* service (not PMS) for external IDs. A `404` here is a miss.
2. **Episodes: also the show** – if it’s an episode, we also hydrate the **show** external IDs via `grandparentRatingKey`.
3. **Plex Discover title search** – If IDs are still missing *and* discovery is allowed, search Plex **Discover** by *title + year* to fill gaps. For episodes, this may also fill **season/episode** numbers and series title.

All of this builds a minimal record from the history row and then **progressively enriches** it, so your downstream sync has usable IDs.

### Memo / Neg-Cache: `plex_fallback_memo.json`
To avoid repeating expensive fallback work and noisy logs, the module keeps a small memo/neg-cache on disk when GUID fallback is used.

- **Path:** `/config/.cw_state/plex_fallback_memo.json`
- **Keys:** Deterministic string derived from the history row: `type|guid|parentGuid|grandparentGuid` (lowercased; empty components allowed).
- **Values:**
  - A **minimal normalized item** (dict) when enrichment succeeded (contains `type`, `title/series_title`, `year`, `ids`, and for episodes `show_ids`, `season`, `episode` when known).
  - The sentinel string `__NOHIT__` when enrichment failed (prevents repeated tries on the same orphan).
- **Read path:** On each fallback attempt, the key is checked first. If it maps to `__NOHIT__`, the attempt is skipped; if it maps to a dict, that cached result is used.
- **Write path:** After an attempt, the result (success or no-hit) is saved under the key.
- **Resetting:** Delete the file or remove specific keys to force the module to try again on those items.
- **Safety:** The memo only affects fallback discovery/hydration paths; normal PMS-resolved items are unaffected.

> Tip: If you want **strict PMS-backed IDs** and zero fallback, leave `plex.fallback_GUID` off. If you enable it, the memo keeps future syncs fast and quiet by remembering both successes and known misses.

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
- If sync keeps trying the same item with fallback, check **`/config/.cw_state/plex_fallback_memo.json`**. If it shows `__NOHIT__`, the item will be skipped next time. Delete the key/file to force a retry.
- No history results? Verify `account_id` or `username` scoping and library filters.
- Watchlist writes failing via Discover? Consider enabling PMS fallback, or increase Discover query limit modestly.
