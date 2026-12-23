# Sports Data Extractor

A React dashboard that pulls NFL and NCAAF data from the [BallDontLie](https://www.balldontlie.io) API and exports it as JSON or CSV. No backend: everything runs in the browser.

## Features

- **Two leagues:** NFL and NCAAF. Endpoints: teams, players, games, stats, season stats, team stats, player stats, standings, rankings, conferences and player injuries.
- **Quick Query:** one request, with optional date filters.
- **Historical Bulk:** pulls several seasons in one run. It waits 12 seconds between uncached requests to stay inside the API rate limit, and skips seasons that are already cached.
- **Local cache:** responses are stored in the browser (`localStorage`), so a repeat query costs no API call. The dashboard shows the cache size and can clear it.
- **Export:** download the result as JSON or CSV.
- **API key memory:** your key is saved in the browser, never sent anywhere except the API.

## Run

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # production build in dist/
```

Paste your BallDontLie API key into the **API Key** field, choose a league and an endpoint, then run a query.

## Docs

- [`usage.md`](usage.md): full user guide, step by step
- [`dashboard.md`](dashboard.md): what each part of the dashboard does

## Stack

React, Vite, Tailwind CSS.

---

Built by [viabolat](https://www.viabolat.com): automation repair and reliability.
