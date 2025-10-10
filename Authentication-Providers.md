
## How it works
- Connect each provider (Plex, Jellyfin, Trakt, SIMKL) once.
- The app stores a token locally and uses it for API calls during sync.
- If a token expires, you’ll be prompted to refresh or reconnect.

### Jellyfin
Connect with your server URL and a user token (or generate one from credentials). Pick the right user/library scope. If problems persist, re-generate the token.

### Plex
Sign in and approve the app. A Plex account token is stored (not your password). Prefer HTTPS/local addresses when available.

### SIMKL
Approve the app (OAuth or device PIN). You get a long-lived access token. If lists look stale, reconnect or run a fresh read.

### Trakt
Approve the app in your browser. If access is revoked or expired, reconnect; automatic refresh is attempted where supported.

**Where credentials live**
- Tokens are stored locally. You can remove a connection at any time; the next sync will prompt you to sign in again.

**Auth troubleshooting**
- **Connected but sync fails** → Check server URLs and token validity.
- **Keeps asking to sign in** → Remove credentials and reconnect.
- **Local-only server** → Use your LAN/secure address.
