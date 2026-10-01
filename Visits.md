# Visits

A visit says: *company X is coming on these days*. On these days the [[Welcome Screen]] greets the company
automatically – nothing has to be switched on or off by hand. Visits are managed in the admin area under **Visits**.

![Visits in the admin area](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-visits.webp)

The page shows the form for a new visit and below it all upcoming visits grouped by day (today is highlighted). With
*Show past visits* the list also contains the last 180 days. Every visit has three buttons:

- **Preview** opens the welcome screen for the day of the visit (see [Preview of another day](Welcome-Screen#preview-of-another-day)).
- **Edit** loads the visit into the form.
- **Delete** cancels the visit.

The buttons *Today's display* and *Preview tomorrow* at the top open the screen for today and tomorrow.

## Scheduling a visit

![Editing a visit](https://raw.githubusercontent.com/wiki/boexler/company-welcomescreen/images/admin-visit-edit.webp)

| Field | Meaning |
|-------|---------|
| **Company** | The visiting company. Companies are created under [[Companies and Employees]]. |
| **Date** / **Until** | First and last day. *Until* stays empty for one-day visits. The buttons *Today*, *Tomorrow* and *Day after tomorrow* fill in the date. |
| **Employees shown** | Which employees of the company are greeted (see below). |
| **Show pictures of the employees** | Shows the pictures of the employees; off by default (see below). |
| **Headline** | Text above the company name. Empty = the greeting from the [[Settings]] or "Welcome". Parts can be emphasized (see below). |
| **In-house contacts** | Up to 10 people of your company, shown as "Your contact(s): …". *+ Add contact* adds a field, *×* removes one. |
| **Additional text** | Shown below the company name, e.g. *"Project no. 4711 · Kick-off in conference room Rhine"*. Parts can be emphasized (see below). |

### Employees shown

- **All employees of the company** – every employee of the company, including employees added later.
- **Selection** – only the ticked employees.
- **No employees (company only)** – the tile shows only logo, name, text and contacts. Useful when you do not know who
  is coming, or for companies without employees on file.

### Order of the employees

The list shows the employees in the order in which they appear on the screen. By default they are sorted
alphabetically. Change the order

- by **drag and drop** (grab a row with the mouse or – on touch screens – at the handle ⠿), or
- with the **↑ / ↓** buttons of a row.

*Sort alphabetically* restores the default order. The order is stored per visit, so the same company can appear in a
different order on another visit. It also applies to *All employees*; employees added later are placed at the end in
alphabetical order.

### Pictures of the employees

By default the screen shows the employees as name tags (name and position). With **Show pictures of the employees**
the tile shows a picture for every employee of this visit – their own photo, a picture from the pool or their initials
(see [Employee pictures](Companies-and-Employees#employee-pictures)). It is always all or none per visit, so the tile
stays uniform. In the screenshot on the [[Welcome Screen]], *Northwind Engineering* is shown with pictures and
*Solaris Energy* without.

Whether the positions are shown is a global switch in the [[Settings]] (*Show employee positions*).

### Emphasizing parts of the texts

In the headline and the additional text, parts can be emphasized: `*text*` = highlighted (accent color), `**text**` =
bold, `***text***` = both, `~text~` = italic. In the screenshot above the additional text is `Project no. ***4711*** · Kick-off in
conference room "Rhine"` – the project number appears bold and in the accent color. A live preview below the field shows
the result while typing; the box *Emphasizing text* at the bottom of the form explains the notation. Details:
[Emphasizing text](Settings#emphasizing-text).

## Multi-day visits

A visit from Monday to Wednesday is shown on all three days. In the list it appears under "Today" while it is running.

## Via API or AI assistant

Visits can also be scheduled via the [[REST API]] or in plain language via the [[MCP Server]], e.g.
*"Northwind Engineering is visiting tomorrow with Anna Becker and Jonas Weber, their contact is John Smith."*
