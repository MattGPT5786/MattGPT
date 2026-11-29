# MattGPT — Personal Dashboard

A single-file HTML dashboard. No API keys, no backend, no build step — just open `index.html` or host it on GitHub Pages. Sections are switched manually (tabs, arrow keys, swipe); each section's data refreshes on its own timer.

## Sections

- **News — "The Newspaper":** a page-flip newspaper. Page 1 is the Front Page (Semafor Flagship, top 4), page 2 is Local (6abc), then one page per Semafor desk that has stories. Every page shows up to 4 stories in a 2×2 grid — serif headline, timestamp, two-line summary, no photos. Data is live in the browser via rss2json, refreshed every 10 minutes.
- **Sports:** game cards for the New York Giants, Penn State football, New York Knicks, Washington Capitals, New York Yankees, and Saint Joseph's men's basketball, ordered by whichever team plays next. Cards show records, a TV/streaming line, and DraftKings moneylines for upcoming games (all via ESPN's public endpoints). An ESPN score ticker runs along the bottom of every view.
- **Weather:** Cherry Hill, NJ 08003 (Open-Meteo) — current conditions and details, an embedded Windy radar, and a full-width 5-day forecast strip.
- **Air Traffic:** a custom Flightradar24-style map (Leaflet + OpenStreetMap) on the open ADS-B community feed (adsb.lol, read through the Jina Reader transport — the feed sends no CORS headers of its own). Live traffic follows the visible map area worldwide and refreshes every 30 seconds, with positions projected between refreshes. Aircraft icons are sized by type; helicopters get a rotor glyph. Search by flight number, tail number, or hex code. Selecting a plane shows its photo (Planespotters / Airport-Data, exact registration), operator and type (adsbdb / hexdb), and its **current** route: candidates come from the community route database (published as static files), adsbdb, and hexdb, but the plane's own ADS-B track is the arbiter — a candidate is only shown if it departs from the airport this flight actually took off from and fits its live position and heading; on approach, the destination can be derived from the descent itself. If nothing matches the plane with confidence, no route is shown. Departure/arrival times in the popup are estimates computed from live position and ground speed — the open feed carries no schedule data.
- **Fantasy Football:** a baked snapshot of the Dinkers league (Yahoo) — the current ScherThing matchup and the standings as a ranked points-for ladder (min-max scaled bars, PF rank in parentheses). Rendered into this file by `bake-fantasy.mjs` from a `private/fantasy.json` read; see below.
- **Finance:** S&P 500 (.SPX), Dow (.DJI), and Nasdaq (.IXIC) — today and 1-month views from CNBC's feeds.

## Fantasy bake

`bake-fantasy.mjs` reads `private/fantasy.json` (a Yahoo snapshot; the raw export lives only in `private/` and is never pushed) and rewrites the section between the `<!--FF_START-->` / `<!--FF_END-->` markers in `index.html`. A scheduled job re-bakes weekly during the season and pushes only when the snapshot changed.

## Data sources

ESPN public scoreboard endpoints · Open-Meteo · Windy (radar embed) · CNBC quote/chart feeds · Semafor and 6abc RSS via rss2json · adsb.lol open ADS-B feed via the Jina Reader transport · community route data (vrs-standing-data.adsb.lol), adsbdb, hexdb · OpenFlights airport dataset · Planespotters and Airport-Data aircraft photos. All keyless and CORS-open (directly or via the transport), which is what makes a static GitHub Pages site possible.

## Run it on GitHub Pages

1. Push this folder to a GitHub repo.
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root** (this repo also publishes a `gh-pages` branch with the same file).
3. Your site goes live at `https://<username>.github.io/<repo>/`.
