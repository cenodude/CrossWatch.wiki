# Getting Started

<div align="center">
<strong>⚠️ EARLY DEVELOPMENT</strong><br>
This project is unstable and may break.<br>
<strong>Always back up your data before use. For Plex, Emby and Jellyfin in /scripts i've created some snapshot/backup tools.</strong><br>
<strong>Use both the provider specific backups (SIMKL, TRAKT etc) and the internal CrossWatch tracker for snapshots</strong>
</div>
<br>

> ⚠️ SECURITY WARNING  
> CrossWatch is **NOT** designed to be exposed directly to the public internet.  
> **Do not** port-forward `8787` from your router or publish the web UI without proper protection.
>
> Recommended access patterns:
> - Use CrossWatch only on your **local network**, or
> - Access it over a **VPN** (WireGuard, Tailscale, etc.), or
> - Put it behind a **reverse proxy** with **HTTPS + authentication**.
>
> CrossWatch does not have authentication, so if an attacker can reach the web UI, they can modify sync pairs, tokens and settings, potentially causing
> data loss, account issues, or leaking library metadata.

## 🐳 Run as Container

```bash
docker run -d \
  --name crosswatch \
  -p 8787:8787 \
  -v /path/to/config:/config \
  -e TZ=Europe/Amsterdam \
  ghcr.io/cenodude/crosswatch:latest
