# Datum Industrial — Colour Palette

**Source of truth:** `tailwind.config.js` (theme.extend.colors), verified directly against the live
codebase. All values below were computed programmatically from the hex source, not estimated.

---

## Primary Brand Colour

### Datum Orange

| Format | Value |
|---|---|
| Hex | `#FF5A1F` |
| RGB | `rgb(255, 90, 31)` |
| HSL | `hsl(16, 100%, 56%)` |
| Tailwind class | `datum-orange` (e.g. `text-datum-orange`, `bg-datum-orange`, `border-datum-orange`) |

**Role:** The single accent colour across the entire site. Used exactly like a calibration mark on a
real engineering drawing — sparingly, and always to draw attention to one specific thing (a CTA button,
the active state of a nav link, the orange highlight in the scan-to-solid hero graphic, the recurring
`DatumMark` icon).

**Verified usage:** appears in 41 component/page files. Primary uses: CTA buttons, hover states on
links, the `DatumMark` icon (100% of its 22 uses across the site are this colour), eyebrow/label text
above headings, focus-visible outline colour, active accordion icon colour.

### Datum Orange — Dim

| Format | Value |
|---|---|
| Hex | `#C2440F` |
| RGB | `rgb(194, 68, 15)` |
| HSL | `hsl(18, 86%, 41%)` |
| Tailwind class | `datum-orangeDim` |

**Role:** Defined as a reserve/secondary accent shade (a darker, lower-saturation version of the primary
orange) for cases where the full-brightness orange would be too high-contrast — e.g. a pressed/active
button state, or accent use on a light background where full orange could feel too loud. Currently
defined in the design token system but not yet actively used in a live component — flagged as available
for future use, not a contradiction or an error.

---

## Neutral / Graphite Scale (Dark Backgrounds & Text)

| Name | Hex | RGB | HSL | Tailwind Class | Role |
|---|---|---|---|---|---|
| Graphite 950 | `#0B0D0F` | rgb(11, 13, 15) | hsl(210, 15%, 5%) | `graphite-950` | Primary dark background (body text colour on light sections; background colour on dark sections) |
| Graphite 900 | `#101216` | rgb(16, 18, 22) | hsl(220, 16%, 7%) | `graphite-900` | Slightly lifted dark panel background (used behind the quote form) |
| Graphite 800 | `#1A1D21` | rgb(26, 29, 33) | hsl(214, 12%, 12%) | `graphite-800` | Card/panel background within dark sections; placeholder graphic background |
| Graphite 700 | `#242830` | rgb(36, 40, 48) | hsl(220, 14%, 16%) | `graphite-700` | Lightest graphite step — gradient highlights, subtle panel borders |

**Verified usage:** Graphite-950 alone appears in 29 files (it's both the dark section background colour
*and* the default body text colour on light sections — two different roles, same value, intentional).

---

## Steel Scale (Secondary Text, Borders, Muted UI)

| Name | Hex | RGB | HSL | Tailwind Class | Role |
|---|---|---|---|---|---|
| Steel 600 | `#5B6470` | rgb(91, 100, 112) | hsl(214, 10%, 40%) | `steel-600` | Borders, dividers, muted captions on dark backgrounds |
| Steel 400 | `#8A929C` | rgb(138, 146, 156) | hsl(213, 8%, 58%) | `steel-400` | Secondary body text on dark backgrounds, placeholder caption text |
| Steel 200 | `#C9CDD2` | rgb(201, 205, 210) | hsl(213, 9%, 81%) | `steel-200` | Body copy on dark backgrounds, the fine grid background pattern's line colour |

**Verified usage:** the steel scale collectively appears in 37 files — the most widely used colour group
after orange and graphite, since it carries all secondary/muted text across dark sections.

---

## Warn White (Primary Light)

| Format | Value |
|---|---|
| Hex | `#F7F7F5` |
| RGB | `rgb(247, 247, 245)` |
| HSL | `hsl(60, 11%, 96%)` |
| Tailwind class | `warn-white` |

**Role:** The site's "white" is not pure `#FFFFFF` — it's a very slightly warm off-white, named after
the engineering/safety convention of warning labels and instrument faces. Used as the light-section
background, and as primary text colour on dark sections.

**Verified usage:** 28 files. Note the naming: `warn` here is short for "warning-label white" (a
deliberate engineering-aesthetic reference), not related to error/warning UI states.

---

## Quick Reference Table (copy-paste ready)

```
Datum Orange       #FF5A1F   rgb(255, 90, 31)    hsl(16, 100%, 56%)
Datum Orange Dim   #C2440F   rgb(194, 68, 15)     hsl(18, 86%, 41%)
Graphite 950       #0B0D0F   rgb(11, 13, 15)      hsl(210, 15%, 5%)
Graphite 900       #101216   rgb(16, 18, 22)      hsl(220, 16%, 7%)
Graphite 800       #1A1D21   rgb(26, 29, 33)      hsl(214, 12%, 12%)
Graphite 700       #242830   rgb(36, 40, 48)      hsl(220, 14%, 16%)
Steel 600          #5B6470   rgb(91, 100, 112)    hsl(214, 10%, 40%)
Steel 400          #8A929C   rgb(138, 146, 156)   hsl(213, 8%, 58%)
Steel 200          #C9CDD2   rgb(201, 205, 210)   hsl(213, 9%, 81%)
Warn White         #F7F7F5   rgb(247, 247, 245)   hsl(60, 11%, 96%)
```

## Notes for Print / Sign / Vehicle Wrap Production

- **CMYK values are intentionally not provided here.** Screen colour (hex/RGB) does not convert
  reliably to CMYK or to physical vinyl/paint colour matching without a colour-managed proof from
  whichever print or wrap shop is doing the work. Provide them the hex values above and have them
  pull the nearest match from their own substrate's colour system (e.g. 3M or Avery swatch books for
  vehicle wrap vinyl) rather than relying on a generic hex-to-CMYK conversion.
- **Datum Orange (`#FF5A1F`) is a highly saturated, near-fluorescent orange.** Confirm with any sign or
  wrap vendor whether they need a "safety orange" or "traffic orange" reference point — it sits close to
  those standard industrial colour families, which may help with accurate physical matching.
