# Companies and Employees

Visiting companies and their employees are managed in the admin area under **Companies**.

![Companies and the picture pool](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-companies.webp)

## Companies

*New company* needs a **name** (unique) and optionally a **logo**. The overview shows every company with its logo, the
number of employees and the next visit; a click opens the company.

On the company page you can

- change the name, the logo and an **internal note** (not shown on the screen),
- *Schedule visit* (opens [[Visits]]),
- *Delete company* – this also deletes its employees and visits,
- add, edit and delete employees,
- see the upcoming visits of the company.

![Company page with the picture choice of an employee](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-company.webp)

### Logos and other images

Logos work best as PNG or SVG with a transparent background; on the screen they are placed on a white card. Accepted
formats: PNG, JPEG, GIF, WEBP and SVG, up to 8 MB.

Every image field offers two ways:

- **Choose file** – upload an image from your computer, or
- **… or image URL** – paste the address of an image on the web (e.g. the logo on the company's website). When saving,
  the server downloads the image once and stores it like an upload; later changes on the website have no effect.

The small preview next to the field shows the chosen image before saving. *Remove* deletes the current image.

## Employees

An employee has a **name** (unique within the company), an optional **position** (e.g. "Project Manager") and a
**picture**. Which employees are greeted, and in which order, is decided per visit (see [[Visits]]).

### Employee pictures

The picture is chosen with one click:

| Option | Shown on the screen |
|--------|---------------------|
| **Initials** | The initials on a colored circle. The color is derived from the name – or tick *Own background color for the initials* and pick one. |
| **A picture from the pool** (e.g. *Smiley*, *Llama*) | The default picture from the picture pool (see below). |
| **Own photo** | An uploaded photo (*Upload photo*) or a photo from a URL (*… or image URL*). |

Pictures are only shown on the screen if *Show pictures of the employees* is switched on for the visit – by default the
screen shows name tags.

## Picture pool

The picture pool at the bottom of the *Companies* page holds default pictures that can be chosen for any employee
instead of an own photo – handy for a consistent, friendly look without collecting photos. The pool starts with two
pictures (*Smiley* and *Llama*).

- **Add** a picture: name (optional) plus a file or an image URL.
- **Delete** a picture: employees that used it show their initials again.
- Each picture shows how many employees use it.

Square images work best; they are cropped to a circle on the screen.
