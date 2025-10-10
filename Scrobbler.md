## What it is

Live progress tracking. While you watch, the app can report:
- **Now watching** / progress updates
- **Paused** / **Stopped**
- **Completed** when enough is watched

This keeps your “Up Next” and history correct across services and devices.

## How it works
1. Detect playback from the source (Plex).
2. Map the item to canonical IDs.
3. Send periodic progress (“heartbeats”).
4. Mark as completed once thresholds are met.
5. Retry and queue if the network is flaky.

## What counts as “watched”
- **Thresholds** – Minimum time and/or percent (e.g., ~80%).
- **Credits handling** – Optional grace so skipping credits still counts.
- **Minimum duration** – Ignore very short clips unless enabled.

**Provider notes**
- Sources sink (Plex): read play/pause/position; coalesce rapid scrubbing; buffer if targets are down.
- Destinations dump (TRAKT): accept progress and completion updates; optional “check-in” that auto-completes after a timeout.

**Scrobble settings**
- Completion thresholds; heartbeat interval; offline queue & flush; per-provider on/off.

**Scrobble troubleshooting**
- **Never completes** → Lower the threshold or ensure total duration is available.
- **Duplicates** → Reduce heartbeat frequency; verify ID mapping.
- **Progress stuck** → Ensure the player reports positions.
- **Offline periods** → Enable queue/flush.