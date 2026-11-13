# Chrome Extension (`extension/`)

The Chrome Extension reads `gemini.google.com/usage` in the background using an MV3 `offscreen` document and syncs the data to your Cloudflare Worker.

## Installation

### Option A: From GitHub Releases (no git clone needed)
1. Download `gemini-quota-sync-extension-v*.zip` from the [Releases](../../releases) page and extract it.
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and select the extracted folder.

### Option B: From Source
1. Clone the repository.
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and select the `extension/` folder.

> `extension/vendor/lucide.min.js` is bundled locally because Manifest V3 blocks remote CDN scripts.

## Configuration

1. Click the extension icon and open the **Pengaturan / Settings** tab.
2. Fill in:
   - **Cloudflare Worker URL**: e.g. `https://quota-reset-automation.your-subdomain.workers.dev`
   - **X-Auth-Token**: the same `AUTH_TOKEN` value you set with `npx wrangler secret put AUTH_TOKEN`
3. Click **Simpan pengaturan / Save settings**.
4. On the **Status** tab, click **Sinkronkan sekarang / Sync now**.

## What the Popup Shows

- **Gemini Web**: 5h session ring (remaining % + live reset countdown) and weekly limit bar with countdown.
- **Antigravity**: Dedicated card with the Antigravity logo, plan tier badge, pool rows (`Gemini Models`, `Claude and GPT`, `Gemini 4 Argon`), remaining %, mini bar, and live 5h reset countdown (fetched from `GET /api/quota/latest`).
- **GitHub Copilot**: Dedicated card with the GitHub logo, plan badge, remaining AI credits, % bar, and monthly reset countdown.
- **ID | EN Toggle**: Switches UI language between Indonesian and English (`chrome.storage.local` key `uiLang`).
