# Settings

General settings are made in the admin area under **Settings**.

![Settings](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-settings.webp)

## Signing in

The admin area is protected by the **admin token** – the same token is used for the [[REST API]] and the
[[MCP Server]]. It comes from the environment variable `ADMIN_TOKEN` or – if that is not set – is generated on the first
start, saved to `data/.admin-token` and printed to the console / container log (see [[Installation]]).

![Sign-in](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-login.webp)

The browser remembers the token; *Sign out* at the bottom of the settings page removes it. Reading the display data
does not need a token – the welcome screen itself works without signing in.

## General

**Language** of the welcome screen, the admin area and the error messages of the API. Included: English and German
(see [[Languages]]). Open screens switch within 30 seconds.

## Display

| Setting | Description |
|---------|-------------|
| Your company name | Shown in the greeting when no visit is scheduled. Parts can be emphasized, e.g. `Bright***line*** Systems` (see below). |
| Greeting above the company name | Default headline of all visits (a visit can override it). Empty = "Welcome" in the selected language. |
| Headline when no visit is scheduled | Empty = "Welcome" in the selected language. |
| Text when no visit is scheduled | Optional text below it, e.g. *"Please take a seat – we will be right with you."* |
| Return to "Home" after (seconds) | After this time without interaction the screen returns from *Weather* or *Wi-Fi* to *Home* (5–600 s, default 20). |
| Show employee positions | Shows the positions below the names of the employees. |

### Emphasizing text

The free texts of the welcome screen can emphasize individual words or letters – for example to write a part of your
company name in your brand color. Mark the part directly in the text field:

| You type | The screen shows |
|----------|------------------|
| `*text*` | the text **highlighted** – by default in the accent color of the layout |
| `**text**` | the text in **bold** |
| `***text***` | the text **bold and highlighted** |
| `~text~` | the text in *italic* |

The marks can be combined in any order: `~***text***~` is bold, highlighted and italic.

Example: `Bright***line*** ~Systems~` shows "line" in bold and in the accent color and "Systems" in italic.

![Emphasizing text with rendered examples and live preview](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-markup.webp)

- The box at the top of the *Display* section shows the notation with rendered examples – in the highlight color of your
  active layout.
- As soon as a field contains an asterisk, a **live preview** appears below it and updates while you type.
- **Where it works:** your company name, the greeting above the company name, headline and text when no visit is
  scheduled, and the headline and additional text of a visit (see [[Visits]]). Company and employee names are always
  shown as entered.
- **How the highlight looks** is part of the layout: the row *Highlighted text* under [[Layouts]] sets its font, size
  and color. Without a setting it uses the accent color, so it follows every layout change.
- A literal asterisk or tilde is written as `\*` or `\~` (e.g. `5\* hotel`). A single `~` as in "~5 minutes" stays as
  it is.
- The shipped fonts have no italic cut of their own; the browser slants them. Fonts installed on the display device
  (e.g. *Segoe UI*) use their real italic.

## Weather

Search for a place (*Search*) and pick the right hit – name, latitude and longitude are filled in. The coordinates can
also be entered by hand. Without coordinates the weather is hidden on the screen. The data comes from Open-Meteo (free,
no API key).

## Guest Wi-Fi

| Setting | Description |
|---------|-------------|
| Name (SSID) | Without a name the Wi-Fi page is hidden. |
| Password | Shown in large letters and contained in the QR code. |
| Encryption | WPA/WPA2/WPA3, WEP or open (no password). |
| Hidden SSID | For networks that do not broadcast their name (needed for the QR code). |
| Note | Optional text below the password, e.g. validity or where to get help. |

The QR code is shown below the form as it appears on the screen.

## API & MCP

The card at the bottom shows the addresses of the [[REST API]] and the [[MCP Server]] of your installation and the
command to connect Claude Code.
