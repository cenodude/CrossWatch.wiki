# Appendix – Example Pair

```jsonc
{
  "source": "PLEX",
  "target": "TRAKT",
  "mode": "one-way",
  "enabled": true,
  "features": {
    "watchlist": { "enable": true,  "add": true,  "remove": false },
    "ratings":   { "enable": false, "add": false, "remove": false, "types": ["movies","shows"], "mode": "only_new" },
    "history":   { "enable": true,  "add": true,  "remove": false },
    "playlists": { "enable": false, "add": true,  "remove": false }
  }
}
```
Copy, tweak, and import via UI do not edit the `config.json`.
