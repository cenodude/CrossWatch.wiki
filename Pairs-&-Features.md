# Pairs & Features

This modal defines what a **pair** does. Left = source, right = target. Enable only what you need.

## 1) Header
- **Enabled** — master switch for this pair.
- **Source / Target** — provider pickers.
- **Mode** — `One‑way` or `Two‑way` (only if both sides expose `capabilities.bidirectional=true`).

## 2) Tabs
Tabs appear only when **both** providers support the feature.

### Globals (pair‑scoped guardrails - enabled for all Pairs!)
- **Dry run** — plan only; no writes.
- **Verify after write** — re‑check a small sample post‑write.
- **Drop guard** — blocks runs when the source snapshot looks empty.
- **Allow mass delete** — permit bulk removals (still governed by remove toggles).
- **Tombstone TTL (days)** — keep delete markers to avoid ping‑pong.
- **Include observed deletes** — treat passive/observed deletes as real.
- **Blackbox** — stability shield:
  - **Enabled / Pair scoped** — isolate per‑pair.
  - **Promote after (days)** — how fast items enter blackbox after repeated issues.
  - **Unresolved days** — grace before blackboxing.
  - **Cooldown days** — decay before release.

These map to `sync.*` in `config.json`.

### Providers (advanced tuning - enabled for all Pairs!)
**Plex** — `rating_workers`, `history_workers`, `watchlist_allow_pms_fallback`, `discover query limit`, `write delay (ms)`, `GUID priority` (CSV).

**Jellyfin** — TLS verify, `watchlist/history/ratings` limits + delays.

**Trakt** — Watchlist: `use ETag`, `batch size`, `log rate limits`, `freeze details`, `shadow TTL (h)`; Ratings: `per page`, `max pages`, `chunk size`; History: `per page`, `max pages`, `unresolved freeze`.

**SIMKL** — no extra knobs here.

All edits persist to `config.json` on **Save**.

### Watchlist
- **Enable / Add / Remove**.

- **Advanced (Jellyfin)** — `Mode: Favorites | Playlist | Collections`; `Name` when using Playlist. Jellyfin has no native watchlist; pick your poison.

### Ratings
- **Enable / Add (update) / Remove (clear)**.
- **Scope** — `All` or any mix of `Movies`, `Shows`, `Episodes`.

- **History window** — `Mode: All | From a date…` (+ `From date` when chosen).

- **SIMKL note** — rating a movie on Simkl auto‑marks **Completed**; small windows recommended for backfills.

### History
- **Enable / Add** — write plays. **Remove** is disabled by design. Advanced: (coming later).

### Playlists (experimental)
- **Enable / Add / Remove**. Advanced: (coming later).

## 3) Save & persistence
**Save** writes:

1) Provider tuning back to `config.json` (`plex.*`, `jellyfin.*`, `trakt.*`, and `sync.*` for Globals).

2) The pair via REST (`/api/pairs` or `/api/pairs/:id`), with a legacy bridge fallback.

## 4) Payload example
```jsonc
{
  "source": "PLEX",
  "target": "TRAKT",
  "mode": "one-way",
  "enabled": true,
  "features": {
    "watchlist": { "enable": true, "add": true, "remove": false },
    "ratings":   { "enable": true, "add": true, "remove": false, "types": ["movies","shows","episodes"], "mode": "all", "from_date": "" },
    "history":   { "enable": true, "add": true, "remove": false },
    "playlists": { "enable": false, "add": true, "remove": false }
  }
}
```
