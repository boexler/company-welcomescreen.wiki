# MCP Server

The welcome screen includes an [MCP](https://modelcontextprotocol.io) server. With it, Claude and other AI assistants
can manage visits in plain language – e.g. straight from a chat or from the calendar invitation of a meeting.

- **Endpoint:** `http(s)://<server>/mcp` (Streamable HTTP, stateless)
- **Authentication:** `Authorization: Bearer <ADMIN_TOKEN>`

## Connecting

Claude Code:

```bash
claude mcp add --transport http welcomescreen https://<server>/mcp --header "Authorization: Bearer <ADMIN_TOKEN>"
```

Or in a `.mcp.json`:

```json
{
  "mcpServers": {
    "welcomescreen": {
      "type": "http",
      "url": "https://<server>/mcp",
      "headers": { "Authorization": "Bearer <ADMIN_TOKEN>" }
    }
  }
}
```

The admin area shows the exact command for your installation under *Settings → API & MCP*.

## Tools

| Tool | Purpose |
|------|---------|
| `get_overview` | Visits today, tomorrow and in the next 30 days, all companies, the active layout |
| `get_display` | What the screen shows on a given day, optionally with a layout other than the active one |
| `list_companies`, `get_company`, `create_company`, `update_company`, `delete_company` | Companies |
| `list_employees`, `create_employee`, `update_employee`, `delete_employee` | Employees (incl. pool picture and initials color) |
| `list_avatars`, `add_avatar`, `delete_avatar` | Picture pool |
| `list_visits`, `schedule_visit`, `update_visit`, `cancel_visit` | Visits (employees and their order, pictures, texts, contacts) |
| `list_layouts`, `update_layout`, `copy_layout`, `activate_layout` | Layouts (incl. size of the own and the visitors' logos, spacing, fonts/sizes/colors) |
| `get_settings`, `update_settings` | Language, texts, timings, weather location, guest Wi-Fi |

Companies, employees, layouts and pool pictures can be referenced by ID **or** exact name. Dates are accepted as
`YYYY-MM-DD`, `DD.MM.YYYY`, `today` / `tomorrow` or `heute` / `morgen` / `übermorgen`. Images (logo, photo, background)
can be passed as an **http(s) URL** (the server downloads the image), SVG markup, data URL or Base64; a background video
is passed as an http(s) URL. Error messages use
the language configured in the [[Settings]].

## Example prompts

- *"Tomorrow Northwind Engineering is visiting with Anna Becker and Jonas Weber, their contacts are John Smith and Lisa
  Miller."*
- *"Solaris Energy is coming from Monday to Wednesday next week – show only the company, no employees."*
- *"Add Hexa Robotics with the logo from https://example.com/hexa-logo.svg and the employees Noah Wagner (Service
  Technician) and Emma Schulz (Sales Engineer)."*
- *"Show the pictures for the Northwind visit and put Lea Hoffmann first."*
- *"Change the guest Wi-Fi password to Maple-Harbor-4821."*
- *"Write our company name as Brightline Systems with 'line' bold and highlighted."*
- *"Make the company names 20 % larger and use Playfair Display for them."*
- *"Copy the layout Default as Christmas and activate it."*
- *"Use the video at https://example.com/factory.mp4 as the background of the layout Default."*
- *"What does the welcome screen show tomorrow?"*
