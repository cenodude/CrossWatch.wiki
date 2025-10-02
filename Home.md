# CrossWatch – FAQ & Troubleshooting

## Basics

**What is CrossWatch?**  
A self-hosted sync engine that keeps your Plex / Jellyfin / Trakt / Simkl (and friends) watchlists & ratings aligned. Clean web UI, JSON state on disk, and a simple container.

**What’s stable right now?**  
- Watchlist sync (1-way or 2-way)  
- Live scrobbling (Plex → Trakt)  
- Ratings sync
- Watch history
- playlists: present but **intentionally disabled** until hardened

**Where does CrossWatch store my stuff?**  
Inside the container at `/config` (mounted from your host), e.g.:
