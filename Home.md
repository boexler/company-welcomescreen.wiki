# Company Welcome Screen

A welcome screen for your reception area. When a company visits, the screen automatically shows its logo, its name and
the employees who are coming – on exactly the days of the visit. If several companies visit on the same day, they are
shown side by side. Around it the screen shows your own logo, the time, the weather and your guest Wi-Fi.

![Welcome screen with three visits](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-home.webp)

Everything is maintained in a web-based **admin area**, via a **REST API** or – in plain language – via the
**MCP server** from Claude and other AI assistants (*"Northwind is visiting tomorrow with Anna and Jonas"*).

## Contents

| Page | What you find there |
|------|---------------------|
| [[Installation]] | Quick start, Docker, Portainer, environment variables, updates |
| [[Welcome Screen]] | What the display shows (visits, weather, Wi-Fi), kiosk setup, portrait screens |
| [[Visits]] | Scheduling visits: days, employees and their order, pictures, texts, contacts |
| [[Companies and Employees]] | Companies with logo, employees, employee pictures and the picture pool |
| [[Layouts]] | Background, logo, colors, spacing, fonts/sizes/colors of all texts, seasonal layouts |
| [[Settings]] | Language, greeting texts, weather location, guest Wi-Fi, sign-in |
| [[REST API]] | All endpoints with parameters and examples |
| [[MCP Server]] | Connecting Claude & co., available tools, example prompts |
| [[Languages]] | Included languages and how to add one |
| [[Data and Backup]] | Where data lives, backups, database migrations, project structure |

## Features at a glance

- **Automatic greeting** on the days of a visit – also multi-day visits, with all, selected or no employees.
- **Several visits side by side** as tiles of equal height; headline, logo, name, text and employees line up across
  the tiles. The content never slides under the navigation – it is zoomed out if necessary.
- **Employee pictures**: own photo, a picture from the picture pool or initials with a color of your choice –
  switched on per visit (default: names only).
- **Weather** (Open-Meteo, no API key) and **guest Wi-Fi** with QR code.
- **Layouts**: background image, own logo and its size, accent and text color, glass effect, spacing, and font, size
  and color of every text element. Twelve open-source fonts are shipped – no requests to external font services.
- **Emphasized text**: parts of the free texts can be highlighted in the accent color, bold and/or italic –
  e.g. `Bright***line*** ~Systems~`.
- **Background video**: a layout can play a video behind everything – muted, in a loop with a soft cross-fade;
  uploaded or imported from a URL.
- **Images by upload or URL** – everywhere an image can be uploaded, an image URL can be used instead.
- **Multilingual** (English, German; more can be added), **SQLite** storage in a single file.
