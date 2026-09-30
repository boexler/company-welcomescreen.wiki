# Languages

The welcome screen, the admin area and the error messages of the API are available in **English** and **German**. The
language is selected in the admin area under *Settings → General* (see [[Settings]]); the initial value comes from
`APP_LANGUAGE` (see [[Installation]]).

Dates and numbers follow the language as well (e.g. "Wednesday 30 September" / "Mittwoch, 30. September").

## Greeting texts

The greeting texts in *Settings → Display* can stay empty – the screen then uses the default greeting of the selected
language ("Welcome" / "Herzlich willkommen"). This way a language switch changes the greeting too.

## Adding a language

All texts live in one file per language in [`locales/`](https://github.com/boexler/company-welcomescreen/tree/main/locales).
The server and the browser use the same files; English is the fallback for missing keys.

1. Copy `locales/en.json` to e.g. `locales/fr.json`.
2. Translate the values (keep the keys and the `{placeholders}`).
3. Set `_meta.name` (shown in the language selection, e.g. `"Français"`) and `_meta.locale` (used for dates and
   numbers, e.g. `"fr-FR"`).
4. Restart the server – the language can now be selected in the admin area.

Entries with `"one"` / `"other"` are chosen by count (singular/plural).
