# Scripts

The folder `/scripts/` contains **standalone helper scripts** for CrossWatch.

They are **not used by the CrossWatch app or sync engine**.  
You run them manually when you need to inspect, fix, clean, or snapshot a provider.

> **Important:** The “backup” feature in these scripts is **not a full server backup**.  
> It only exports user-facing state (history/ratings/watchlist) via the provider APIs.  
> It does **not** touch or dump provider databases, metadata stores, or server config.  
> Think of it as a *CrossWatch-level snapshot*, not a disaster-recovery backup.

---

## Why these exist
Sometimes you want a clean provider state without touching CrossWatch itself.

Examples:
- You tested syncs and want to wipe the mess.
- You’re switching your source of truth and want a fresh start.
- Your watched / rating data got corrupted and you’d rather reset than debug.
- You want a quick snapshot before doing something destructive.

These scripts are the “do it once, manually, carefully” tools.

---

## Requirements

Scripts read your existing CrossWatch config:

`/config/config.json`

So you don’t need to re-enter credentials, **but provider blocks must be present**.

Backups are stored in:
`/config/backups/`

---

## Available scripts

### `plex_cleanup.py`

Utility for Plex to **inspect, reset, backup, or restore user state** (watchlist, history, ratings).

**What it can do**
- Show Plex watchlist
- Show Plex watched history
- Show Plex personal ratings
- Remove Plex watchlist
- Remove Plex history (unscrobble)
- Remove Plex ratings
- Backup Plex (watchlist + history + ratings)
- Restore Plex from backup
- Full Plex clean (watchlist + history + ratings)

**What it needs in config**
```json
{
  "plex": {
    "server_url": "http://your-plex:32400",
    "account_token": "TOKEN",
    "account_id": 12345
  }
}
```

---

### `jellyfin_cleanup.py`

Utility for Jellyfin to **inspect/reset history and ratings**, plus snapshot/restore.

**What it can do**
- Show Jellyfin watched history
- Show Jellyfin personal ratings
- Remove Jellyfin watched history
- Remove Jellyfin ratings
- Full Jellyfin clean (history + ratings)
- Snapshot Jellyfin (history + ratings)
- Restore Jellyfin from snapshot (history / ratings / both)

**What it needs in config**
```json
{
  "jellyfin": {
    "server": "http://your-jellyfin:8096",
    "access_token": "TOKEN",
    "user_id": "USER_ID"
  }
}
```

---

### `emby_cleanup.py`

Utility for Emby to **inspect/reset watched history**, plus snapshot/restore.

**What it can do**
- Show Emby watched history
- Remove Emby watched history
- Snapshot Emby history
- Restore Emby history from snapshot

**What it needs in config**
```json
{
  "emby": {
    "server": "http://your-emby:8096",
    "access_token": "TOKEN",
    "user_id": "USER_ID"
  }
}
```

---

## How to run

From inside the container (or wherever the scripts are reachable):

```bash
/scripts/plex_cleanup.py
/scripts/jellyfin_cleanup.py
/scripts/emby_cleanup.py
```

You’ll get a menu with numbered actions.

---

## Safety notes (read before you nuke stuff)

- Deletes are **permanent**. No undo button. No “oops”.
- You must type `YES` to confirm destructive actions.
- Actions apply to the configured **user profile**, not the whole server.
- After clearing, the next CrossWatch sync may re-apply history/ratings/watchlist depending on your pairs.

If you’re unsure, use the **Show** options first.