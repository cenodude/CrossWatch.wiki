# How it works — Auth & Tokens

- Connect each provider once (**Plex, Jellyfin, Emby, Trakt, SIMKL and Mdblist**).
- We store a token locally and use it for API calls during sync.
- If a token dies, you’ll reconnect. No drama.

---
## Jellyfin
Connect with your **Server URL** and a **User token** (or generate from username/password). Pick the correct **user** and (optionally) **library scope**. If things get weird, re‑generate the token and verify the URL.

## Emby
Same playbook as Jellyfin. Use your **Server URL** and **API key / User token**. Select the right **user** and (optionally) **library scope**. If requests fail, issue a new token from the dashboard and confirm the base URL (HTTP/HTTPS) is reachable from CrossWatch.

## Plex
Sign in and approve the app. We store your **account token** (not your password). Prefer **HTTPS** or a **local address** when available. If you run multiple servers, set the **Server UUID** where needed.

## SIMKL
Approve the app (OAuth or device PIN). You get a **long‑lived access token**. If lists look stale, reconnect or trigger a fresh read to bust caches.

## Trakt
Approve the app in your browser. If access is revoked or expired, reconnect. We attempt **automatic refresh** where supported.

## Mdblist
Connect your API, that's it.

---
## Where credentials live
Tokens are stored **locally**. You can remove a connection at any time; the next sync will prompt you to sign in again.

---
## Auth troubleshooting
- **Connected but sync fails** → Check server URLs, SSL settings, and token validity (Jellyfin/Emby/Plex).  
- **Keeps asking to sign in** → Remove credentials and reconnect (Trakt/SIMKL/Plex).  
- **Local‑only server** → Use your LAN/secure address; avoid DNS names that your CrossWatch host can’t resolve.  
- **Multiple users/servers** → Confirm you selected the right user and, if applicable, the correct server UUID or library scope.
