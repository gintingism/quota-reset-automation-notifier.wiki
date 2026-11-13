# Architecture

## Overview

```
Cloudflare Cron (*/5 * * * *)
   ├── src/oauth.js       -> Refresh Google OAuth access token (cached in QUOTA_KV)
   ├── src/cloudcode.js   -> Fetch Antigravity pools & models from daily-cloudcode-pa.googleapis.com
   ├── src/copilot.js     -> Fetch GitHub Copilot AI credits (optional, if GITHUB_TOKEN is set)
   ├── src/wake_engine.js -> Check 4 guards per 5h pool; send "1+1" SSE ping if ready
   └── src/notifier.js    -> Send deduplicated Telegram / Discord alerts

Chrome Extension (every 15m via chrome.alarms)
   ├── extension/offscreen.js + content.js -> Scrape gemini.google.com/usage (EN & ID)
   └── POST /api/quota/sync (X-Auth-Token)  -> Merge gemini_web into QUOTA_KV
```

## Auto-Wake 4-Guard Logic (`src/wake_engine.js`)

For each Antigravity pool that has a 5h window (`Gemini Models` -> `WAKE_GEMINI_MODEL`, `Claude and GPT` -> `WAKE_CLAUDE_MODEL`), Auto-Wake only fires when all conditions pass:

1. **Pool is at 100%** (`remaining_percent === 100`).
2. **Weekly limit is not exhausted** (if the pool has a weekly window at `0%`, wake is skipped).
3. **Outside safety margin & cooldown**: waits past the 2-minute reset boundary margin and enforces a 10-minute cooldown between wake pings.
4. **Deduplicated per cycle & within time window**: skips if `reset_time_iso` was already triggered or if current local time (`TIMEZONE_OFFSET_HOURS`) is outside `WAKE_TIME_WINDOW`.

## KV Keys (`QUOTA_KV`)

- `oauth:access_token` — Cached Google OAuth2 access token.
- `quota:latest` — Normalized JSON snapshot across `antigravity`, `github_copilot`, and `gemini_web`.
- `wake:state` — Last triggered `reset_time_iso`, cooldown timestamps, and `lastWakeResult`.
- `alert:dedup:*` — Deduplication tokens so reset and low-quota alerts are sent once per cycle.
