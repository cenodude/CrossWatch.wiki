
## Pick your path

| I want… | Go here | What you’ll set up |
|---|---|---|
| **Sync data** (watchlist / ratings / history) | [Scenario 1 - Syncing](#scenario-1---syncing) | Auth providers to Pair(s) to Optional metadata to Sync |
| **Real-time scrobbling** (play/pause/stop to Trakt/SIMKL) | [Scenario 2 - Webhook or Watcher](#scenario-2---webhook-or-watcher) | Auth providers to Choose mode to Optional auto remove and autostart |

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
> Do not expose port **8787** to the public internet. Use LAN only, a VPN, or a reverse proxy with auth and HTTPS.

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

### 1) Configure authentication providers
Go to **Settings → Authentication** and connect what you need, for example:
- Plex / Jellyfin / Emby (media server)
- Trakt / SIMKL / etc. (tracker)

### 2) Configure pairs
Go to **Pairs** and create **one pair** first.

**Golden rule:** start **one-way**, default settings, **one feature**.  
When it behaves, expand.

**Recommended first run setup**
- Mode: **One-way**
- Feature: pick **one**
  - Watchlist
  - Ratings
  - History
- If uncertain enable **Dry run** (no writes)
- Sync from your media server to your tracker. For now ignore the internal CrossWatch tracker. That is for later.

> [!TIP]
> Dry run lets you preview the plan. Use **Analyzer** for troubleshooting. Use **Editor** for manual policy and blocking.

### 3) Configure a metadata provider (recommended)
Go to **Settings → Metadata** and add **TMDb** (API key).  
This improves matching, reduces missing peer.

### 4) Sync
Run Sync. Review results. Fix IDs where needed. Repeat.

**Do not go from 0 to everything.** Scale it up step by step.

---

## Scenario 2 - Webhook or Watcher

# Scrobbling mode (real-time)

> Goal: real-time scrobbling: **play/pause/stop to Trakt and or SIMKL**.
>
> Follow the flowchart to choose the scrobble mode. My advice:
> - **Plex use Watcher first (always)**
>   - If Watcher fails **and** you have **Plex Pass** you can fallback to **Webhook**
> - **Emby use Watcher** (no Emby Premiere needed)
> - **Jellyfin use Webhook** (there is no Watcher option)

```mermaid
flowchart TD
  A[Connect Media server and Trakt and or SIMKL] --> B{Pick scrobble mode}

  %% Plex logic: always try Watcher first
  B -->|Plex| P[Use Watcher first]
  P --> P1[Enable Watcher in CrossWatch]
  P1 --> P2{Watcher working?}
  P2 -->|Yes| H[Optional: autostart and auto remove watchlist]
  P2 -->|No| P3{Have Plex Pass?}
  P3 -->|Yes| PW[Fallback to Webhook]
  P3 -->|No| PX[Fix Watcher - Webhook fallback needs Plex Pass]

  %% Emby logic: watcher only
  B -->|Emby| E[Use Watcher]
  E --> E1[Enable Watcher in CrossWatch]
  E1 --> H

  %% Jellyfin logic: webhook only
  B -->|Jellyfin| J[Use Webhook]
  J --> JW[Enable Webhook in CrossWatch]
  JW --> JG[Paste endpoint into server plugin or server settings]
  JG --> H

  %% Webhook enable + setup (shared)
  PW --> W1[Enable Webhook in CrossWatch]
  W1 --> W2[Paste endpoint into server plugin or server settings]
  W2 --> H
```

### 1) Configure authentication providers
You need:
- **Trakt and or SIMKL** for Watcher scrobbling
- **Trakt** for Webhook scrobbling
- Plex / Jellyfin / Emby

### 2) Choose your mode

| Server | Best choice | Why |
|---|---|---|
| **Jellyfin** | **Webhook** | Jellyfin webhook plugin is the clean path |
| **Plex** | **Watcher** | Best practice and no Plex Pass needed |
| **Emby** | **Watcher** | Best practice and no Emby Premiere needed |

> [!NOTE]
> CrossWatch blocks enabling **Watcher** and **Webhook** at the same time. Pick one scrobble mode.

### 3) Enable the mode in CrossWatch
Go to **Settings → Scrobbler**:
- Enable **Watcher** or **Webhook**
- Optional:
  - **Filtering**. Use this if multiple users share your media server.
    - **Emby and Jellyfin Webhook:** filter users in the Emby and Jellyfin webhook settings, not in CrossWatch.
    - **Plex Webhook:** Plex webhooks do not support user filtering, so configure filtering in CrossWatch.
  - **Auto remove from Watchlist** when a movie is finished
  - **Autostart**. Watcher only. Webhooks are always listening.

### 4a) If you picked Webhook
CrossWatch exposes endpoints like:
- Plex: `http://YOUR_HOST:8787/webhook/plextrakt`
- Jellyfin: `http://YOUR_HOST:8787/webhook/jellyfintrakt`
- Emby: `http://YOUR_HOST:8787/webhook/embytrakt`

For Plex you are done. For Jellyfin/Emby read the Webhook wiki since it requires specific configuration:  
https://github.com/cenodude/CrossWatch/wiki/Webhook

### 4b) If you picked Watcher
You are done.
