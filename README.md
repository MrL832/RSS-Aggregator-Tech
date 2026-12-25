# Tech Pulse

A static "Daily Briefing" dashboard for tech news and podcast episodes.

GitHub Actions fetches and parses the RSS/Atom feeds listed in [`config.json`](config.json) on a schedule, writes a `feed.json` snapshot, and publishes the site to GitHub Pages. The page itself is plain HTML/CSS/JS — no server and no browser-side cross-origin (CORS) requests.

**Live:** https://mrl832.github.io/RSS-Aggregator-Tech/

## Features

- Unified, newest-first timeline of tech news and podcast episodes
- Filter toggle: **All** / **News** / **Podcasts**
- **Latest** badge for items published in the last 24 hours
- Podcasts show the publish date and duration; only *published* episodes are included
- Dark, minimalist card grid with stat cards and per-source failure notices
- Sources, refresh cadence, and item limits are all driven by `config.json`

## How it works

1. **Fetch (GitHub Actions).** On a schedule (`*/15 * * * *`) and on every push to `main`, the workflow runs [`scripts/fetch-feeds.cjs`](scripts/fetch-feeds.cjs).
2. **Parse & normalize.** The script fetches each feed in `config.json`, normalizes items into a common shape, filters out unpublished podcast episodes, and writes `feed.json`.
3. **Build & deploy.** The workflow builds the Tailwind stylesheet and publishes the static site to GitHub Pages.
4. **Render (browser).** [`js/app.js`](js/app.js) loads `config.json` and `feed.json` (same-origin) and renders the dashboard with vanilla JS.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Page shell (header, stats, filters, feed, footer) |
| `config.json` | Feed sources and app settings |
| `feed.json` | Generated snapshot served to the browser (gitignored) |
| `js/app.js` | UI controller: loads data, renders cards, filters, refresh |
| `js/rss.js` | Loads the `feed.json` snapshot (with a localStorage cache fallback) |
| `js/icons.js` | Inline Lucide SVG icons |
| `src/input.css` | Tailwind v4 source |
| `styles.css` | Built Tailwind output |
| `scripts/fetch-feeds.cjs` | Fetches and parses feeds, writes `feed.json` |
| `.github/workflows/deploy.yml` | Fetch → build → deploy to GitHub Pages |

## Configuration

Settings live in [`config.json`](config.json):

```json
{
  "title": "Tech Pulse",
  "subtitle": "Your daily briefing on tech news and podcasts",
  "itemLimit": 6,
  "refreshMinutes": 15,
  "sources": [
    { "name": "Ars Technica", "category": "News", "rss_url": "https://feeds.arstechnica.com/arstechnica/index" },
    { "name": "Darknet Diaries", "category": "Podcast", "rss_url": "https://feeds.megaphone.fm/darknetdiaries" }
  ]
}
```

Source fields:

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Display name shown on each card |
| `category` | yes | `"News"` or `"Podcast"` |
| `rss_url` | yes | RSS/Atom feed URL (or a JSON endpoint when `format` is `json`) |
| `format` | no | Set to `"json"` to fetch a JSON feed (rss2json shape) instead of XML |

### Adding a source

Append an entry to the `sources` array and push to `main`. The next Actions run picks it up.

### Cloudflare-protected feeds

Some sites (for example `ispreview.co.uk`) block datacenter IPs with a Cloudflare bot challenge, so a direct server-side fetch returns HTML instead of RSS. Those sources are routed through the [rss2json](https://rss2json.com/) API and marked with `"format": "json"`:

```json
{
  "name": "ISPreview",
  "category": "News",
  "format": "json",
  "rss_url": "https://api.rss2json.com/v1/api.json?rss_url=<url-encoded feed>"
}
```

## Local development

Requires Node 20+.

```bash
npm install
npm run fetch:feeds   # generate feed.json from config.json
npm run build:css     # compile Tailwind into styles.css
npm run dev           # serve at http://localhost:3000
```

Other scripts:

- `npm run watch:css` — rebuild the stylesheet on change

> Open the site via a local server (`npm run dev`), not `file://` — browsers block `fetch()` of `config.json`/`feed.json` from the filesystem.

## Deployment

- **Pages source must be "GitHub Actions"** (Settings → Pages → Build and deployment → Source). Do not use "Deploy from a branch": `feed.json` is generated at build time and is not committed, so branch deployment would return 404 for it.
- The workflow runs on push to `main` and every 15 minutes. Trigger it manually via **Actions → Deploy to GitHub Pages → Run workflow**.
- `feed.json` is generated on each run and listed in `.gitignore`.
