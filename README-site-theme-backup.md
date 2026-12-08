# AUS website theme — backup and recovery

Backup of the two files that the American Uveitis Society website's
appearance depends on. Saved 8 December 2026.

## What these are

**`MainTemplate.tpl`** — a theme override. It is the standard WildApricot
master template with one line added, which loads the custom stylesheet on
every page:

```html
<link href="/resources/Site/uveitis-society.css?cb=494309202507206" rel="stylesheet" type="text/css">
```

**`uveitis-society.css`** — the site's entire custom design: colours,
typography (EB Garamond and Source Sans 3), header and navigation layout,
the purple banner, forms, members table, footer.

Originally written by Richard Powell, last updated 25 July 2025.

## Where they live on the live site

| File | Location in WildApricot |
|---|---|
| `MainTemplate.tpl` | `/Theme_Overrides/bookshelf_textbook.v3.0/` |
| `uveitis-society.css` | `/resources/Site/` |

Both are reached through **Website > File management**, or over WebDAV at
`https://uveitissociety.org/resources/`.

## Why this backup exists

On 7 December 2026 the site suddenly lost its entire design. Every page
fell back to the plain built-in theme — wrong colours, wrong fonts, wrong
header.

The cause was a single setting. Under **Website > Theme overrides** there
is an **Enable / Disable theme overrides** toggle. It had been switched
off. With overrides disabled, WildApricot ignores `MainTemplate.tpl`, so
the line loading `uveitis-society.css` never runs, and the stylesheet never
reaches the page.

The warning that appears when editing pages gives no hint that it controls
the look of the whole site, so it is easy to click past by accident.

## If the site loses its appearance again

1. Admin Dashboard > **Website** > **Theme overrides**
2. If it says *Theme overrides disabled*, click **Enable theme overrides**
3. If an error appears afterwards, click **Rebuild theme**
4. Reload the site with **Ctrl+F5** — the old stylesheet caches in the browser

That is usually the whole fix, and nothing needs restoring from this backup.

## If the files themselves are gone

1. Upload `MainTemplate.tpl` to `/Theme_Overrides/bookshelf_textbook.v3.0/`
2. Upload `uveitis-society.css` to `/resources/Site/`
3. Enable theme overrides, then rebuild the theme

## Notes

- The `?cb=494309202507206` on the end of the stylesheet address is a cache
  buster. If you edit the CSS and the change does not appear, change that
  number in `MainTemplate.tpl` to force browsers to fetch the new file.
- `/Theme_Overrides/` also holds folders for `simple_colored_green.v3.0` and
  `treehouse_simple.v3.0`. Those are leftovers from earlier themes and are
  not in use. The live theme is `bookshelf_textbook.v3.0`.
- Check this backup against the live files once a year, or after anyone
  changes the design.
