# Whitelisting – Controlling which libraries are synced**

Whitelisting tells CrossWatch **which libraries to touch** for each provider and feature.

We have two layers:
1. **Server-level whitelist** – lives in provider settings; applies to **all pairs** that use that provider.
2. **Pair-level whitelist** – lives in the pair modal; applies only to **that specific pair**.

If you never touch any whitelist, CrossWatch will try to see **all libraries** it can reach for a provider.

**IMPORTANT:** server-level is maintained by the orchestrator and pair-level by the sync modules/adapters. Some features such as the dashboard depends on the orchestrator state.json. So when using pair-level whitelisting, it can effect these functions.

---
## Why whitelisting exists
- You don’t want CrossWatch to crawl **20 libraries** if you only care about *Movies* and *TV-Shows*.
- Some libraries (e.g. *Live TV*, *Music*, *Photos*) are noise for history/ratings.
- Large libraries cost time and API calls.

Whitelists keep sync focused and predictable.

---
## 1. Server-level whitelisting (provider settings)
Server-level whitelists live in **Settings → Authentication Providers** **for Plex, Emby and Jellyfin.**

They define, per authentication provider and per feature (currently **history** and **ratings**):
- Which libraries CrossWatch is **allowed** to use for that provider.
- What becomes the **default scope** for all Pairs using that provider.

### How to set server-level whitelists

For **Plex / Jellyfin / Emby**:

1. Go to **Settings → Authentication Providers → [Plex | Jellyfin | Emby]**.
2. Make sure the server / user is connected.
3. Click **Load Libraries**.
4. Use the **chips** under **History** and **Ratings** to pick the libraries you want.
5. Click **Save**.

<img  alt="image" src="https://github.com/user-attachments/assets/283464ab-cae4-4c5b-91fd-040546c86403" />


What the values mean:
- `libraries` **empty**  
  → *No server-level filtering*. All visible libraries for that provider can be used by Pairs.
- `libraries` contains IDs (e.g. `["19","3"]`)  
  → Only those libraries are allowed for that provider/feature.

These whitelists are used by the orchestrator and will follow the selections for the pair UI.

---
## 2. Pair-level whitelisting (per sync pair)

Pair-level whitelists live inside the **Pair configuration modal**.

You’ll see a block like:

> **Pair library whitelist**  
> Empty = use server-level whitelist.

With rows for:

- **History**
- **Ratings**

and chips for each library (Movies, Kids, etc.).

### How to use pair-level whitelists
1. Go to **Pairs**.
2. Click **Edit** on the pair you care about (e.g. `PLEX → SIMKL`).
3. Click on **Providers** and then **Plex, Emby or Jellyfin**
4. Click **Load Libraries** if it isnt populated allready.
5. For **History** and/or **Ratings**, click the chips to toggle them **on/off**.
6. Save the pair.

<img alt="image" src="https://github.com/user-attachments/assets/553fbac5-1b4e-4c63-a81c-33c60062b51f" />

Pair-level selection is stored inside the pair config and only applies to that one pair.

---
## 3. How server- and pair-level whitelists interact

Think of it as:
> **Server-level = maximum allowed scope** maintained by the orchestrator
> **Pair-level = per-pair subset** maintained by each sync module/adapter

### Use Cases
**1) No server whitelist, no pair whitelist**

Result:  
➡️ All libraries for that provider are used for that feature.

---
**2) Server whitelist set, pair whitelist empty**

- Server `libraries = ["19","3"]`.
- Pair whitelist row left empty.

Result:  
➡️ Pair uses **all libraries from the server-level whitelist** (19 and 3).  
➡️ Nothing outside the server whitelist can be used.

---
**3) Server whitelist set, pair whitelist set**

- Server `libraries = ["19","3"]`.
- In the pair you only enable library `19`.

Result:  
➡️ Pair uses only **library 19**.  
➡️ Library 3 is allowed globally, but not for this pair.

---
**4) Pair tries to pick a library outside server-level scope**

This cannot happen:
- The pair modal only shows libraries that are allowed by the **server-level whitelist**.
- If you want a library to show up in a pair, you must first allow it in the provider settings.

---
## 4. Troubleshooting
**I still see insight dashboard has a large amount of ratings/history.**
- Because the Insights dashboard is mainly built around the orchestrator instead of individual sync modules/adapters, this affects what it shows. For example, if you have no whitelist at server level but do have a whitelist in a pair, the Insights dashboard will still show all items
- Best is to match server-level whitelisting with your pair-level whitelisting as close as possible.

**I have whitelisting in a pair, but it doesn’t seem to work?**
- Check your `config.json` for that pair and make sure you have a `libraries` block in **history** and/or **ratings**, for example:
  ```json
  "pairs": [
    {
      "source": "PLEX",
      "target": "SIMKL",
      "features": {
        "history": {
          "enable": true,
          "add": true,
          "remove": false,
          "libraries": {
            "PLEX": [
              "9"         <-- check for a number!
 
**Sync ignores a library even though it appears in the pair.**

- Confirm:
  - Library is selected in **provider settings** *and*
  - Library chip is **on** in the **Pair library whitelist**.
- Re-run sync and check logs for the provider; whitelisting is logged as part of the query.

**I want to reset and let CrossWatch see everything again.**
- In provider settings, clear all selected libraries for that feature so `libraries` becomes `[]`.
- In each pair, clear the Pair whitelist for that feature (no chips selected).
- Save and re-run sync.

---
Whitelisting is optional, but once you have large or messy setups it’s a good idea to scope things down here first, instead of hunting issues after the fact. If you dont have pair specific requirements, than only add whitelisting at server-level. Only add both whitelisting at server-level and Pair-level if you need more customization. Best is whitelisting only at server-level as you will lose correct insight on the dashboard when using pair-level whitelisting.