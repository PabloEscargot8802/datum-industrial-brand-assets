# Logo Development Notes

## Current Logo Implementation

Datum Industrial does not currently have a finished, exported logo file. What functions as the
company's visual identity on the website is a live, code-rendered treatment:

- **The wordmark** is plain text — "DATUM" in the display typeface at full opacity, followed by
  "INDUSTRIAL" in the same typeface but rendered in a muted steel-grey colour and lighter visual weight.
  This is set directly in code (`src/components/layout/Header.tsx` and `Footer.tsx`), not an image or
  exported logo file.
- **The icon** is `DatumMark` — a small SVG component (`src/components/ui/DatumMark.tsx`) depicting an
  engineering datum/target symbol: a circle with a small filled centre dot and four tick marks extending
  outward at top, bottom, left, and right (visually similar to a surveyor's target or a technical
  drawing's reference-point symbol).

These two elements are placed side by side — icon, then wordmark — in the header and footer, which is
the closest thing the site has to a "logo lockup" today. It was built as a functional placeholder
sufficient for a working website, not as a finished, designed brand mark.

## The DatumMark Icon

**What it is:** a geometric SVG built from two concentric circles (one stroked outline, one small filled
dot at the centre) and four short line segments extending from the circle outward in each cardinal
direction — visually reading as a target, crosshair, or surveying reference mark.

**Where the concept comes from:** in real engineering and manufacturing, a "datum" is a reference point,
line, or surface that all other measurements on a part are taken from — it's the literal origin of
measurement. The icon is a direct visual reference to that concept, which also ties directly to the
company name. This is a genuinely strong conceptual foundation for a brand mark — it's not an arbitrary
shape, it's load-bearing with real meaning specific to this company's positioning.

**Current usage pattern (verified across the codebase):** used in 16 files, always rendered in the
brand's orange accent colour (`#FF5A1F`), at sizes ranging from 12px (inside placeholder graphics) to
36px (error pages, 404 page). It never appears in any other colour on the live site, though standalone
black and white versions have been generated for this asset library (see `Brand/Icons/`) for contexts
where the orange version won't have enough contrast (e.g. single-colour print, certain print substrate
colours).

**Strengths as a starting point for a real logo:**
- Conceptually strong, directly tied to the company name and to real engineering terminology
- Already simple and geometric enough to work at very small sizes (favicon, app icon) — a property that's
  hard to retrofit into a logo designed without that constraint in mind
- Already has a small amount of real-world recognition built up from live site usage

**Limitations as currently built:**
- It was built as a quick, functional UI icon, not as a logo — it has not been through any of the
  refinement a professional logo designer would apply (precise proportions, optical balance, scalability
  testing across extreme size ranges, testing against varied background colours and materials)
- There is no wordmark treatment at all — the current "DATUM INDUSTRIAL" text is just system/web
  typography, not custom letterforms or a designed wordmark
- It has only ever been tested digitally, never against physical production methods (embroidery,
  vehicle vinyl, laser engraving, screen printing) where fine detail and thin line weights can behave
  very differently than on a screen

## Recommendations for Evolving This Into a Professional Brand System

1. **Bring `DatumMark` to a professional logo designer as a candidate, not a fixed deliverable.** The
   concept is strong enough to be worth preserving; the execution should be refined by someone who can
   evaluate and adjust stroke weights, proportions, and optical balance properly.
2. **Develop a proper wordmark alongside it**, rather than relying on system typography set in
   Tailwind/CSS. Even a refined custom letter-spacing and weight treatment of the existing Inter Tight
   typeface (the same face used for headings sitewide) could be a reasonable, fast path to a coherent
   wordmark without commissioning fully custom lettering — worth raising as an option with the designer.
3. **Test the resulting mark at the extremes** before finalizing: smallest realistic use (favicon, ~16px)
   and largest realistic use (vehicle wrap or trade show banner, several feet across), plus on at least
   one physical substrate sample (printed proof, not just a screen mockup) before committing to vehicle
   wraps or signage.
4. **Once finalized, populate `Brand/Logos/`** with the full export package specified in that folder's
   README — full colour, black, white, horizontal, vertical, icon-only, and the various file formats
   (SVG, PDF, EPS, AI, PNG) needed across web, print, and physical production use cases.

See `Documents/Brand Evolution/Brand-Evolution-Roadmap.md` for how this fits into the broader sequencing
of brand asset priorities.
