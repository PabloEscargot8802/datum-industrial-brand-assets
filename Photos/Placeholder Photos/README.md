# Placeholder Photos — Status: Empty (the website uses code-rendered graphics instead)

## What belongs here

Temporary stand-in photography used during development before final photos are available — typically
generic stock or rough placeholder shots dropped in as a visual guide.

## Why this folder is empty

Datum Industrial's website does not use static placeholder image files at all. Instead, every spot on
the site that will eventually hold a photograph currently renders the `IndustrialPlaceholder` component
— a styled, on-brand graphic (dark panel, fine grid pattern, a reference number, the `DatumMark` icon,
and a caption naming what photo belongs there) generated live in the browser from code, not from an
image file.

This was a deliberate decision documented in the website's own README: rather than use generic stock
photography (which the original design brief explicitly rejected — "no cheesy stock imagery, no gears,
no sparks, no welding clichés"), every image slot shows what it's *waiting for* instead of a wrong
photo.

**There are 51 of these placeholder slots across the site**, each with a specific, already-written
description of what photo belongs there. See:
- `Documents/Image Usage/Image-Usage-Inventory.md` — the full list of all 51, with exact page location
- `Documents/Photography Shot List/Photography-Shot-List.md` — organized into a shootable checklist
- `Documents/AI Image Prompts/AI-Image-Prompt-Library.md` — ready-to-use AI generation prompts for each one

## Recommendation

Skip this folder entirely. Go directly to either the Photography Shot List (if commissioning real
photography) or the AI Image Prompt Library (if generating interim imagery), both of which are built
directly from the website's actual, current image needs — not generic placeholders.
