# UI Graphics — Status: Components are code, not exportable image files

## What belongs here

Small interface graphics — button icons, form decorations, UI chrome elements.

## Current status

Every UI graphic on the site is either:

1. **A Lucide icon** (an open-source icon library, **ISC licensed** — a permissive license functionally
   similar to MIT; some individual icons carry an additional MIT attribution to the Feather Icons
   project, which Lucide originated from. Neither license requires attribution in the UI. See
   `Documents/Licensing Notes/` for full detail) — 14 distinct icons are in active use
   across the site (arrows, check marks, a phone icon, a map pin, etc.). These are loaded as React
   components from the `lucide-react` npm package, not as individual image files. See
   `Documents/Asset Inventory/Asset-Inventory.md` for the full list of which icons are used where.
   Since they come from a well-known open-source library, the actual SVG source for any of them can be
   downloaded directly from **lucide.dev** — search by name (e.g. "arrow-right", "check", "map-pin") to
   get the exact same icon used on the site.
2. **The `DatumMark` icon** — the site's one custom-built icon, already extracted as standalone SVG/PNG
   files in `Brand/Icons/`.

## Why no other UI graphics exist as separate files

The site's buttons, cards, tags, and form fields are all built from CSS (Tailwind utility classes) —
borders, padding, background colours, hover states — rather than from image-based graphics. This is
intentional and is good practice for a fast-loading, accessible website: CSS-based UI elements scale
correctly at any size, work with screen readers, and add zero image-loading weight to the page.

## Recommendation

No action needed. If a future redesign introduces custom illustrated UI elements (beyond icons and
CSS-based components), this is the correct destination folder for them.
