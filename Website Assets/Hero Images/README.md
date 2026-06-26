# Hero Images — Status: Empty (placeholder graphics used on the live site instead)

## What belongs here

The large banner photo at the top of every interior page (the "page hero" — title + breadcrumb +
large image, distinct from the homepage's animated hero which uses a graphic, not a photo).

## Why this folder is empty

These currently render as the `IndustrialPlaceholder` component (a styled on-brand graphic), not a real
photo. See `Photos/Placeholder Photos/README.md` for the full explanation of why.

## Exact list of hero images needed (9 — hub/utility pages)

These are the page-hero images for pages that aren't tied to a specific service, industry, or project
(those have their own categories below / in their respective folders). Each entry shows the description
already written into the site's code for that image slot:

| Page | Image description (from source code) |
|---|---|
| About | engineering team office reviewing industrial part model |
| Blog index | industrial engineer writing notes workshop |
| Capabilities index | industrial engineering capabilities overview workshop |
| FAQ | industrial engineer answering questions consultation |
| Industries index | industrial sectors mining manufacturing heavy equipment |
| Projects index | industrial engineering project case study |
| Service Areas | map western canada pacific northwest industrial |
| Technology | 3d scanner cad software industrial technology |
| Why Datum | engineering team reviewing industrial cad model |

**Recommended filenames** (matching the convention used elsewhere in this site, e.g.
`hero-about.webp`, `hero-technology.webp`):

```
hero-about.webp
hero-blog.webp
hero-capabilities.webp
hero-faq.webp
hero-industries.webp
hero-projects.webp
hero-service-areas.webp
hero-technology.webp
hero-why-datum.webp
```

## Recommended specs

- **Format:** WebP (with AVIF as an optional secondary export — both are already configured in
  `next.config.js`)
- **Dimensions:** 1920×720px minimum (the live hero banner renders at a 16:6 aspect ratio)
- **File size target:** under 200KB per image after compression, to protect page load performance
- See `Documents/Photography Shot List/` and `Documents/AI Image Prompts/` for sourcing guidance.
