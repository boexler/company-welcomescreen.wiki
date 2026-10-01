# Data and Backup

## Where the data lives

Everything lives in the **data folder** (`data/`; with Docker: `DATA_PATH` or the volume `welcomescreen-data`, see
[[Installation]]):

| Path | Content |
|------|---------|
| `welcomescreen.db` (+ `-wal`, `-shm`) | **SQLite** database with all companies, employees, visits, layouts and settings. Images – logos, photos, background images, pool pictures – are stored in the database as well. |
| `media/` | Background videos of the layouts (they are too large for the database). The folder only exists once a video has been added. |
| `.admin-token` | The admin token, if it was generated on the first start. |

## Backup

Back up the **whole data folder**: the database (`welcomescreen.db` plus `welcomescreen.db-wal` if present) and the
`media` folder. Ideally stop the app for the copy; while it is running, take the database with

```bash
sqlite3 welcomescreen.db ".backup backup.db"
```

and copy `media/` as it is.

To restore, stop the app, put the backup in place (`welcomescreen.db` and `media/`) and start it again. Without the
`media` folder everything works except the background videos – the layouts then show their background image.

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
