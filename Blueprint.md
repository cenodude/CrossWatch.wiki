# Interface Settings

## What these settings control
- **Pairs & modes** – Pick which providers sync, the direction (one-way or two-way), and which features are active.
- **Runtime controls** – Debug level, write batching, and cache windows for faster runs and better diagnostics.
- **Provider scoping** – Server URLs, users, and libraries for platforms like Plex and Jellyfin.

## Runtime settings (plain English)
These affect how sync runs behave globally:
- **Debug level** – Off, On, On + module details, or Full (includes network details). Use Full only for troubleshooting.
- **Snapshot cache (TTL)** – Reuses “present” views for a short time to speed up repeated runs.
- **Batching & pause** – Writes happen in batches with a small delay to avoid rate limits.

## Pairs & features
- **Pair** – Source → Target (e.g., Plex → Jellyfin).
- **Mode** – One-way (target follows source) or Two-way (conflicts resolved by policy).
- **Features** – Enable per pair: Watchlist, History, Ratings, Playlists.
  - For each feature, choose whether **Add** and/or **Remove** is allowed.

## Important knobs you’ll see
- **Debug level** – How chatty logs are.
- **Snapshot cache** – How long we reuse “present” data before re-reading.
- **Apply batch size** – How many items we write per batch.
- **Pause between batches** – Short delay to keep providers happy.
- **Pair mode** – One-way or two-way sync.
- **Feature toggles** – Enable Watchlist/History/Ratings/Playlists and pick add/remove behavior.
- **Server URL / User / Library** – Scope for providers like Plex/Jellyfin.

## Pair Config modal
Controls per-pair options like mode, enabled features, and add/remove behavior. Inputs are pre-validated; some panels show previews where helpful.

## Saving & applying
- Changes are saved from the UI and used on the next run.
- If a run is already in progress, some settings take effect on the following run.

---

## Pair Config

Options are grouped by the selected **feature**.

### Globals
Core safety and behavior toggles applied to the current pair.

| Control | What it does | Notes |
|---|---|---|
| **Dry run** | Simulates the run — **no writes** happen. | Ideal for first-time testing. |
| **Verify after write** | Re-checks a small sample after writes. | Adds a little runtime; improves confidence. |
| **Drop guard** | Protects against empty source snapshots. | Prevents wiping the target if the source momentarily reports 0 items. |
| **Allow mass delete** | Permits bulk removals when required. | Use with care. |
| **Tombstone retention (days)** | How long to keep delete markers. | Avoids re-adding recently removed items. |
| **Include observed deletes** | Treats provider-observed deletes as intentional. | Helps reflect removals done outside the app. |

**Blackbox** (advanced staging)
- **Enabled** — Turn the Blackbox staging area on.
- **Pair-scoped** — Keep Blackbox state isolated per pair.
- **Promote after (days)** — Move items out of Blackbox after N days.
- **Unresolved days** — How long to keep items with missing IDs/details.
- **Cooldown (days)** — Grace period after churn to prevent flip-flopping.

> Blackbox is a **quarantine/staging area** for uncertain changes (e.g., unresolved IDs or rapid changes). It reduces flapping and gives providers time to converge before promoting changes.

---

### Watchlist
Basic enablement and behavior for “plan-to-watch” items.

| Control | What it does |
|---|---|
| **Enable** | Turns watchlist sync on/off for this pair. |
| **Add** | Adds items missing on the target. |
| **Remove** | Removes items not present on the source. |

**Jellyfin specifics** (no native watchlist)
- **Mode** – Choose **Favorites**, **Playlist**, or **Collections** as the watchlist mechanism.
- **Name** – For playlist/collection mode, set the name (default “Watchlist”).

> Tip: Prefer **Favorites** or **Collections** for simplicity and stability.

---

### Ratings
Control rating synchronization and scope.

| Control | What it does |
|---|---|
| **Enable** | Turns ratings sync on/off. |
| **Add / Update** | Adds new ratings or updates existing ones on the target. |
| **Remove (clear)** | Clears ratings on the target. |

**Scope**
- **All** – Movies, shows, and episodes.
- Or pick specific types: **Movies**, **Shows**, **Episodes**.

**History window**
- **Mode** – **All** (everything) or **From a date**.
- **From date** – Only sync ratings from this date onward (useful for backfills).

**Heads-up for some providers**
- On certain services, rating a **movie** can also mark it **completed** and surface it in “recently watched” or “my list”. Prefer narrow windows when backfilling large libraries.

---

### History
Add-only synchronization of plays.

| Control | What it does |
|---|---|
| **Enable** | Turns history sync on/off. |
| **Add** | Adds missing plays to the target. |
| **Remove** | Disabled to protect your watch history. |

> Deletions are deliberately disabled to avoid accidental loss of history.

---

### Playlists (experimental)
Sync of ordered lists.

| Control | What it does |
|---|---|
| **Enable** | Turns playlists sync on/off. |
| **Add** | Adds missing items to playlists. |
| **Remove** | Removes items not present on the source. |

> Marked **Experimental** — behavior may evolve over time.

---

### When a section is disabled
All dependent controls are visually disabled to prevent accidental edits.

## UI troubleshooting
- **Turned Debug to Full but logs are quiet** → Some flags apply on the next run or after a service restart.
- **Pair modal doesn’t save** → Check your connection to the service and try again.
- **Errors after saving** → Review your server URL/user/library scope and try a small dry-run first.

---

# Orchestrator

## What it is
The Orchestrator is the brain of the operation. It reads your settings, asks each provider what you have, computes what needs to change, and applies those changes safely.

## Responsibilities
- Load and validate configuration (pairs, features, runtime flags).
- Build **sync pairs** (e.g., Plex → Jellyfin) with feature scopes (watchlist, history, ratings, playlists).
- Query provider modules for **present snapshots** (what exists right now).
- Compute a **plan** (adds/removes per side) by diffing normalized items.
- **Apply** the plan in chunks with retries and safety checks.
- Emit **insights** and logs (changes, failures, durations).

## Key concepts
- **Pair** – A source and a target (one-way or two-way).
- **Feature** – Watchlist, history, ratings, playlists.
- **Present snapshot** – The provider’s current state used for planning.
- **Plan** – The adds/removes needed to reconcile A and B.
- **Shadow / Tombstone** – Local notes to avoid duplicates and remember intentional removals.
- **Chunking** – Batch writes to avoid timeouts and rate limits.

## How a run works
1. **Initialize** – Read your settings; apply flags (debug, batching, cache).
2. **Index** – For each enabled feature, get current snapshots from providers.
3. **Plan** – Build deltas: what to add/remove on each side; resolve conflicts in two-way mode.
4. **Apply** – Write in **chunks**; update shadows/tombstones for stability.
5. **Verify & summarize** – Optional spot-checks and a final summary (`+X / -Y` per feature).

## Modes
- **One-way (A → B)** – A is the source of truth; B follows.
- **Two-way (A ↔ B)** – Both sides contribute; a conflict policy decides.

## Configuration that matters
- Cache window for “present” reads.
- Batch size and pause for writes.
- Debug level (module and network detail when needed).
- Where to store run state (shadows, tombstones).

## Performance & reliability
- Chunking avoids rate limits/timeouts.
- Snapshots are cached briefly to speed up re-runs.
- Retries/backoff handle transient errors.
- Shadows/tombstones stabilize providers that lag or lack external IDs.

## What you’ll see during a run
- Clear start/finish markers for each feature/pair.
- Planned vs applied counts.
- Warnings for items that couldn’t be matched or written (with reasons).
- A simple end summary.

## Orchestrator troubleshooting
- **Re-adding the same items** → Enable or review the write-through shadow; check external IDs on that provider.
- **Recent changes not detected** → Lower the cache window or force a fresh read on the next run.
- **Rate limits** → Reduce batch size and/or add a small pause between batches.
- **Need more detail** → Increase debug level temporarily.

---

# Authentication

## How it works
- Connect each provider (Plex, Jellyfin, Trakt, SIMKL) once.
- The app stores a token locally and uses it for API calls during sync.
- If a token expires, you’ll be prompted to refresh or reconnect.

### Jellyfin
Connect with your server URL and a user token (or generate one from credentials). Pick the right user/library scope. If problems persist, re-generate the token.

### Plex
Sign in and approve the app. A Plex account token is stored (not your password). Prefer HTTPS/local addresses when available.

### SIMKL
Approve the app (OAuth or device PIN). You get a long-lived access token. If lists look stale, reconnect or run a fresh read.

### Trakt
Approve the app in your browser. If access is revoked or expired, reconnect; automatic refresh is attempted where supported.

**Where credentials live**
- Tokens are stored locally. You can remove a connection at any time; the next sync will prompt you to sign in again.

**Auth troubleshooting**
- **Connected but sync fails** → Check server URLs and token validity.
- **Keeps asking to sign in** → Remove credentials and reconnect.
- **Local-only server** → Use your LAN/secure address.

---

# Metadata Providers

## What metadata does
It’s the translator. Different services use different IDs or titles; metadata maps them to canonical identifiers (IMDb/TMDB/TVDB and anime sources) and normalizes titles/years. The Orchestrator relies on this to match items reliably.

## How it works
1. **Input** – Title + year, or an external ID.
2. **Resolve** – Look up canonical IDs in one or more sources.
3. **Normalize** – Unify type (movie/show/anime), title, year/first-aired, and IDs.
4. **Merge** – Combine results with a defined priority (e.g., TMDB for movies, TVDB for shows; anime via AniList/MAL/Kitsu).
5. **Deliver** – Return a clean, canonical object for planning and writing.

**Common sources**
- Movies/TV: TMDB, TVDB, IMDb  
- Anime: AniList, MyAnimeList, Kitsu

**Settings that matter**
- **Language/Locale** – Preferred language for titles/overviews.
- **Priority/Strategy** – Which source “wins” if results disagree.
- **Anime mode** – Use anime-specific sources for better mapping.

**Metadata troubleshooting**
- **Wrong match** → Override with an exact ID or adjust priority.
- **Anime off-by-one** → Switch to an anime source or use anime-friendly mapping.
- **Rate limits** → Slow down heavy backfills or enable caching.

---

# Scrobbling

## What it is
Live progress tracking. While you watch, the app can report:
- **Now watching** / progress updates
- **Paused** / **Stopped**
- **Completed** when enough is watched

This keeps your “Up Next” and history correct across services and devices.

## How it works
1. Detect playback from the source (e.g., Plex/Jellyfin).
2. Map the item to canonical IDs.
3. Send periodic progress (“heartbeats”).
4. Mark as completed once thresholds are met.
5. Retry and queue if the network is flaky.

## What counts as “watched”
- **Thresholds** – Minimum time and/or percent (e.g., ~80%).
- **Credits handling** – Optional grace so skipping credits still counts.
- **Minimum duration** – Ignore very short clips unless enabled.

**Provider notes**
- Sources (e.g., Plex/Jellyfin): read play/pause/position; coalesce rapid scrubbing; buffer if targets are down.
- Destinations (e.g., Trakt/SIMKL): accept progress and completion updates; optional “check-in” that auto-completes after a timeout.

**Scrobble settings**
- Completion thresholds; heartbeat interval; offline queue & flush; per-provider on/off.

**Scrobble troubleshooting**
- **Never completes** → Lower the threshold or ensure total duration is available.
- **Duplicates** → Reduce heartbeat frequency; verify ID mapping.
- **Progress stuck** → Ensure the player reports positions.
- **Offline periods** → Enable queue/flush.

---

# Sync Providers

## What they do
- **Index** – Read current state for each feature (watchlist, history, ratings, playlists).
- **Apply** – Add/remove items to match the Orchestrator’s plan.
- **Normalize** – Map to canonical IDs for cross-provider matches.
- **Stabilize** – Use shadows/tombstones and caching to avoid flapping.

## Contract (conceptual)
- **Index** returns a normalized snapshot for a feature.
- **Apply** performs writes and reports successes/failures.
- Providers aim to be **idempotent** and resilient (retries/backoff).

## Feature semantics
- **Watchlist** – Set-like; add/remove as needed.
- **History** – Time-aware; may include play timestamps; deduplicated.
- **Ratings** – Typically 1–10; removing may affect list membership on some services.
- **Playlists** – Ordered; may need to create and then append unique items.

## Provider specifics (high level)
- **Jellyfin** – External IDs may be sparse. A write-through shadow helps avoid repeated re-adds. Post-write reads can lag; merge live index with shadow.
- **Plex** – Scope by user/libraries. Prefer external IDs when available; title+year as a fallback.
- **SIMKL** – Activity timestamps enable efficient deltas; force a fresh read after recent changes to avoid stale caches.
- **Trakt** – Last-activity stamps support incrementals; refresh reads after writes to avoid stale cache responses.

## Knobs for stability
- **Snapshot cache** for present reads.
- **Batch size & pause** for writes.
- **Shadows/Tombstones** to prevent flip-flopping.
- **Force fresh reads** when activities move.

**Sync troubleshooting**
- **Adds keep reappearing** → Ensure the shadow is enabled where external IDs are missing (e.g., Jellyfin).
- **Recent changes not syncing** → Lower the cache window or force a fresh present read.
- **429/5xx errors** → Smaller batches, small pause, enable retries.
- **Mismatches** → Prefer exact IDs (IMDb/TMDB/TVDB).

---

# Webhooks

## What they are
Real-time notifications from other services (e.g., a play starts, an item is added). No need to poll; they POST a small JSON payload to your endpoint.

## Supported providers
Commonly used with platforms like Plex or Trakt. Others can be added similarly.

## Security & verification
- **Signed requests** – Many providers sign the payload. Configure a secret so we can verify it.
- **Timestamps** – Old/replayed requests are rejected within a time window.
- **HTTPS** – Always expose webhook endpoints over HTTPS.

## Events
Typical examples:
- `media.play`, `media.pause`, `media.resume`, `media.stop`
- `item.added`, `item.removed`
- Ratings or progress updates

**Typical fields**
- Event/type, user/account, item metadata (title/year/IDs), progress (position/duration), timestamp.

## What webhooks do here
- **Immediate updates** – Optionally reflect the change in local state.
- **Targeted syncs** – Can nudge the Orchestrator to update only the affected item.
- **De-duplication** – Ignore repeats with the same ID/timestamp.

## Configuration
- Enable webhooks in the provider.
- Set the signing secret on both sides.
- Optionally filter which events you accept (only playback, only list changes, etc.).

## Testing
- Use a webhook tester or `curl` to send sample payloads.
- Include the expected signature header if required.
- Check logs for “received / verified / applied”.

## Webhook troubleshooting
- **401/403** – Missing or wrong signature/secret.
- **400** – Malformed payload; send valid JSON.
- **Ignored** – Not in your allowed filters or a duplicate.
- **No effect** – Unknown item; check external IDs in the payload.