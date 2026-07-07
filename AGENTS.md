# AGENTS.md

Overview of the project structure for developers and AI agents working on this codebase.

## Project overview

The website and dashboard for **Nexus AI**, a Discord AI companion bot. Visitors invite the bot and log in with Discord; server administrators manage per-server bot settings (language, AI channel, personality, auto-reply, Groq API keys) from a live-synced dashboard backed by Netlify Database.

### Tech stack

| Layer | Technology |
|-------|------------|
| Framework | TanStack Start |
| Frontend | React 19, TanStack Router v1 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Database | Netlify Database (Postgres) via Drizzle ORM |
| Auth | Discord OAuth2 (custom, cookie-based sessions) |
| i18n | Custom dictionary-based system, 9 languages |
| Language | TypeScript (strict mode) |
| Deployment | Netlify |

## Directory structure

```
├── db
│   ├── schema.ts        # Drizzle schema: sessions, guild_settings, groq_keys
│   └── index.ts         # Drizzle client (Netlify Database adapter)
├── drizzle.config.ts    # Drizzle Kit config, migrations output to netlify/database/migrations
├── netlify/database/migrations  # Auto-generated SQL migrations, applied by Netlify on deploy
├── src
│   ├── components
│   │   └── Nav.tsx      # Shared header/nav: invite bar, language selector, login link
│   ├── lib
│   │   ├── i18n.ts             # Translation dictionaries for all 9 locales + t() helper
│   │   ├── locale-context.tsx  # React context/provider for the active locale
│   │   ├── discord.ts          # Discord OAuth + REST API helpers (server-side only)
│   │   └── session.ts          # Cookie-based session helpers backed by the sessions table
│   ├── routes
│   │   ├── __root.tsx           # Root layout: LocaleProvider, global styles, SEO meta
│   │   ├── index.tsx            # Landing page
│   │   ├── servers.tsx          # Lists servers the user administers where the bot is installed
│   │   ├── dashboard/$guildId.tsx  # Per-server settings dashboard
│   │   └── api/                 # Server routes (OAuth login/callback/logout, /api/me, guild settings, groq keys, invite redirect)
│   └── styles.css
├── AGENTS.md
├── README.md
├── netlify.toml
└── vite.config.ts
```

## Key concepts

### Authentication

Login is a standard Discord OAuth2 authorization-code flow, implemented as TanStack Start server routes (not a third-party auth provider):

- `GET /api/auth/discord/login` — redirects to Discord's authorize URL, sets a short-lived `state` cookie for CSRF protection
- `GET /api/auth/discord/callback` — exchanges the code for tokens, fetches the Discord user, stores a row in `sessions`, sets an httpOnly session cookie
- `GET /api/auth/logout` — deletes the session row and clears the cookie
- `GET /api/me` — returns the current user plus the guilds they administer where the bot (checked via `DISCORD_BOT_TOKEN`) is installed

### Per-server settings

`guild_settings` holds one row per Discord server (language, AI channel, personality, auto-reply). `groq_keys` holds one row per API key, scoped by `guildId`. The dashboard reads/writes these via the `/api/guilds/$guildId/settings` and `/api/guilds/$guildId/groq-keys` server routes. The dashboard UI debounces edits and auto-saves — there is no explicit "Save" button.

### i18n

`src/lib/i18n.ts` exports a `translations` record keyed by locale code and a `t(locale, key)` lookup. `LocaleProvider` (in `locale-context.tsx`) stores the active locale in React state + `localStorage` and exposes it via `useLocale()`. Add new UI strings by adding the key to every locale's dictionary — there is no fallback UI for missing translations beyond falling back to English.

### File-based routing (TanStack Router)

Routes are defined by files in `src/routes/`. Files under `src/routes/api/` are server routes (return `Response`, no JSX) using the `server.handlers` API; everything else is a page route.

## Configuration files

| File | Purpose |
|------|---------|
| `vite.config.ts` | Vite plugins: TanStack Start, Netlify, Tailwind |
| `drizzle.config.ts` | Drizzle Kit config — schema path and migrations output directory |
| `netlify.toml` | Build command, output directory, dev server settings |

## Development commands

```bash
npm run dev      # Start dev server
npm run build    # Production build
```

Use `netlify dev --port 8889` instead of `npm run dev` to get full Netlify feature emulation (functions, database).

## Conventions

- Components: PascalCase. Utilities/hooks: camelCase. Routes: kebab-case / TanStack file conventions (`$param`, `api/...`).
- Tailwind utility classes for styling; dark theme by default (`bg-[#0b0b14]`, violet/fuchsia accents).
- Server-only code (Discord API calls, DB access, secrets) lives in `src/lib/discord.ts`, `src/lib/session.ts`, and `db/`, and is only imported from `api/` server routes — never from client components.
- Never log or return raw Groq API keys from a server route; only masked previews (`maskKey()` in the settings/groq-keys routes) leave the server.

## Non-obvious decisions

- Nexus AI's actual message-handling bot process is external to this repository — this project is the web dashboard and settings store only. `DISCORD_BOT_TOKEN` here is used solely for read-only lookups (guild membership, channel listing).
- Sessions are stored in Postgres (not signed JWT cookies) so they can be revoked server-side on logout and so access/refresh tokens never leave the server.
