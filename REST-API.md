# REST API

Base URL: `http(s)://<server>/api`. The API uses the same logic as the admin area and the [[MCP Server]].

## Authentication and errors

- **Reading** works without a token – except the settings (they contain the Wi-Fi password).
- **Writing** requires the admin token: `Authorization: Bearer <ADMIN_TOKEN>` (alternatively the header `X-API-Key`).
- **Errors** are returned as `{ "error": "<message in the configured language>", "code": "errors.<key>" }` with a
  matching HTTP status (400, 401, 404, 409, 413 …).

Companies, employees, layouts and pool pictures can be referenced by **ID or exact name** (`:ref`). Dates are accepted
as `YYYY-MM-DD`, `DD.MM.YYYY`, `today` / `tomorrow` or the German `heute` / `morgen` / `übermorgen`.

## Images

Write endpoints with images accept

- **JSON** – the image as an **http(s) URL**, a data URL (`data:image/png;base64,…`), plain Base64 or SVG markup, or
- **`multipart/form-data`** – the image as a file field, or its URL in `<field>_url` (e.g. `logo_url`, `photo_url`).

Images given by URL are downloaded once by the server (timeout 15 s) and stored like an upload. Formats: PNG, JPEG, GIF,
WEBP, SVG; max. 8 MB. The type is detected from the content, not from the file name.

The **background video** of a layout works the same way: `background_video` as an http(s) URL (JSON) or as a file field
/ `background_video_url` (multipart). Formats: MP4 (H.264) and WebM; max. 60 MB; download timeout 2 minutes.

## Endpoints

### Display, weather, Wi-Fi

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/display?date=&layout=` | Everything the screen needs for one day (default: today): layout, texts, weather location, Wi-Fi and the visits with their employees. `layout` (ID or name) previews a layout other than the active one |
| GET | `/api/weather` | Current weather and forecast (cached for 10 minutes) |
| GET | `/api/wifi/qr.svg` | QR code of the guest Wi-Fi |
| GET | `/api/i18n` | Configured language and available languages (texts: `/locales/<code>.json`) |
| GET | `/api/health` | Health check |
| GET | `/api/images/:id` | Stored image |
| GET | `/api/media/:name` | Stored background video (supports range requests) |

### Companies

| Method | Path | Parameters |
|--------|------|------------|
| GET | `/api/companies` | – (incl. employee count and next visit) |
| GET | `/api/companies/:ref` | – (incl. employees and upcoming visits) |
| POST | `/api/companies` | `name`, `logo?`, `note?` |
| PATCH | `/api/companies/:ref` | as above, plus `remove_logo?` |
| DELETE | `/api/companies/:ref` | also deletes the employees and visits of the company |

### Employees

| Method | Path | Parameters |
|--------|------|------------|
| GET | `/api/employees?company=` | – |
| GET | `/api/employees/:ref?company=` | – |
| POST | `/api/employees` | `company`, `name`, `title?`, `photo?`, `avatar_id?` (pool picture, ID or name), `avatar_color?` (`#RRGGBB` for the initials) |
| PATCH | `/api/employees/:ref` | as above, plus `remove_photo?`; an empty `avatar_id` / `avatar_color` removes it; a new `company` moves the employee |
| DELETE | `/api/employees/:ref` | – |

The response contains `photo_url` (own photo) and `image_url` (what the screen shows: own photo, else the pool picture).

### Picture pool

| Method | Path | Parameters |
|--------|------|------------|
| GET | `/api/avatars` | – (incl. number of employees using each picture) |
| POST | `/api/avatars` | `name?`, `image` |
| DELETE | `/api/avatars/:ref` | employees using it show their initials again |

### Visits

| Method | Path | Parameters |
|--------|------|------------|
| GET | `/api/visits?from=&to=&date=&company=` | default: from today; `date` = visits on exactly that day |
| GET | `/api/visits/:id` | – |
| POST | `/api/visits` | see below |
| PATCH | `/api/visits/:id` | same fields, all optional |
| DELETE | `/api/visits/:id` | – |

| Field | Description |
|-------|-------------|
| `company` | ID or name |
| `date` or `start_date`, `end_date?` | Days of the visit; without `end_date` the visit is one day long. Moving the start of an existing visit keeps its length. |
| `employees?` | IDs or names **in screen order** |
| `all_employees?` | `true` = all employees (then `employees` only sets the order); `false` + `employees` = only these; `false` without `employees` = no employees (company only). Default: `true` if `employees` is empty. |
| `show_avatars?` | Show the pictures of the employees (default `false`) |
| `headline?`, `message?` | Headline and additional text; parts can be emphasized with `*highlight*`, `**bold**`, `***both***`, `~italic~` |
| `hosts?` | In-house contacts, list of up to 10 names; `[]` removes them |

### Layouts

| Method | Path | Parameters |
|--------|------|------------|
| GET | `/api/layouts` | – (incl. `active`) |
| GET | `/api/layouts/templates` | available templates |
| GET | `/api/layouts/typography` | text elements and shipped fonts |
| GET | `/api/layouts/:ref` | – |
| POST | `/api/layouts` | `name`, `template?`, `background?`, `background_video?`, `logo?`, `accent_color?`, `text_color?`, `blur?` (0–60), `dim?` (0–90),  `logo_size?` (own logo, 20–400 %), `company_logo_size?` (visitors' logos, 30–300 %), `tile_gap?`, `footer_gap?` (0–300 px at Full HD), `typography?`, `activate?` |
| PATCH | `/api/layouts/:ref` | as above, plus `remove_background?`, `remove_background_video?`, `remove_logo?`; a new `name` renames the layout (also the active one) |
| POST | `/api/layouts/:ref/activate` | activates the layout |
| POST | `/api/layouts/:ref/copy` | duplicates the layout incl. its images and video; `name?` (default: "<name> (copy)"), `activate?` |
| DELETE | `/api/layouts/:ref` | not possible for the active layout |

`typography` replaces all text settings of the layout. Keys are the text elements from `/api/layouts/typography`
(incl. `highlight` for text marked with `*…*`), each with optional `font`, `size` (25–400 %) and `color` (`#RRGGBB`):

```json
{
  "base": { "font": "Inter" },
  "company_name": { "font": "Playfair Display", "size": 120 },
  "clock_time": { "color": "#ffcc00" }
}
```

### Settings

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/settings` | all settings (token required) |
| GET | `/api/settings/schema` | description, type and limits of every setting |
| PATCH | `/api/settings` | change individual settings, e.g. `{"language": "de", "wifi_ssid": "Guest"}` |
| GET | `/api/geocode?q=` | place search for the weather location (token required) |

## Examples

```bash
TOKEN=...

# Company with a logo from a website
curl -X POST http://localhost:3000/api/companies -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"name":"Acme Inc.","logo":"https://example.com/acme-logo.png"}'

# Employee with an uploaded photo
curl -X POST http://localhost:3000/api/employees -H "Authorization: Bearer $TOKEN" \
  -F company="Acme Inc." -F name="Jane Doe" -F title="CEO" -F photo=@jane.jpg

# Visit tomorrow with two employees in this order, with pictures and two contacts
curl -X POST http://localhost:3000/api/visits -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"company":"Acme Inc.","date":"tomorrow","employees":["Jane Doe","John Roe"],"all_employees":false,
       "show_avatars":true,"message":"Project no. 4711","hosts":["John Smith","Erika Mustermann"]}'

# What does the screen show tomorrow?
curl http://localhost:3000/api/display?date=tomorrow
```
