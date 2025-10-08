# Troubleshooting

## Safe resets
- **Clear State** — wipes derived state (snapshots, shadows, etc.).
- **Clear Cache** — purges HTTP/data caches.
- **Reset Statistics** — clears local insights counters.

## Debugging
- Turn on **Debug** in **Settings → Maintenance** (or set `runtime.debug=true`).
- Use **Dry run** to validate plans before writes.

## Guard rails that may block writes
- **Drop guard**: refuses suspect runs when a source suddenly shrinks.
- **Tombstones**: keep delete markers to prevent ping‑pong (`tombstone_ttl_days`).
- **Blackbox**: auto‑blocks flappy titles after repeated unresolved/fail events; decays after `cooldown_days`.
