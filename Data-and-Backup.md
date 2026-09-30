# Data and Backup

## Where the data lives

Everything is stored in a single **SQLite** database: `data/welcomescreen.db` (with Docker: in `DATA_PATH` or the volume
`welcomescreen-data`, see [[Installation]]). Images – logos, photos, background images, pool pictures – are stored in
the same file. Next to it lies `.admin-token` if the token was generated.

## Backup

Back up the data folder: `welcomescreen.db` plus `welcomescreen.db-wal` if present – ideally with the app stopped, or
while it is running with

```bash
sqlite3 welcomescreen.db ".backup backup.db"
```

To restore, stop the app, put the backup in place as `welcomescreen.db` and start it again.

## Migrations

The database schema is managed exclusively through migrations in
[`migrations/`](https://github.com/boexler/company-welcomescreen/tree/main/migrations). On startup all pending
migrations are applied automatically in order – each in its own transaction – so updating the app is enough.

```bash
npm run migrate -- status                    # applied / pending migrations
npm run migrate                              # apply pending migrations (also happens on startup)
npm run migrate -- new add_company_website   # create migrations/<next>_add_company_website.sql
```

Migrations are SQL files or JS files (with a synchronous `up(db)` function for data migrations). Never change a
migration that has already been applied – add a new file for every change; the app warns if an applied migration was
changed.

## Project structure

```
src/
  server.js        Express setup, static files, error handling
  config.js        Environment variables, admin token
  db.js            SQLite connection
  migrate.js       Migration runner
  i18n.js          Translations (language files, error messages)
  service.js       Domain logic (shared by REST & MCP)
  api.js           REST router
  mcp.js           MCP server (Streamable HTTP, stateless)
  weather.js       Weather via Open-Meteo (cached server-side)
  wifi.js          QR code for the guest Wi-Fi
  images.js        Image upload, download from URLs & format detection
public/
  index.html, display.*   Welcome screen (vanilla JS, no build step)
  admin.html, admin.*     Admin area
  shared.js               Shared helpers
  i18n.js                 Translations in the browser
  fonts/                  Shipped fonts (SIL Open Font License / Apache 2.0)
assets/avatars/    Default pictures of the picture pool
locales/           Language files (en.json, de.json)
migrations/        Schema migrations
scripts/seed.js    Demo data
scripts/migrate.js Migration CLI (status, up, new)
```
