# Layouts

A layout is the appearance of the [[Welcome Screen]]. You can keep several layouts (e.g. *Default*, *Christmas*,
*Summer party*) and switch between them with one click – the screen always shows the **active** layout. Layouts are
managed in the admin area under **Layout**.

![The active layout on the left, another layout on the right](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-layout.webp)

## The layout page

The page shows two layouts side by side, each with its **preview on top and its parameters below**:

- **Left – the active layout:** what the screen shows right now. Changes are visible on the screen as soon as they are
  saved.
- **Right – another layout:** pick one of the other layouts from the list at the top. You can adjust it and see the
  result in its own preview **without touching the active layout** – ideal for preparing a seasonal layout. *New
  layout* creates another one with default settings. The browser remembers which layout you looked at last.

The previews are the real welcome screen, scaled down, with today's visits. They show the **saved** state: save the
form to see a change (the preview then reloads; *Reload* does the same). *Open large ↗* opens the preview in its own
tab.

On narrow windows the two layouts are shown one below the other – first the active one.

### Buttons

| Where | Button | What it does |
|-------|--------|--------------|
| Header of a layout | **Activate** | Makes this layout the active one – all screens switch within 30 seconds, and the two layouts swap sides. Only for layouts that are not active. |
| Header of a layout | **Copy layout** | Duplicates the layout (see below). |
| Header of a layout | **Delete** | Deletes the layout. The active layout cannot be deleted. |
| Bottom of the form | **Save "*name*"** | Saves the parameters of this layout. The bar stays at the bottom edge of the window while you scroll, so it is always within reach. |

## Copying and renaming

- **Copy layout** duplicates the layout with all its settings, the background image and the logo. The copy is called
  "*name* (copy)", is not active and opens on the right, so you can rename and adjust it. It is the saved state that
  is copied – save changes in the form first. The copy has its own images: deleting it later does not affect the
  original.
- **Renaming:** change the *Name* at the top of the form and save. This also works for the active layout.

## Previewing a layout on a real screen

A layout that is not active can be shown on any device without activating it: open `/?layout=<name or ID>`, e.g.
`/?layout=Christmas` – or click *Open large ↗* in the admin area. A yellow badge marks the preview; the screens in your
reception keep showing the active layout.

![Preview of a layout that is not active](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/display-layout-preview.webp)

## Options

| Option | Description |
|--------|-------------|
| **Name** | Name of the layout; change it and save to rename the layout. |
| **Template** | Page structure; currently *Centered glass card* (background image, logo top left, time top right). |
| **Background image** | Landscape, ideally 1920×1080 or 3840×2160, max. 8 MB – upload or image URL. Without an image a colored gradient is used. |
| **Logo top left** | Your own company logo – a light version with a transparent background works best on dark backgrounds. Upload or image URL. |
| **Size of your own logo** | Size of the logo top left, 20–400 % of the default size. |
| **Size of the visitors' logos** | Size of the visiting companies' logos in the visit tiles, 30–300 % of the default size. The logo is scaled together with its white card and never gets wider than the tile; small image files are enlarged as well (and may then look soft – SVG or large PNG logos stay sharp). |
| **Gap between visits** | Space between the visit tiles. |
| **Gap to the navigation at the bottom** | Space between the content and the navigation. |
| **Accent color** | Headline, lines, active navigation, borders of the pictures. It is automatically adjusted slightly if needed so the headline stays readable. |
| **Blur** | Strength of the frosted glass effect (0–60 px). |
| **Soften background** | Darkens the background with light text, brightens it with dark text (0–90 %). |
| **Text color** | Base color of all texts (see below). |
| **Fonts, sizes and colors of the texts** | Per text element, see below. |

The gaps are given in pixels at Full HD and scale with the screen, so a layout looks the same on a 4K screen.

## Text color and light backgrounds

With a light text color (e.g. white) the glass cards are dark and the background is darkened. With a **dark text
color** the cards automatically turn bright and the background is brightened instead – this suits light background
images.

Below the color the admin area rates the contrast between the text color and the average color of the background image
("easy to read", "borderline", "too weak"). *Suggest a matching color* picks white or dark text, whichever reads
better.

## Fonts, sizes and colors of the texts

The collapsible section *Fonts, sizes and colors of the texts* lets you style every text element of the screen
individually. Empty fields keep the default.

![Fonts, sizes and colors per text element](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-typography.webp)

| Element | What it affects |
|---------|-----------------|
| All texts | Default font of the whole screen; the size scales everything |
| Clock: time / Clock: date | The clock top right |
| Weather next to the logo | The small weather display |
| Visit: headline | "Welcome" above the company |
| Visit: company name | The company name |
| Visit: additional text | The additional text of a visit |
| Visit: employee name / position | Names and positions of the employees |
| Visit: in-house contacts | The line "Your contacts: …" |
| No visit: headline / own company name / text | The greeting without a visit |
| Highlighted text (\*…\*) | Parts of free texts marked with `*text*` or `***text***` (see [Emphasizing text](Settings#emphasizing-text)). Default color: the accent color; the size is relative to the surrounding text |
| "Weather" page / "Wi-Fi" page | The whole card; the size scales the whole card |
| Navigation at the bottom | The navigation; the size scales the whole bar |

- **Font** – pick from the list or type a name. Twelve open-source fonts are shipped with the app and served by it
  (Inter, Roboto, Open Sans, Montserrat, Raleway, Nunito, Work Sans, Source Sans 3, Oswald, Playfair Display, Lora,
  Roboto Slab) – no requests to Google or other font services. Any other font name works if the font is installed on
  the display device (e.g. *Segoe UI*, *Arial*, *Georgia*). The field previews the font.
- **Size** – in percent of the default size (25–400 %).
- **Color** – tick the box and pick a color; unticked uses the default color.

*Reset all to default* clears the whole table (saved with *Save*).

Content that becomes too large for the screen is zoomed out automatically, so larger fonts never push the content
under the navigation.

## Seasonal layouts

1. Click *Copy layout* in the header of your regular layout – the copy starts with your logo, colors and fonts and
   opens on the right.
2. Rename the copy (e.g. *Christmas*), choose a background image, adjust colors and fonts and save. Compare its
   preview with the active layout on the left until you are happy with it.
3. Click *Activate* – all screens switch within 30 seconds.
4. After the season, activate the previous layout again; it is now on the right.
