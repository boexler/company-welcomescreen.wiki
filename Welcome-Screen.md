# Welcome Screen

The welcome screen is the page at `/` – a regular web page for a TV or a kiosk stele in the reception area. It scales
with the screen (Full HD, 4K, portrait) and needs no configuration on the device itself.

**Layout of the page:** your own logo top left with the current weather next to it, the time and date top right, the
content in the middle and the navigation (*Home*, *Weather*, *Wi-Fi*) at the bottom. Logo, colors, fonts and spacing are
set in the [[Layouts]].

## Home: today's visits

Every visit of the day gets its own tile with:

1. the headline (default: "Welcome", can be changed per visit or in the [[Settings]]),
2. the company logo,
3. the company name,
4. an optional additional text (e.g. project number, meeting room),
5. the employees – as name tags or with pictures (per visit, see [[Visits]]),
6. the in-house contacts ("Your contacts: …").

![Three visits side by side](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-home.webp)

**Several visits are shown side by side**, all tiles have the same height, and the sections of the tiles line up:
if one visit has an additional text, the other tiles leave the same space, so logos, names and employees are always at
the same height. The tiles are sorted by the first day of the visit, then alphabetically by company name.

| Visits on the day | Arrangement (landscape) | Arrangement (portrait) |
|-------------------|-------------------------|------------------------|
| 1 | one large tile | one large tile |
| 2 – 4 | all in one row | 1 column (2 visits), 2 columns (3 or more) |
| 5 or more | two rows | 2 columns |

The gap between the tiles and the size of the company logos are set in the [[Layouts]].

**Nothing is ever hidden under the navigation:** if the content does not fit between header and navigation (many
employees, long texts, large fonts), it is zoomed out until it fits – the tiles then get wider again and the text
reflows. The gap to the navigation is configurable as well.

A single visit fills the middle of the screen:

![A single visit with employee pictures](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-single.webp)

### No visit today

Without a visit the screen shows a neutral greeting with your own company name and an optional text – both are set in
the [[Settings]]. Parts of these texts can be emphasized – here "line" in the company name is bold and in the accent
color (see [Emphasizing text](Settings#emphasizing-text)).

![Greeting without a visit](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-idle.webp)

## Weather

Current weather with "feels like", humidity and wind, the next eight hours and five days. The data comes from
[Open-Meteo](https://open-meteo.com) (free, no API key); the server fetches it every 10 minutes, so the display itself
never talks to third parties. The weather next to the logo opens this page as well. The location is set in the
[[Settings]] – without a location the weather is hidden.

![Weather page](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-weather.webp)

## Wi-Fi

Network name, password and a QR code that phones can scan to connect directly. The page only appears once a network
name (SSID) is set in the [[Settings]].

![Guest Wi-Fi page](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-wifi.webp)

After 20 seconds without interaction (configurable) the screen returns to *Home*; the line under the navigation shows
the remaining time.

## Portrait screens (stele)

On portrait screens the tiles are arranged in up to two columns, the weather shows fewer hours and days per row, and
the Wi-Fi page stacks the QR code below the text.

<img src="https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-portrait.webp" alt="Portrait screen" width="400">

## Setting up the display device

Any device with a current browser works – e.g. a Raspberry Pi, a mini PC or a smart TV browser. Example for Chromium in
kiosk mode:

```bash
chromium --kiosk --noerrdialogs --disable-infobars --incognito http://<server>:3000/
```

- Operated by touch or mouse; keyboard: `1` / `2` / `3` for *Home* / *Weather* / *Wi-Fi*, `Esc` back to *Home*.
- The mouse cursor is hidden after 3 seconds.
- The data is refreshed every 30 seconds – new visits and layout changes appear without reloading.
- After an update of the server the page reloads itself.
- `/?video=0` shows the background image instead of a background video on this device (see [[Layouts]]).
- A red bar at the bottom appears when the server cannot be reached; the last content stays visible.

## Preview of another day

`/?date=2026-10-01` shows the screen for another day (also `today`, `tomorrow`, `DD.MM.YYYY`). A yellow badge at the top
marks the preview. The admin area links to it for every visit ("Preview").

## Preview of another layout

`/?layout=Christmas` (name or ID) shows the screen with a layout that is not active – without changing what the other
screens show. Both can be combined: `/?date=tomorrow&layout=Christmas`. See [[Layouts]].
