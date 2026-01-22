# SIMKL (CrossWatch Provider)

CrossWatch integrates with **SIMKL** to sync three things:

- **Watchlist** (SIMKL *Plan To Watch* / **PTW**)
- **Ratings**
- **History** (watched movies + watched episodes)

Playlists are not supported.

> [!IMPORTANT]
> CrossWatch maps **Watchlist** to **SIMKL PTW** (Plan To Watch), but **SIMKL PTW is not the same as (for example) Plex Watchlist**.
>
> - **SIMKL PTW** is a *tracking status* inside SIMKL. Items can move out of PTW automatically due to other actions
>   (starting to watch, moving lists, and sometimes rating/status changes).
> - **Plex Watchlist** is mostly a standalone “save for later” list and doesn’t really participate in a broader status workflow.

> [!IMPORTANT]
> **Please be kind to SIMKL’s API.** SIMKL intentionally limits load to keep the service reliable.
> **Do not schedule this provider more than once every 12 hours (daily is even better).**

## What CrossWatch sends to SIMKL

CrossWatch uses standard JSON headers plus SIMKL auth:

- `simkl-api-key: <your api key / client id>`
- `Authorization: Bearer <your access token>`
- `User-Agent: CrossWatch/3.0 (SIMKL)` (override with `CW_UA`)
- `Accept: application/json`
- `Content-Type: application/json`

## Capabilities

- **Features:** Watchlist, Ratings, History
- **Anime support:** Yes — Watchlist, Ratings (read), and History include anime.
- **Auth:** Requires both **API Key (Client ID)** and an **Access Token**.
- **Delta sync:** Uses SIMKL **activities** + `date_from` watermarks to avoid full downloads.
- **ID matching:** Works best with external IDs (`simkl`, `imdb`, `tmdb`, `tvdb`).  
  For anime, CrossWatch also accepts anime IDs (like `mal`, `anilist`, `kitsu`, `anidb`) when available.


## Configuration

You can configure SIMKL via UI or `config.json`.

### Required

- `simkl.api_key` (alias: `simkl.client_id`)
- `simkl.access_token`
- `simkl.date_from` (baseline ISO timestamp used when no watermark exists)
- `simkl.timeout` (default ~15s)
- `simkl.max_retries` (default 3)

### Environment overrides (optional)
- `SIMKL_DATE_FROM` (global baseline)
- `SIMKL_WATCHLIST_DATE_FROM`
- `SIMKL_RATINGS_DATE_FROM`
- `SIMKL_HISTORY_DATE_FROM`


## Delta syncing: `date_from` and watermarks

CrossWatch maintains per-feature **watermarks** (timestamps) so it can ask SIMKL only for changes.

Watermarks are stored under:

```
/config/.cw_state/
```

…and are **scoped per sync-pair** (filenames get a suffix automatically). Example:

- `simkl.watermarks.<pair>.json`

### How `date_from` is chosen

For each feature, CrossWatch uses the first valid value in this order:

1. Stored watermark for that feature
2. `SIMKL_<FEATURE>_DATE_FROM` (env)
3. `SIMKL_DATE_FROM` (env)
4. `simkl.date_from` (config)
5. Hard fallback: `1970-01-01T00:00:00Z`

Watermarks only move forward.

### Activities gate

Before doing “real” index calls, CrossWatch calls:

- `POST /sync/activities`

If the relevant timestamps didn’t change since the last watermark, CrossWatch will reuse local shadow state and skip extra API calls.

---

## Per-feature behavior

### 1) Watchlist (PTW)

**Buckets:** `movies`, `shows`, `anime`

**Read:**
- `GET /sync/all-items/{bucket}/plantowatch`
  - Uses `date_from=<watermark>` for incremental updates
  - Uses `extended=ids_only` for cheap “present list” rebuilds
  - Anime uses `extended=full_anime_seasons` when needed

**Remove detection:**
- If SIMKL activities indicate removals from PTW, CrossWatch rebuilds that bucket using `ids_only` to stay accurate.

**Write:**
- Add: `POST /sync/add-to-list` (to=`plantowatch`)
- Remove: `POST /sync/history/remove`

**Caching / shadow:**
- Shadow file (per pair): `simkl.watchlist.shadow.<pair>.json`
- TTL: `CW_SIMKL_SHADOW_TTL` (seconds, default `300`)
- Debug flags:
  - `CW_SIMKL_WATCHLIST_CLEAR=1` (clears watchlist shadow next run)
  - `CW_SIMKL_FORCE_PRESENT=movies|shows|anime|all` (forces a “present” reconcile path)
  - `CW_SIMKL_ENRICH_LIMIT` (default `6`) to fill missing titles/years via `/search/id`

> Note: SIMKL’s watchlist write API uses `movies` + `shows` payloads.  
> CrossWatch will still read **anime** from the SIMKL anime bucket and keep it in your Watchlist index.

---

### 2) Ratings

**Read (delta):**
- `POST /sync/ratings/{movies|shows|anime}/1,2,3,4,5,6,7,8,9,10?date_from=<iso>`

CrossWatch normalizes items and stores:
- `rating` (1–10)
- `rated_at` timestamp (when available)
- `type`: `movie`, `show`, or `anime`

**Write:**
- Add/Update: `POST /sync/ratings`
- Remove: `POST /sync/ratings/remove`

> SIMKL’s rating write API accepts `movies` and `shows` payloads.  
> CrossWatch includes **anime ratings when reading from SIMKL**. Writing anime ratings back depends on how the source provider represents anime (some sources treat anime as “show”).

**Caching / shadow:**
- Shadow file (per pair): `simkl.ratings.shadow.<pair>.json`
- Unresolved file: `simkl_ratings.unresolved.<pair>.json`

---

### 3) History (watched)

History includes:
- **Watched movies**
- **Watched episodes** (TV + Anime)

**Read (delta):**
- `GET /sync/all-items/movies?extended=full&episode_watched_at=yes&date_from=<iso>`
- `GET /sync/all-items/shows?extended=full&episode_watched_at=yes&include_all_episodes=yes&date_from=<iso>`
- `GET /sync/all-items/anime?extended=full_anime_seasons&episode_watched_at=yes&include_all_episodes=yes&date_from=<iso>`

CrossWatch produces per-watch “events” internally (episode/movie + watched timestamp).

**Write:**
- Add (mark watched): `POST /sync/history`
- Remove (unwatch): `POST /sync/history/remove`

Anime handling:
- When CrossWatch detects an anime-like item (type `anime` or anime IDs present), it adds `use_tvdb_anime_seasons=true` to help SIMKL map season numbering correctly.

**Caching / shadow:**
- Shadow file (per pair): `simkl.history.shadow.<pair>.json`
- Unresolved file: `simkl_history.unresolved.<pair>.json`
- Show mapping cache (helps episode writes when IDs are incomplete): `simkl.show.map.<pair>.json`

---

## Health checks

SIMKL health is probed with a single call:

- `POST /sync/activities`

This checks authentication + service availability and helps CrossWatch decide when it can skip work.

---

## State files (per sync-pair)

All state lives in `/config/.cw_state/` and filenames include an automatic pair scope suffix:

- `simkl.watermarks.<pair>.json`
- `simkl.watchlist.shadow.<pair>.json`
- `simkl.watchlist.unresolved.<pair>.json`
- `simkl.ratings.shadow.<pair>.json`
- `simkl_ratings.unresolved.<pair>.json`
- `simkl.history.shadow.<pair>.json`
- `simkl_history.unresolved.<pair>.json`
- `simkl.show.map.<pair>.json`

These are safe to keep. Deleting them forces CrossWatch to rebuild state and typically causes more SIMKL API calls on the next run.
