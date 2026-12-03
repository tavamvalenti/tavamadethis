# tavamadethis.com

GitHub repo: `tavamvalenti/tavamadethis` (it was called `tiny-world` until 2026-11-11; GitHub forwards the old address).

Tava Valenti's portfolio. This repository **is** the website: the live site at https://tavamadethis.com serves the repository root as-is (static HTML, no build step).

## Layout

| Path | What it is | Live URL |
| --- | --- | --- |
| `index.html`, `img/`, `fonts/`, `vid/` | The portfolio home page and its shared assets | `/` |
| `tiny-world/` | Tiny World, the browser game (its own `index.html`, `game.html`, `js/`, `assets/`) | `/tiny-world/` |
| `daily-indy/` | Daily Indy, the iPhone app: landing page, `privacy/` and `support/` (the App Store privacy-policy and support URLs) | `/daily-indy/` |
| `onewheel/` | Temporary client demo for SD Onewheel Rentals (removed once the client's own domain is live) | `/onewheel/` |
| `cornerstore/` | Corner Store, a first-person 3D corner-store heist game (three.js vendored in `vendor/`, game code in `js/` and `data/`, sound files in `assets/audio/`). Unlinked and noindex for now | `/cornerstore/` |
| `game.html` | Old Tiny World address; forwards to `/tiny-world/game.html` | `/game.html` |
| `CNAME` | Custom domain for GitHub Pages | |
| `wrangler.jsonc`, `_headers`, `.assetsignore` | Cloudflare Workers Builds config, cache rules, files left out of the deploy | |
| `_dev/` | Not part of the site. Project notes, database scripts and dev tools, grouped by project (`_dev/tiny-world/...`). Folders starting with `_` are not published by GitHub Pages and are ignored by the Cloudflare deploy. | not served |

## Old links that must keep working

- `tavamadethis.com/?ref=CODE` and installed home-screen copies of Tiny World are forwarded to `/tiny-world/` by the script at the top of `index.html`.
- `/tiny-world/` and `/onewheel/` keep their paths. `/daily-indy/privacy/` and `/daily-indy/support/` are given to Apple as the app's privacy and support URLs, so they must keep working too. Do not rename those folders without adding forwards.

## Working on it

Serve the repo root with any static server (`python3 -m http.server`) and open `/`. Merging to `main` deploys.
