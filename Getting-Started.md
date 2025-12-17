# CrossWatch Quick Start

<div align="center">

### ⚠️ Early development
CrossWatch is still evolving and **can break**.  
**Use provider backups (SIMKL / Trakt / etc.) _and_ CrossWatch tracker exports** before you start experimenting.

</div>

---
## Pick your path

| ✅ I want… | Go here | What you’ll set up |
|---|---|---|
| **Sync data** (watchlist / ratings / history) | [Scenario 1 — Syncing](#scenario-1--syncing) | Auth providers → Pair(s) → (Optional) Metadata → Sync |
| **Real-time scrobbling** (play/pause/stop → Trakt/SIMKL) | [Scenario 2 — Webhook or Watcher](#scenario-2--webhook-or-watcher) | Auth providers → Choose mode → (Optional) auto-remove + autostart |

---

## Run CrossWatch

### 🐳 Docker (quick run)

```bash
docker run -d \
  --name crosswatch \
  -p 8787:8787 \
  -v /path/to/config:/config \
  -e TZ=Europe/Amsterdam \
  ghcr.io/cenodude/crosswatch:latest
```

Open the UI:  
**http://localhost:8787**

> [!WARNING]
> **Security:** CrossWatch has **no built-in authentication**.  
> Don’t expose port **8787** to the public internet. Use LAN only, a VPN, or a reverse proxy with auth + HTTPS.

### Docker Compose (cleaner)

```yaml
services:
  crosswatch:
    image: ghcr.io/cenodude/crosswatch:latest
    container_name: crosswatch
    ports:
      - "8787:8787"
    environment:
      - TZ=Europe/Amsterdam
    volumes:
      - /path/to/config:/config
    restart: unless-stopped
```
---

## Scenario 1 - Syncing

> Goal: keep **watchlist / ratings / history** aligned between providers.

### 1) Configure 1+ authentication providers
Go to **Settings → Authentication** and connect what you need, for example:
- Plex / Jellyfin / Emby (your media server)
- Trakt / SIMKL / etc. (your tracker)

### 2) Configure 1+ pairs (start small)
Go to sync providers **Pairs** and create **one pair** first.

**Golden rule:** start **one-way**, default settings, **one feature**.  
When it behaves, expand.

**Recommended first run setup**
- Mode: **One-way**
- Feature: pick **one** of:
  - ✅ Watchlist
  - ✅ Ratings
  - ✅ History
- If you’re uncertain: enable **Dry run** (no writes)
- Sync from your media server to your tracker. For now, ignore the internal CrossWatch tracker, that’s for later.

> [!TIP]
> Dry run lets you preview the plan. Use **Analyzer** for “why didn’t this sync?” and **Editor** for manual policy / blocking / tracker fixes.

### 3) (Optional, but highly recommended) Configure a metadata provider
Go to **Settings → Metadata** and add **TMDb** (API key).  
This improves matching (IDs), reduces “missing peer”.

### 4) Sync sync sync
Run Sync. Review results. Fix IDs where needed. Repeat.

**Don’t go from 0 to everything.** Scale it up step by step.

---

## Scenario 2 - Webhook or Watcher

> Goal: real-time scrobbling: **play/pause/stop → Trakt (and/or SIMKL)**.

Follow the flowchart to choose the right scrobble mode. My advice:
- **Plex or Emby then use Watcher** (best default and no Plex Pass / Emby Premiere needed)
- **Jellyfin use Webhook** (cleanest integration) and also there is no watcher option available for Jellyfin

```mermaid
flowchart TD
  A[Connect Media server and Trakt and/or SIMKL] --> B{Pick scrobble mode}
  B -->|Watcher| C[No Emby Premiere or Plex Pass? Use Watcher]
  B -->|Webhook| D[Have Emby Premiere / Plex Pass or using Jellyfin? Use Webhook]
  C --> E[Enable Watcher in CrossWatch]
  D --> F[Enable Webhook in CrossWatch]
  F --> G[Paste endpoint into server plugin/settings]
  E --> H[Optional: in watcher autostart + auto-remove watchlist in watcher or webhook]
  G --> H
```

### 1) Configure authentication providers
You need:
- **Trakt or/and SIMKL** (required for scrobbling in watcher)
- **Trakt** (required for webhooks)
- Your media server provider: **Plex / Jellyfin / Emby**

### 2) Choose your mode (recommendations)

| Server | Best choice | Why |
|---|---|---|
| **Jellyfin** | **Webhook** | Jellyfin webhook plugin is the clean path |
| **Plex** | **Watcher** | Best practice and No Plex Pass needed |
| **Emby** | **Watcher** | Best practice and No Emby Premiere needed |

> [!NOTE]
> CrossWatch intentionally blocks enabling **Watcher and Webhook** at the same time. Pick one scrobble mode.

### 3) Enable the mode in CrossWatch
Go to **Settings → Scrobbler**:
- Enable **Watcher** _or_ **Webhook**
- Optional:
  - **Filtering** — use this if multiple users share your media server.
    - **Emby/Jellyfin (Webhook):** filter users in the **Emby/Jellyfin webhook settings**, not in CrossWatch.
    - **Plex (Webhook):** Plex webhooks don’t support user filtering, so configure filtering **in CrossWatch**.
  - ✅ **Auto-remove from Watchlist** (when a movie is finished)
  - ✅ **Autostart** (starts when CrossWatch starts) Watcher only option as webhooks are automatically started.

### 4a) If you picked Webhook: paste the endpoint into your server
CrossWatch exposes endpoints like:
- Plex → `http://YOUR_HOST:8787/webhook/plextrakt`
- Jellyfin → `http://YOUR_HOST:8787/webhook/jellyfintrakt`
- Emby → `http://YOUR_HOST:8787/webhook/embytrakt`

For Plex you're done but read the [Webhook WIKI](https://github.com/cenodude/CrossWatch/wiki/Webhook) as they require specific configuration.

### 4b) If you picked Watcher: you're done. 
---

## First-run checklist (copy/paste)

- [ ] Run container and open UI
- [ ] Connect auth providers in Settings → Authentication
- [ ] Connect sync providers and Create **one** pair (one-way)
- [ ] Enable **one** feature
- [ ] (Optional) turn on **Dry run**
- [ ] Add TMDb metadata key (recommended)
- [ ] Run Sync
- [ ] Inspect issues in Analyzer, fix IDs where needed
- [ ] Expand features/pairs gradually

---
