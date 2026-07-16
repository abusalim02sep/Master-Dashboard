# Solarsquare CHS Installation Dashboard

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-proprietary-lightgrey)
![Made with](https://img.shields.io/badge/built%20with-HTML%20%2B%20Chart.js-2bb6e8)

A single-file, no-build-step dashboard with two sections, switchable from the bar at the top:

- **🏗️ CHS Installation** — Mumbai cluster bifurcation (Central / Western / Harbour line / SOBO), BDM and pincode leaderboards, technical breakdowns, a presence map, and a full project explorer, from Solarsquare's "OPS Master" sheet.
- **🗓️ Meeting Tracker** — day/week/month/quarter/year meeting views, BDM overview (fresh/followup/rescheduled), max-met-society, area-wise breakdown, and month-vs-month / quarter-vs-quarter / year-vs-year comparisons, from the BD meeting log sheet.

## Contents

- [Features](#features)
- [Project structure](#project-structure)
- [Running it locally](#running-it-locally)
- [Publishing to GitHub Pages](#publishing-to-github-pages)
- [⚠️ Live-sync limitation](#️-live-sync-limitation)
- [Reference data baked into the file](#reference-data-baked-into-the-file)

## Features

- Central Cluster spotlight tab (primary view), Mumbai overview, and per-cluster explorer
- Onboarding month, BDM leaderboard (capacity + case count), pincode leaderboard
- Highest-floor and highest-capacity society views with cluster/BDM filters
- Technical breakdown tabs: Penetrative/Non-Penetrative/Shed, Discom, TopCon vs Mono PERC, DCR vs Non-DCR, meter merging, Opex/Capex/EMI, String vs SolarEdge, Good Zero
- Presence map with click-to-detail popups
- Full project explorer (searchable, filterable, opens the raw HOTO record)
- Blinking leader/laggard indicators at cluster, BDM, and pincode level

## Project structure

```
.
├── index.html                       # the entire dashboard — all CSS/JS inlined, no build step
├── README.md
├── LICENSE.md                       # internal-use notice (see below — not open-source)
├── .gitignore
└── .github/workflows/deploy-pages.yml  # auto-deploys to GitHub Pages on every push to main
```

> Note: this repo's export used the filename `dashboard.html`. Rename it to `index.html` before committing so GitHub Pages serves it at the site root automatically.

## Running it locally

No install, no build step — it's a single HTML file:

```bash
git clone <your-repo-url>
cd <your-repo>
open index.html   # macOS
# or just double-click it in File Explorer / Finder
```

## Publishing to GitHub Pages

1. Create a **private** repository (see the license note below on why).
2. Add `index.html`, `README.md`, `LICENSE.md`, `.gitignore`, and the `.github/workflows/` folder from this export.
3. Commit and push to `main`.
4. Go to repo **Settings → Pages → Build and deployment → Source: GitHub Actions**. The included workflow (`.github/workflows/deploy-pages.yml`) will pick it up automatically.
5. From then on, every push to `main` redeploys the live site within about a minute — no manual steps. You can also trigger a redeploy manually from the **Actions** tab if needed.

Your dashboard will be reachable at `https://<username>.github.io/<repo>/`.

## ⚠️ Live-sync limitation — 2 links needed

This file runs as a **Cowork artifact** today. Its data-fetch functions (`fetchRows()` and `fetchMeetingRows()`, near the top of the `<script>` block) call `window.cowork.callMcpTool(...)`, which only exists inside the Cowork runtime.

The code already detects that and falls back to plain `fetch()` of a **Publish-to-web CSV** link when `window.cowork` is missing (i.e. on GitHub Pages) — fully live, no backend, no rebuild needed when the sheet changes. It just needs the two links:

1. Open each sheet → **File → Share → Publish to web** → pick the right tab → format **CSV** → Publish → copy the link.
2. Paste them into the two constants near the top of the `<script>` block:
   ```js
   const PUBLISHED_CSV_URL = "";           // ← Installation (OPS Master) sheet's published CSV link
   const MEETING_PUBLISHED_CSV_URL = "";   // ← Meeting Tracker sheet's published CSV link
   ```
3. Commit and push — the live site picks it up on the next deploy.

Note: a "published to web" CSV link is viewable by anyone who has it (they still can't edit the sheet) — that's why the repo should stay **private** (see the license note below). Until both links are filled in, the standalone build shows a clear "not configured" banner instead of hanging on a loading screen.

## Reference data baked into the file

- `CLUSTER_MAP` — pincode → cluster/manager mapping (Mumbai Central/Western/Harbour line + four Pune clusters).
- `PROJECT_LOCALITY_OVERRIDE` — a one-time manual backfill resolving 13 specific CHS societies (whose raw lat/long reverse-geocoded to a named town) to a cluster. Does **not** cover new rows added later — see the in-app banner on Mumbai-scoped tabs.
- `GMAP_PINCODE_RE` — pulls a pincode for free out of any "Google Map Location" cell that happens to contain a full (non-shortened) Maps directions URL with the address spelled out.

The long-term fix for cluster tagging — for the ~201 still-unmapped existing rows, and every new HOTO submitted going forward — is adding a **Pincode** column to the sheet itself. The dashboard already picks that up automatically the moment it's present.# Master-Dashboard
