# Installation

## Quick start (Node.js)

Requires Node.js 20 or newer.

```bash
git clone https://github.com/boexler/company-welcomescreen.git
cd company-welcomescreen
npm install
npm run seed      # optional: two demo companies with visits today/tomorrow
npm start
```

- Welcome screen: `http://localhost:3000`
- Admin area: `http://localhost:3000/admin`

On the first start – unless `ADMIN_TOKEN` is set – an admin token is generated, saved to `data/.admin-token` and printed
to the console. Use it to sign in to the admin area (see [[Settings]]).

For development, `npm run dev` restarts the server on every change.

## Docker

```bash
ADMIN_TOKEN=my-secret-token docker compose up -d --build
docker compose exec welcomescreen node scripts/seed.js   # optional demo data
```

- `HOST_PORT` sets the port on the host (default `3000`).
- For local values, copy `.env.example` to `.env` – `docker compose` reads it automatically.

**Data storage:** with `DATA_PATH` (absolute path on the host, e.g. `/opt/company-welcomescreen/data`) the database and
the token are stored directly on the host and survive every redeploy or removal of the stack. Without `DATA_PATH` they
are kept in the Docker volume `welcomescreen-data`. The container starts as root, hands the folder over to
`PUID`/`PGID` (default `1000`) and then continues without root privileges.

## Portainer

1. *Stacks → Add stack → Repository*: enter the repository URL and `docker-compose.yml` as the compose path.
2. Under *Environment variables* set `HOST_PORT` (e.g. `8080`), `DATA_PATH` (e.g. `/opt/company-welcomescreen/data`),
   `ADMIN_TOKEN` (a long random token) and optionally `PUBLIC_URL`, `SITE_NAME`, `WEATHER_*`.
   Alternatively use *Load variables from .env file* with a local copy of `.env.example`.
3. *Deploy the stack*. If `ADMIN_TOKEN` is empty, the generated token is printed in the container log.

## Configuration

Environment variables (or a `.env` file in the project folder):

| Variable | Default | Description |
|----------|---------|-------------|
| `HOST_PORT` | `3000` | Docker only: published port on the host |
| `DATA_PATH` | volume `welcomescreen-data` | Docker only: host folder for the data (absolute path) |
| `PUID` / `PGID` | `1000` | Docker only: owner of the files in the data folder |
| `PORT` | `3000` | HTTP port of the app (do not change inside the container) |
| `HOST` | `0.0.0.0` | Bind address |
| `DATA_DIR` | `./data` | Location of `welcomescreen.db` and `.admin-token` |
| `ADMIN_TOKEN` | generated | Token for all write access (admin area, REST API, MCP) |
| `PUBLIC_URL` | from the request | Base URL passed to MCP clients for relative links |
| `APP_TIMEZONE` | `Europe/Berlin` | Time zone for the clock, "today"/"tomorrow" and the day change |
| `APP_LANGUAGE` | `en` | Initial value: language of the display and the admin area (`en`, `de`) |
| `SITE_NAME` | – | Initial value: your own company name for the greeting when no visit is scheduled |
| `WEATHER_LOCATION`, `WEATHER_LATITUDE`, `WEATHER_LONGITUDE` | – | Initial values for the weather location |

`APP_LANGUAGE`, `SITE_NAME` and `WEATHER_*` only apply until the setting has been saved in the admin area – after that
the value from [[Settings]] counts.

## Updates

Pull the new version (or redeploy the stack) and restart. Database changes are applied automatically on startup
(see [[Data and Backup]]). Open displays notice the restart and reload themselves – nobody has to touch the
screen.

## Reverse proxy

The app speaks plain HTTP. Put it behind your usual reverse proxy (nginx, Traefik, Caddy …) for HTTPS. Set `PUBLIC_URL`
to the external address if MCP clients should receive absolute links.
