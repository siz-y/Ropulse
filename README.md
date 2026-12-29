# RoPulse

RoPulse is a static Roblox game discovery and public-statistics dashboard designed for GitHub Pages.

## Features
- Search Roblox games by name, URL, place ID or universe ID.
- Public game metadata lookup and discovery feed integration.
- Game cards with current players, visits and favourites.
- Local watchlist and browser-local player-count snapshots.
- Basic growth estimates after multiple snapshots.
- Public-statistics game analyser with cautious heuristic suggestions.
- Responsive desktop and mobile interface.

## Limitations
This is a static front-end. It has no shared database, scheduled collector, authentication, server-side API proxy or central correction inbox. Roblox's Explore API is undocumented and may change; browser requests can be blocked by CORS or rate limits. Historical growth requires multiple snapshots and is stored only in the current browser.

Public data cannot reveal private retention, average session duration, revenue or conversion funnels. The analyser is not a full game-health report.

## GitHub Pages deployment
1. Open **Settings → Pages**.
2. Choose **Deploy from a branch**, select `main` and `/(root)`.
3. Save and wait for deployment.
4. Set the custom domain to `ropulse.natsu.net` if it is not already detected.

The repository root contains a `CNAME` file for the custom domain.

## DNS
For `natsu.net`, create a CNAME record:
- Type: `CNAME`
- Name/Host: `ropulse`
- Target: `siz-y.github.io`

No nameserver change is required for this subdomain record. Enable **Enforce HTTPS** in GitHub Pages once DNS has propagated and GitHub has issued the certificate.

## Recommended next phase
For reliable trend detection, add a backend such as Cloudflare Workers with scheduled Roblox discovery scans and durable storage for universe IDs and time-series snapshots.
