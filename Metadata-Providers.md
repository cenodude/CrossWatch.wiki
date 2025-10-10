## What metadata does
It’s the translator. Different services use different IDs or titles; metadata maps them to canonical identifiers (IMDb/TMDB/TVDB and anime sources) and normalizes titles/years. The Orchestrator relies on this to match items reliably.

## How it works
1. **Input** – Title + year, or an external ID.
2. **Resolve** – Look up canonical IDs in one or more sources.
3. **Normalize** – Unify type (movie/show/anime), title, year/first-aired, and IDs.
4. **Merge** – Combine results with a defined priority (e.g., TMDB for movies, TVDB for shows; anime via AniList/MAL/Kitsu).
5. **Deliver** – Return a clean, canonical object for planning and writing.

**Common sources**
- Movies/TV: TMDB, TVDB, IMDb  
- Anime: AniList, MyAnimeList, Kitsu

**Settings that matter**
- **Language/Locale** – Preferred language for titles/overviews.
- **Priority/Strategy** – Which source “wins” if results disagree.
- **Anime mode** – Use anime-specific sources for better mapping.

**Metadata troubleshooting**
- **Wrong match** → Override with an exact ID or adjust priority.
- **Anime off-by-one** → Switch to an anime source or use anime-friendly mapping.
- **Rate limits** → Slow down heavy backfills or enable caching.