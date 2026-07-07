# Nexus AI Dashboard

The website and web dashboard for **Nexus AI**, a Discord AI companion bot. It gives server admins a place to invite the bot, log in with Discord, and manage per-server settings (language, AI reply channel, personality, auto-reply, and Groq API keys) with changes saved live to a database.

## Tech stack

- **TanStack Start** (React 19, TanStack Router) for the app and file-based routing
- **Tailwind CSS 4** for styling
- **Netlify Database** (managed Postgres) via **Drizzle ORM** for persisting sessions and per-server settings
- **Discord OAuth2** for login, and the Discord Bot API for guild/channel lookups
- Custom i18n system with 9 languages (English, German, Spanish, French, Italian, Portuguese, Dutch, Polish, Turkish)

## How it works

- The landing page (`/`) lets visitors invite the bot, switch language, or log in with Discord.
- `/servers` lists only the Discord servers the logged-in user administers **and** where Nexus AI is already installed.
- `/dashboard/$guildId` is the per-server control panel: language, AI reply channel, personality prompt, auto-reply triggers, and Groq API key management. Every change is auto-saved to the database.

## Required environment variables

Set these in the Netlify site's environment variables (or a local `.env` for `netlify dev`):

| Variable | Purpose |
|---|---|
| `DISCORD_CLIENT_ID` | Discord application client ID (also used for the bot invite link) |
| `DISCORD_CLIENT_SECRET` | Discord application client secret, used for the OAuth token exchange |
| `DISCORD_BOT_TOKEN` | Bot token, used to check which guilds the bot is in and to list text channels |
| `DISCORD_REDIRECT_URI` | Optional. OAuth callback URL, e.g. `https://your-site.netlify.app/api/auth/discord/callback`. If unset, it's derived from the incoming request. |

Nexus AI itself (the process that actually listens on Discord and replies to messages) runs separately from this dashboard; this project only manages the settings it reads.

## Local development

```bash
npm install
npm run dev
```

Or, for full Netlify feature emulation (functions, database):

```bash
netlify dev
```

## Database

Schema lives in `db/schema.ts`:

- `sessions` — Discord OAuth sessions (cookie-based)
- `guild_settings` — per-server language, AI channel, personality, auto-reply config
- `groq_keys` — per-server Groq API keys

Migrations are generated with `npx drizzle-kit generate` and applied automatically by Netlify on deploy.
