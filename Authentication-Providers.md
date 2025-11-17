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
Sign in and approve the app. We store your **account token** (not your password). Prefer  **local PMS address** when available. If you run multiple servers, set the **Server UUID** where needed.

<img width="776" height="455" alt="image" src="https://github.com/user-attachments/assets/88d19074-d979-4a23-8f12-ce94dce725ad" />
* Step 1: Click on **CONNECT PLEX**
* Step 2: New Tab/browser will open with PLEX to enter PIN. Copy/paste the PIN from the **link code (PIN)** field
* Step 3: Within approx 10 seconds seconds the Current Token should have a token. If not repeat step 1 after 5 minutes.
* Step 4: Click on** Settings**
* Step 5: Make sure your **Server URL, Username and Account_ID** is filled in. For PMS Owner this should be **ID 1**
* Step 6: Click on Load Libraries; if you see your libraries. you're good to go. Click on the **SAVE BUTTON**

_TIPS: if you have issues, user your local server IP address; such as http://192.168.1.1:32400 _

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
