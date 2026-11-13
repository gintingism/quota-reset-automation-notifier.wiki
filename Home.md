# Quota Reset Automation Notifier

A Cloudflare Worker and Chrome Extension for tracking Antigravity, GitHub Copilot, and Gemini Web quotas, receiving Telegram or Discord alerts, and triggering a minimal `1+1` Auto-Wake ping when a 5-hour Antigravity pool resets to 100%.

## Components

| Component | Runs on | What it does |
| :--- | :--- | :--- |
| **Cloudflare Worker** (`src/`) | Cloudflare edge (`*/5 * * * *`) | Polls Antigravity & GitHub Copilot quotas, runs Auto-Wake on 5h pool resets, sends alerts, serves the status dashboard (`GET /`). |
| **Chrome Extension** (`extension/`) | Chrome (Manifest V3) | Reads `gemini.google.com/usage` (EN & ID) every 15 minutes, syncs data to `POST /api/quota/sync`, and shows live reset countdowns in the popup. |

## Quick Links

- [Architecture](Architecture) — How cron polling, Auto-Wake guards, KV storage, and extension sync fit together.
- [Setup & Secrets](Setup-and-Secrets) — Step-by-step Worker deployment, OAuth token helper, and Wrangler secrets.
- [Chrome Extension](Chrome-Extension) — Installing from Releases or `extension/`, configuring `Worker URL` and `X-Auth-Token`.
- [Troubleshooting](Troubleshooting) — Common Wrangler, OAuth, and Extension sync errors.
