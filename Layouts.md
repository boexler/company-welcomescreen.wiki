# Layouts

A layout is the appearance of the [[Welcome Screen]]. You can keep several layouts (e.g. *Default*, *Christmas*,
*Summer party*) and switch between them with one click – the screen always shows the **active** layout. Layouts are
managed in the admin area under **Layout**.

![Layout settings with live preview](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-layout.webp)

The right side shows a live preview of the active layout (*Reload* after saving) and the list of all layouts. *New
layout* creates another one with default settings; a layout that is not active can be activated or deleted.

## Copying and renaming

- **Copy layout** (next to *Save*) duplicates the layout with all its settings, the background image and the logo. The
  copy is called "*name* (copy)", is not active and opens right away, so you can rename and adjust it. It is the
  saved state that is copied – save changes in the form first. The copy has its own images: deleting it later does not
  affect the original.
- **Renaming:** change the *Name* at the top of the form and save. This also works for the active layout.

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

1. Open your regular layout and click *Copy layout* – the copy starts with your logo, colors and fonts.
2. Rename the copy (e.g. *Christmas*), choose a background image, adjust colors and fonts and save.
3. Click *Activate* – all screens switch within 30 seconds.
4. Afterwards activate the previous layout again. The active layout cannot be deleted.
