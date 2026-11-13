# Troubleshooting

## `Required Worker name missing` when running `wrangler`
You ran `npx wrangler ...` outside the project folder (for example in `C:\Windows\system32`). Change directory into the repository root where `wrangler.toml` exists, then run the command again.

## Extension shows `Worker: HTTP 401`
The `X-Auth-Token` entered in the extension does not match `AUTH_TOKEN` on your Cloudflare Worker. Run `npx wrangler secret put AUTH_TOKEN` from the project root to set a known value, then paste that exact value into the extension's **Pengaturan / Settings** tab.

## Gemini Web quota stays `—` after clicking Sync
- Make sure you are signed in to `https://gemini.google.com/usage` in the same Chrome profile.
- Check that your Gemini account language is English or Indonesian (the scraper matches `Current usage` / `Penggunaan saat ini` and `Weekly limit` / `Batas mingguan`).

## Antigravity or Copilot cards do not appear in the Extension
Those cards load from `GET /api/quota/latest`. They stay hidden until both **Cloudflare Worker URL** and **X-Auth-Token** are saved and the Worker has at least one synced snapshot in `QUOTA_KV`.
