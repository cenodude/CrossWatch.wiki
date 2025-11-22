# Scripts

The folder /scripts/ contains **standalone helper scripts** for CrossWatch.

They are **not used by the CrossWatch app or sync engine**.  
You run them manually when you need to fix/clean something in a provider.

---

## Why these exist

Sometimes you want a clean provider state without changing CrossWatch itself.

Examples:
- You tested syncs and want to wipe the mess.
- You’re switching your “source of truth” and want a fresh start.
- Your watched / rating data got corrupted and you’d rather reset than debug.

These scripts are the “do it once, do it manually, do it carefully” tools.

---

## Requirements

Scripts read your existing CrossWatch config:

`/config/config.json`

So you don’t need to re-enter credentials, **but your provider blocks must be present**.

---

## Available scripts

### `jellyfin_emby_cleanup.py`

Utility for Jellyfin and/or Emby to **inspect or reset user state**.

**What it can do**
- Show Jellyfin watched history
- Show Jellyfin personal ratings
- Show Emby watched history
- Remove Jellyfin watched history
- Remove Jellyfin ratings
- Remove Emby watched history
- Full Jellyfin clean (history + ratings)

**What it needs in config**  
At least one of these provider blocks:

```json
{
  "jellyfin": {
    "server": "http://your-jellyfin:8096",
    "access_token": "TOKEN",
    "user_id": "USER_ID"
  },
  "emby": {
    "server": "http://your-emby:8096",
    "access_token": "TOKEN",
    "user_id": "USER_ID"
  }
}
```

If neither provider is configured, the script exits.

---

## How to run

From inside the container (or wherever the scripts are reachable):

```bash
python /scripts/jellyfin_emby_cleanup.py
```

You’ll get a menu with numbered actions.

---

## Safety notes (read before you press 4/5/6/7)

- Deletes are **permanent**. No undo.
- You must type `YES` to confirm destructive actions.
- Only affects the configured **user profile**, not the whole server.
- After clearing, the next CrossWatch sync may re-apply history/ratings depending on your pairs.

If you’re unsure, use the **Show** options first.