# Logos — Status: Empty (by accurate reflection of current state)

## What belongs here

A finished, professional logo package — typically including:
- Full-colour logo (combination mark: icon + wordmark)
- Black version (for single-colour print)
- White version (for dark backgrounds)
- Horizontal lockup
- Vertical/stacked lockup
- Icon-only mark
- Files in SVG, PDF, EPS, AI, and PNG (transparent) formats

## Why this folder is currently empty

**Datum Industrial does not yet have a finished, professionally designed logo.** The website's header
and footer currently display a simple text treatment — "DATUM INDUSTRIAL" set in the brand's display
typeface — paired with the `DatumMark` icon (an engineering datum/target symbol). This is a functional
placeholder built directly into the website's code, not an exported, standalone logo file, and it was
never intended as a finished brand mark.

You can see the current treatment in:
- `Brand/Icons/` — the `DatumMark` icon, extracted as standalone SVG/PNG files
- `Documents/Logo Development/Logo-Development-Notes.md` — a full explanation of the current
  implementation and recommendations for evolving it into a real logo system

## Recommendation

Commission a logo designer or design studio to develop a proper combination mark before this asset
library is used for anything permanent or expensive — signage, vehicle wraps, trade show graphics, or
printed materials. Using the current text+icon treatment as a temporary stand-in for digital/web use is
reasonable; using it as the basis for a vehicle wrap or permanent sign is not recommended without a
proper logo development pass first.

See `Documents/Brand Evolution/Brand-Evolution-Roadmap.md` for priority and sequencing guidance.

## Suggested specifications for the eventual logo package

| File | Format | Notes |
|---|---|---|
| `logo-full-colour.svg` | SVG | Vector, scalable to any size |
| `logo-black.svg` / `.png` | SVG + PNG | For single-colour and light-background print use |
| `logo-white.svg` / `.png` | SVG + PNG | For dark backgrounds and vehicle wraps |
| `logo-horizontal.svg` | SVG | Icon + wordmark side by side — primary web header use |
| `logo-vertical.svg` | SVG | Icon above wordmark — square/stacked applications (social avatars, app icons) |
| `logo-icon-only.svg` | SVG | Icon mark alone, no wordmark — favicon, app icon, small-space use |
| `logo-transparent.png` | PNG, 2000px+ on the long edge | High-res transparent background for general use |
| `logo.pdf` | Vector PDF | For professional print production |
| `logo.eps` | EPS | For sign shops, embroidery digitizers, and legacy print workflows that require it |
| `logo.ai` | Adobe Illustrator native | If the designer works in Illustrator — gives the most editable source file |

**Naming convention to maintain:** lowercase, hyphen-separated, descriptive — matching the pattern
already used elsewhere in this library (e.g. `datum-mark-icon-orange.svg`).
