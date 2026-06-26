# Background Images — Status: Not applicable as photography; covered by code-rendered patterns

## What belongs here

Large background images or textures used behind page sections.

## Current status

The website does not use photographic background images anywhere. The only background "texture" on the
site is the fine grid pattern — a code-generated CSS background (`bg-grid-fine` in the Tailwind config),
not an image file. This has already been extracted as a standalone SVG:

- `Website Assets/Decorative Graphics/grid-pattern-fine.svg` (the tileable unit, matching the live
  site's actual values)
- `Website Assets/Decorative Graphics/grid-pattern-fine-preview-256.svg` (a larger, higher-opacity
  preview tile for visual reference — note the opacity is intentionally boosted for visibility in this
  preview file; the live site uses a much subtler 6% opacity)

## Recommendation

No action needed here unless a future redesign introduces actual photographic backgrounds — in which
case, this folder is the correct destination, following the same WebP/AVIF, compressed, sub-200KB
guidance used elsewhere in this library.
