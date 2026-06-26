# Datum Industrial — Asset Inventory

Complete file listing for this Brand Asset Library, generated directly from the delivered package.

---

## Extracted Visual Assets (Real Files, Not Documentation)

### Brand / Icons

| File | Format | Dimensions | Notes |
|---|---|---|---|
| `datum-mark-icon-orange.svg` | SVG (vector) | Scalable | Primary brand colour — matches live site usage exactly |
| `datum-mark-icon-black.svg` | SVG (vector) | Scalable | For light backgrounds / single-colour print |
| `datum-mark-icon-white.svg` | SVG (vector) | Scalable | For dark backgrounds / vehicle wraps on dark paint |
| `datum-mark-icon-{orange,black,white}-512.png` | PNG, transparent | 512×512 | High-res raster, all 3 colours |
| `datum-mark-icon-{orange,black,white}-256.png` | PNG, transparent | 256×256 | |
| `datum-mark-icon-{orange,black,white}-128.png` | PNG, transparent | 128×128 | |
| `datum-mark-icon-{orange,black,white}-64.png` | PNG, transparent | 64×64 | |
| `datum-mark-icon-{orange,black,white}-32.png` | PNG, transparent | 32×32 | |

**Editable format:** SVG files are fully editable (plain vector markup, no embedded raster data).
**Source:** extracted directly from `src/components/ui/DatumMark.tsx` in the website codebase.

### Brand / Favicons

| File | Format | Dimensions | Notes |
|---|---|---|---|
| `favicon.svg` | SVG (vector) | Scalable | **The actual live favicon currently in production use** — copied directly from `public/favicon.svg`, includes the rounded dark background baked in (different from the standalone DatumMark icon above) |
| `favicon-16.png` | PNG, rounded-square with transparent corners | 16×16 | Rasterized directly from `favicon.svg` — pixel-accurate match to the live production favicon |
| `favicon-32.png` | PNG, rounded-square with transparent corners | 32×32 | Same |
| `favicon-48.png` | PNG, rounded-square with transparent corners | 48×48 | Same |

*(The dark background square has slightly rounded corners in the source SVG, so the four corner pixels
of each PNG are transparent while the rest of the square is opaque — this is correct, intentional
behaviour matching the live favicon, not a rendering error.)*

**A true multi-resolution `.ico` file was not produced** — no `.ico`-writing tool was available in the
environment this library was built in. The live website doesn't need one (modern browsers read
`favicon.svg` directly), so this only matters for older tools/clients that specifically require `.ico`.
If needed, any online SVG-to-ICO converter can generate one from `favicon.svg` in under a minute.

### Brand / App Icons

| File | Format | Dimensions | Notes |
|---|---|---|---|
| `apple-touch-icon-180.png` | PNG, **opaque** | 180×180 | Graphite-950 background + centred orange mark, verified opaque (not transparent) per Apple convention |
| `android-icon-192.png` | PNG, **opaque** | 192×192 | Same background treatment, Android/PWA standard size |
| `android-icon-512.png` | PNG, **opaque** | 512×512 | Same treatment, Android/PWA standard size |

### Brand / Browser Icons

| File | Format | Dimensions | Notes |
|---|---|---|---|
| `favicon-32-browser.png` | PNG, transparent | 32×32 | Standard browser tab icon size |

### Website Assets / Decorative Graphics

| File | Format | Notes |
|---|---|---|
| `grid-pattern-fine.svg` | SVG (vector) | The exact tileable 32×32px grid unit used as a CSS background pattern site-wide, at its true production opacity (6%) |
| `grid-pattern-fine-preview-256.svg` | SVG (vector) | A larger reference tile at boosted opacity (30%) purely for visibility when previewing — not representative of live opacity |

### Website Assets / Illustrations

| File | Format | Notes |
|---|---|---|
| `scan-to-solid-motif.svg` | SVG (vector) | Static export of the homepage's signature animated illustration, captured at its fully-resolved end state. See the README in this folder for detail on what's lost in translation from the live animated version. |

---

## Documentation Files

| Document | Location |
|---|---|
| Colour Palette | `Documents/Colour Codes/` and `Brand/Colour Palette/` (duplicated in both locations for convenience) |
| Colour Tokens (machine-readable) | `Brand/Colour Palette/colour-tokens.json` |
| Typography | `Documents/Font List/` and `Brand/Typography/` (duplicated) |
| Project Architecture | `Documents/Project Architecture/` |
| Component Inventory | `Documents/Component Inventory/` |
| Brand Evolution Roadmap | `Documents/Brand Evolution/` |
| Photography Shot List | `Documents/Photography Shot List/` |
| AI Image Prompt Library | `Documents/AI Image Prompts/` |
| Logo Development Notes | `Documents/Logo Development/` |
| Image Usage Inventory | `Documents/Image Usage/` |
| Asset Gap Report | `Documents/Asset Gap Report/` |
| This Asset Inventory | `Documents/Asset Inventory/` |
| Brand Guide (PDF + source) | `Brand/Brand Guide/` |

Every otherwise-empty folder in this library contains a `README.md` explaining what belongs there, why
it's currently empty, and recommendations — see each folder individually, or the Asset Gap Report for a
consolidated summary of all gaps at once.

---

## What Is NOT in This Library (and why)

| Missing item | Reason |
|---|---|
| Finished logo (any format) | Does not exist yet — see `Brand/Logos/README.md` and `Documents/Logo Development/` |
| Any real photograph | None exist in the codebase — see `Photos/Placeholder Photos/README.md` |
| Lucide icon SVG source files | The `lucide-react` npm package wasn't installed in the environment this library was built in, so individual icon files couldn't be extracted from package source directly. All 14 icons in use are named and documented in the Component Inventory; their source SVGs can be downloaded directly from lucide.dev (open-source, ISC licensed — see Licensing Notes for detail) |
| True `.ico` favicon | No `.ico`-writing tool was available; see the Favicons note above |
| PDF/EPS/AI logo exports | No logo exists to export in these formats yet |
| Brand-specific stock/AI photography | None generated — a prompt library was built instead, per project scope |
