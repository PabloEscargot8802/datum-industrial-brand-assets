# Datum Industrial — Typography

**Source of truth:** `src/app/layout.tsx` (font loading) and `tailwind.config.js` (type scale tokens),
verified directly against the live codebase.

---

## Type Families

The site uses three typefaces, each with a distinct, deliberate role — this is not an accident or
inconsistency; the three-typeface system is part of the brand's "engineering instrument" personality.

### 1. Display — Inter Tight

| | |
|---|---|
| Used for | All headings (H1–H3), the logo wordmark |
| Weights loaded | 500 (Medium), 600 (Semibold), 700 (Bold) |
| Tailwind class | `font-display` |
| CSS variable | `--font-display` |
| Fallback stack | `Inter Tight, sans-serif` |
| Source | Google Fonts, loaded via `next/font/google` |

**Why this face:** tighter letter-spacing than standard Inter, giving headlines a confident, slightly
compressed, "engineering instrument" feel rather than a soft corporate-friendly one.

### 2. Body — Inter

| | |
|---|---|
| Used for | All paragraph text, UI labels, form fields |
| Weights loaded | 400 (Regular), 500 (Medium), 600 (Semibold) |
| Tailwind class | `font-body` |
| CSS variable | `--font-body` |
| Fallback stack | `Inter, sans-serif` |
| Source | Google Fonts, loaded via `next/font/google` |

**Why this face:** chosen specifically for readability at body-copy sizes across long-form service and
industry page content — distinct from the display face so headings and body text are never confused
visually.

### 3. Mono / Data — JetBrains Mono

| | |
|---|---|
| Used for | Eyebrows/labels above headings, breadcrumbs, CTA button text, stat labels, FAQ category tags, footer fine print |
| Weights loaded | 400 (Regular), 500 (Medium) |
| Tailwind class | `font-mono` |
| CSS variable | `--font-mono` |
| Fallback stack | `JetBrains Mono, monospace` |
| Source | Google Fonts, loaded via `next/font/google` |

**Why this face:** this is the single most important typographic decision in the brand system. The mono
face is used everywhere a real engineering drawing would use stamped, monospaced text — part numbers,
tolerances, reference callouts. Every small uppercase label across the site (eyebrows, breadcrumbs,
button text) uses this face specifically to reinforce "measured/engineered," never the display or body
face for these elements.

---

## Type Scale (Headings)

These are custom-defined fluid type tokens using CSS `clamp()`, meaning they scale smoothly between a
mobile minimum and a desktop maximum rather than jumping between fixed breakpoint sizes.

| Token | Tailwind class | Clamp formula | Renders at ~375px mobile | Renders at desktop (≥1083px wide viewport) | Line height | Letter spacing |
|---|---|---|---|---|---|---|
| Display 1 (H1, hero) | `text-display-1` | `clamp(2.75rem, 6vw, 6.5rem)` | 44px | up to 104px | 0.98 | −0.02em |
| Display 2 (H1/H2, page heroes) | `text-display-2` | `clamp(2.25rem, 4.5vw, 4.25rem)` | 36px | up to 68px | 1.02 | −0.02em |
| Display 3 (H2/H3, section heads) | `text-display-3` | `clamp(1.75rem, 3vw, 2.75rem)` | 28px | up to 44px | 1.05 | −0.015em |

*Mobile-rendered sizes above were computed mathematically from the clamp formula at 375px and 320px
viewport widths and confirmed to floor at the minimum rem value (i.e. they do not get smaller than 44px /
36px / 28px respectively on any phone-width screen).*

---

## Letter Spacing Utilities

| Token | Tailwind class | Value | Used for |
|---|---|---|---|
| Widish | `tracking-widish` | 0.06em | Button text, most mono-face UI labels |
| Wider 2 | `tracking-wider2` | 0.16em | Hero eyebrow text, page hero eyebrow text — the widest tracking on the site, reserved for the single most prominent label per page |

---

## Typography Usage Patterns (as actually implemented)

- **Eyebrow / label text** (e.g. "WHAT WE DO", "INDUSTRY"): `font-mono text-xs uppercase tracking-wider2 text-datum-orange`
- **H1**: `font-display text-display-1` or `text-display-2` depending on context, always in the warm white or graphite-950 depending on section background
- **H2 / section heads**: `font-display text-display-3`
- **Body paragraphs**: `font-body` (default — body text doesn't need the class applied explicitly since it's the `<body>` element's base font), `text-steel-600` (light sections) or `text-steel-300`/`text-steel-200` (dark sections)
- **Buttons / nav links**: `font-mono text-xs uppercase tracking-widish`
- **Breadcrumbs**: `font-mono text-xs uppercase tracking-widish text-steel-400`

---

## Font Loading Notes for Other Mediums

- These are Google Fonts, loaded via Next.js's built-in font optimization (`next/font/google`), which
  self-hosts the font files rather than calling Google's CDN at runtime — this is a performance
  decision, not a licensing one. All three fonts (Inter Tight, Inter, JetBrains Mono) are open-source
  and licensed under the **SIL Open Font License**, which permits free use in print, signage, vehicle
  graphics, and any other physical or digital medium without royalty.
- For print/signage work, download the static font files directly from Google Fonts
  (fonts.google.com) using the same family names and weights listed above.
