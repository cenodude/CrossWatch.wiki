# MDBList Synchronization Module

This module integrates **MDBList** with CrossWatch’s sync engine. It can **index** your state on MDBList (**watchlist**, **ratings**) and **apply changes** (add/remove watchlist items, upsert/unrate ratings). It’s designed to be **idempotent**, **rate‑limit aware**, and **observable** via structured logs and per‑feature progress.

---
## Capabilities
- **Bidirectional sync** (engine decides direction per pair).
- **Present‑state indexing** for:
  - **Watchlist**: `GET /watchlist/items` (paged via `limit/offset`, supports `unified=1`).
  - **Ratings**: `GET /sync/ratings` (paginated; movies + shows).
- **Writes**:
  - **Watchlist**: `POST /watchlist/items/add` and `POST /watchlist/items/remove`.
  - **Ratings**: `POST /sync/ratings` and `POST /sync/ratings/remove` (1–10 scale).
- **Provides IDs**: normalization exposes `ids` with keys: `imdb`, `tmdb`, `tvdb`, and `mdblist` (internal). Watchlist writes use **IMDb/TMDb** only.
- **Instrumentation**: all HTTP calls flow through a retry wrapper; snapshot progress uses a feature‑scoped progress factory.

---
## Configuration

```json
{
  "mdblist": {
    "api_key": "<your-mdblist-api-key>",
    "timeout": 10,
    "max_retries": 3,
    "watchlist_shadow_ttl_hours": 0,
    "watchlist_shadow_validate": true,
    "ratings_per_page": 200,
    "ratings_max_pages": 50,
    "ratings_chunk_size": 25,
    "ratings_write_delay_ms": 600,
    "ratings_max_backoff_ms": 8000
  }
}
```

> The module refuses to start without `mdblist.api_key`.

---
## Data model
Canonical, minimal items keyed by external IDs:

- **Common IDs**: `imdb`, `tmdb`, `tvdb` (plus `mdblist` when present).
- **Watchlist item** → `{ "type": "movie|show", "ids": {...}, "title": "...", "year": 2024 }` (title/year when derivable).
- **Rating item** → `{ "type": "movie|show", "ids": {...}, "rating": 1..10, "rated_at": "ISO-8601Z?" }`.

---
## Watchlist

### Index
- `GET /watchlist/items` with `limit`, `offset`, `unified=1`.
- Rows normalize to minimal items; keys prefer `imdb|tmdb|tvdb|mdblist`, fallback to `title|year` only if needed.
- **Shadow cache**: `/config/.cw_state/mdblist_watchlist.shadow.json` (TTL in hours; optional validation via a live “peek”).
- **Unresolved**: `/config/.cw_state/mdblist_watchlist.unresolved.json` freezes repeated failures (`not_found`, invalid ids). Successful runs thaw matches.

### Add / Remove
- **Endpoints:** `POST /watchlist/items/add` and `POST /watchlist/items/remove`.
- **Payload:** 
  ```json
  { "movies": [{ "imdb": "tt123", "tmdb": 123 }], "shows": [{ "imdb": "tt456", "tmdb": 456 }] }
  ```
- Only **IMDb/TMDb** are sent for writes. Results aggregate `added/existing` or `deleted/removed`. `not_found.*` are frozen with hints. Shadow is **busted** after successful writes.

---
## Ratings

> Heads-up: MDBList **does not support episodes for ratings**. Only **movies** and **shows**.

### Index
- `GET /sync/ratings` (paginated). Merges movies + shows into a single keyed map, keeping the newest `rated_at` per key.
- Cache: `/config/.cw_state/mdblist_ratings.index.json` for faster subsequent runs.
- Page size: `ratings_per_page` (default 200).

### Upsert / Unrate
- **Endpoints:** `POST /sync/ratings` and `POST /sync/ratings/remove`.
- **Rules:** rating must be **1–10**; optional `rated_at` respected.
- Batches chunked via `ratings_chunk_size` with adaptive delay `ratings_write_delay_ms` and backoff on `429/503` up to `ratings_max_backoff_ms`.
- Cache is updated or pruned after successful writes.

---
## Logging & Observability
- Feature‑scoped logs: `[MDBLIST:watchlist] …` / `[MDBLIST:ratings] …` when `CW_DEBUG` or `CW_MDBLIST_DEBUG` are set.
- Health: single `GET /watchlist/items` reports `status`, `latency_ms`, rate‑limit headers, and `retry_after` on throttle. Feature flags reflect module presence.
- Progress ticks emitted via the snapshot progress factory.

---
## Rate limits & Retries
- All requests go through a shared `request_with_retries` helper (timeouts + exponential backoff).
- `X-RateLimit-*` and `Retry-After` are honored. Ratings writes back off on `429/503` and resume chunking.

---
## Edge cases & Behavior
- **Missing API key** → init fails, health `down`.
- **IDs** → watchlist writes require **IMDb/TMDb**; TVDb is read for normalization but not sent in write payloads.
- **De‑duplication** → ratings index keeps the newest `rated_at` per key; write batches de‑dupe by chunk.
- **Timestamps** → `rated_at` normalized to ISO‑8601 Z when provided.
- **Scope** → **History** and **Playlists** are not implemented for MDBList.

---
## Troubleshooting
- **401/403 on health**: verify `mdblist.api_key`.
- **Repeated `not_found`**: ensure source items have **IMDb/TMDb** IDs; MDBList must recognize the title for watchlist writes.
- **Slow ratings scans**: raise `ratings_per_page` moderately; tune `ratings_chunk_size` and `ratings_write_delay_ms` if you hit throttling.