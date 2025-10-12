## What they are
Real-time notifications from other services (e.g., a play starts, an item is added). No need to poll; they POST a small JSON payload to your endpoint.

**DO NOT USE WEBHOOK AT THE MOMENT, USE THE WATCHER. ITS BETTER AND WORKS.. WEBHOOK DOES NOT WORK**

## Supported providers
Plex with Trakt. 

## Security & verification
- **Signed requests** – Many providers sign the payload. Configure a secret so we can verify it.
- **Timestamps** – Old/replayed requests are rejected within a time window.
- **HTTPS** – Always expose webhook endpoints over HTTPS.

## Events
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
- Enable webhooks in the settings
- Optionally filter which events you accept 

## Webhook troubleshooting
- **401/403** – Missing or wrong signature/secret.
- **400** – Malformed payload; send valid JSON.
- **Ignored** – Not in your allowed filters or a duplicate.
- **No effect** – Unknown item; check external IDs in the payload.