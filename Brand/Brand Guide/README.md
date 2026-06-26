# Brand Guide — Status: Complete (PDF delivered in this folder)

## What belongs here

A formal Brand Guide document covering logo usage, spacing, colour, typography, buttons, cards, icons,
photography style, and brand personality/voice.

## Status

**`Brand-Guide.pdf`** (8 pages) is the finished Brand Guide, generated directly from this asset
library's verified colour, typography, and component documentation — every value in it was checked
against the live website codebase, not designed fresh or approximated.

**`Brand-Guide-source.html`** is the editable source file the PDF was generated from, included so the
guide can be updated later (e.g. once a finished logo or real photography exist) without rebuilding it
from scratch.

The guide accurately reflects what currently exists on the live website: a defined colour system,
typography system, component patterns (buttons, cards, tags), and the `DatumMark` icon — and explicitly
flags the one major gap (no finished logo) rather than presenting the current text+icon header treatment
as a finished brand mark.

**One disclosed limitation:** the typography page's type specimens are set in system-font substitutes
(a bold sans-serif and a true monospace) rather than the exact brand typefaces (Inter Tight, Inter,
JetBrains Mono), since this guide was built in an environment without direct internet access to download
those specific font files. The labelled names and weights shown are accurate; only the visual rendering
in this specific PDF is a stand-in. This is disclosed directly in the PDF itself (typography page,
footnote). If pixel-perfect typeface rendering is needed, re-run `Brand-Guide-source.html` through a
PDF generator after installing the three real fonts locally — the HTML and CSS structure don't need any
other changes.

## What's intentionally NOT in the current Brand Guide

- **Final logo usage rules** (minimum size, clear space, incorrect usage examples) — cannot be
  meaningfully documented until a finished logo exists. See `Documents/Logo Development/` and
  `Documents/Brand Evolution/Brand-Evolution-Roadmap.md`.
- **Photography style guidelines** — the site currently uses styled placeholder graphics instead of real
  photography, so there is no photography style to document yet. See `Documents/Photography Shot
  List/` and `Documents/AI Image Prompts/` for how to fill this gap.

## Recommendation

Treat the current Brand Guide as v1 — accurate to today's website, useful for any developer, designer,
or vendor working with the site as it exists now. Plan to revise it once a finished logo and real
photography exist, at which point the two flagged gaps above can be filled in properly, and consider
re-rendering with the real brand fonts installed for a fully pixel-accurate version.
