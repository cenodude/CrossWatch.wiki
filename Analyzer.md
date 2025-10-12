# What it is, what you need, how to use it
**TL;DR:** Analyzer scans your libraries (PLEX, JELLYFIN, TRAKT, SIMKL), finds **broken or missing matches/IDs**, and tells you **where** to fix them (usually **in Plex/Jellyfin**). No magic sync hacks—just clear pointers.

---

## What does it actually do?
- **Inventory**: collects items per provider & feature (*history*, *watchlist*, *ratings*).
- **Finds issues**:
  - `missing_peer` — item exists at the source but not at the target per your sync pairs (e.g. PLEX→SIMKL).
  - `missing_ids` — core IDs (IMDb/TMDb/TVDb) are missing.
  - `invalid_id_format` — ID looks wrong (e.g. IMDb without the `tt` prefix).
  - `key_missing_ids` / `key_ids_mismatch` — the key and the stored ID disagree.
  - `shadow_orphan` — a stale key in `.cw_state` with no corresponding item now.
- **Suggestions** to fill IDs:
  - From **peers** (same title/year/type on other providers).
  - From the **key** (if the key is `tmdb:123`, then TMDb=123 is a decent hint).
  - From **TMDb** and **Trakt** lookups (if you’ve set up API keys).

> Heads-up: Analyzer **does not edit** SIMKL/TRAKT. You fix metadata in **Plex/Jellyfin**, then run a sync again.

---

## What do I need?

- A valid `state.json` (runtime data).
- TMDb and Trakt keys (Without TMDb/Trakt keys you’ll still get peer/key-based hints, just fewer “smart” matches.)
---

## How to use the UI
- Open **Analyzer** → you’ll see a **table** (Provider, Feature, Title, Year, Type).
- **Resize** columns (drag the handles).  
- **Search** across title/year/provider/feature.  
- Toggle **IDs shown/hidden**.  
- Hit **Analyze** to run checks. The footer shows **Issues: N**.  
- Click a row to see **suggestions** and **what to do where** (usually: fix in Plex/Jellyfin).

**Footer**
- Shows **Issues: N** (counts **all `missing_peer`** across your configured pairs).
- Also shows per-provider counts (PLEX: …, SIMKL: …, etc.).
---

## Where do I fix stuff?

Rule of thumb: **fix at the source** of your sync pair.
- PLEX/JELLYFIN → SIMKL/TRAKT  
  → Use **Match** in Plex/Jellyfin (correct title/year and set **IMDb/TMDb/TVDb**).  
  → Run **sync** again.

- SIMKL/TRAKT only  
  → Analyzer won’t change them for you. Decide if you want to **import** the item to your source or **remove** it in the target service.

---

## Issue types

| Type                | Meaning                                       | Do this                                                  |
|---------------------|-----------------------------------------------|----------------------------------------------------------|
| `missing_peer`      | No counterpart at target per your pairs       | Fix IDs/match in source (usually Plex/Jellyfin) + resync |
| `missing_ids`       | IMDb/TMDb/TVDb missing                        | Set them in the source                                   |
| `invalid_id_format` | ID looks invalid                              | Fix the format (e.g. `tt1234567` for IMDb)               |
| `key_missing_ids`   | Key claims e.g. TMDb:123 but field is empty   | Put that ID in the item                                  |
| `key_ids_mismatch`  | Key ≠ field (TMDb:123 vs field=456)           | Make key and field agree                                 |
| `shadow_orphan`     | Key in `.cw_state` with no current item       | Optional cleanup                                         |

---

## What can I do with the info?
- **Triage fast**: filter by provider/feature and tackle top `missing_peer`s.
- **Fill smart**: copy suggested ID chips, fix in Plex/Jellyfin.
- **Verify**: compare footer counts with what you expect after a sync.
- **Audit**: use `ratings-audit` (API) to spot rating mismatches (PLEX vs TRAKT).

---

## API quick reference

```http
GET  /api/analyzer/state           # items + counts
GET  /api/analyzer/problems        # list of issues (see types above)
POST /api/analyzer/suggest         # body: { provider, feature, key }
POST /api/analyzer/fix             # problem-driven local fixes (normalize/add IDs)
PATCH /api/analyzer/item           # { provider, feature, key, updates:{ title?,year?,ids? } }
DELETE /api/analyzer/item          # delete local item
GET  /api/analyzer/ratings-audit   # PLEX vs TRAKT rating index audit
```

---
## Troubleshooting
- **Issues count looks too high**  
  → Check your `pairs` in `config.json`. Only `missing_peer` counts—and only according to your pairs.
- **No suggestions**  
  → Add **TMDb**/**Trakt** keys for lookups. Without keys you’ll get peer/key hints only.
- **Issue returns after sync**  
  → Source metadata wasn’t really fixed (year/ID). Refresh/refresh-metadata in Plex, then sync again.
---

