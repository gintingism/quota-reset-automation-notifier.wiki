# Setup & Secrets

## 1. Install Dependencies & Log In

Run commands from the repository root (`wrangler.toml` must be in the current directory):

```powershell
npm install
npx wrangler login
```

## 2. Create KV Namespace

```powershell
npx wrangler kv namespace create QUOTA_KV
```

Copy the generated `id` into `wrangler.toml` under `[[kv_namespaces]]`.

## 3. Get `ANTIGRAVITY_REFRESH_TOKEN`

```powershell
npm run auth
```

Open the printed Google OAuth URL, sign in, and copy `ANTIGRAVITY_REFRESH_TOKEN`.

## 4. Set Secrets

Required secrets:

```powershell
npx wrangler secret put AUTH_TOKEN
npx wrangler secret put ANTIGRAVITY_CLIENT_ID
npx wrangler secret put ANTIGRAVITY_CLIENT_SECRET
npx wrangler secret put ANTIGRAVITY_REFRESH_TOKEN
npx wrangler secret put TELEGRAM_BOT_TOKEN
npx wrangler secret put TELEGRAM_CHAT_ID
```

Optional secrets:

```powershell
npx wrangler secret put DISCORD_WEBHOOK_URL
npx wrangler secret put GITHUB_TOKEN
```

> `AUTH_TOKEN` is a secret value you choose yourself (treat it like an API password). Use the exact same value in the Chrome Extension and on the Worker dashboard.

## 5. Deploy

```powershell
npm run deploy
```
