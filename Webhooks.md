# Webhooks (Plex ➜ Trakt)

## What they are
Real-time notifications from other services (e.g., *play*, *pause*, *stop*). No polling: providers POST a small payload to your endpoint and we act immediately.

---

## Supported providers
- **Plex ➜ Trakt** scrobbling via `POST /webhook/trakt`

> Content-types accepted:  
> `multipart/form-data` (Plex default), `application/x-www-form-urlencoded` (with a `payload` field), and raw `application/json`.

---

## Security & verification
- **Signed requests (Plex)** – Set `plex.webhook_secret` in `config.json`. We verify `X-Plex-Signature = base64(HMAC-SHA1(secret, raw_body))`.
- **HTTPS** – Expose the endpoint over HTTPS (proxy/ingress recommended).
- **Filters** – Optional allow-list for usernames and a specific Plex Server UUID.

---

## Events we handle
- `media.play` → Trakt **start**
- `media.resume` → Trakt **start**
- `media.pause` → Trakt **pause**
- `media.stop` / `media.scrobble` → Trakt **stop** (with guardrails)

**Typical payload fields**
- `Account.title` (username), `Server.uuid`, `Metadata` (type/movie/episode, title, year, guids), progress (`viewOffset` / `duration`)

---

## Behavior & rules (parity with the watcher)
- **Debounce** pauses: ignore micro-pauses shorter than `scrobble.webhook.pause_debounce_seconds` (default **5s**).
- **Late start suppression**: drop `start` when progress ≥ `scrobble.webhook.suppress_start_at` (default **99%**).
- **STOP demotion**:
  - If progress `< scrobble.trakt.stop_pause_threshold` (default **80%**) → send **pause** instead of stop.
  - Always **stop** when progress ≥ `scrobble.trakt.force_stop_at` (default **95%**).
  - Large last-minute jumps may be demoted to **pause** to avoid false “watched”.
- **Progress regress clamp**: tolerate small backwards jumps up to `scrobble.trakt.regress_tolerance_percent` (default **5%**).
- **Dedup**: identical events within 1s are ignored.
- **ID resolution**:
  - Prefers **show-friendly IDs** for episodes (`tvdb → tmdb → imdb`), **movie-friendly** for films (`tmdb → imdb → tvdb`).
  - If a Trakt 404 occurs, tries alternatives (episode IDs, show IDs + S/E, title/year) and finally an **episode GUID search**.

---

## Endpoint
```
POST /webhook/trakt
```

**Success response:** HTTP 200 JSON with `{ ok: true, action: "/scrobble/..." }`  
**Ignored:** HTTP 200 `{ ok: true, ignored: true }` (filtered user/server, unknown media type, dedup, etc.)

---

## Observability

**Console logs** show `SCROBBLE` lines.  
From the API:
```
GET  /debug/watch/logs?tags=SCROBBLE&tail=200
```
Shows recent webhook/scrobble logs (same buffer the UI uses).

---

## Troubleshooting

- **401/403 (webhook)** – Missing/invalid `X-Plex-Signature` or wrong `plex.webhook_secret`.
- **404 (Trakt)** – ID mismatch. We auto-retry with alternative IDs and title/year; if it persists, check that Plex GUIDs (tmdb/tvdb/imdb) are present on the item.
- **200 + ignored** – Filtered by `username_whitelist` or `server_uuid`, duplicate event, unknown media type.
- **No logs** – Ensure your route is mounted (`/docs`), `scrobble.enabled=true`, `mode="webhook"`, and use the API log endpoint above.
- **429/5xx (Trakt)** – We back off and retry once automatically.

---

## Notes
- Endpoint only mutates Trakt; it doesn’t change Plex libraries.
- Episode matching: we prefer show IDs + season/episode when episode-level IDs are missing.
- All thresholds and filters are runtime-configurable via settings
