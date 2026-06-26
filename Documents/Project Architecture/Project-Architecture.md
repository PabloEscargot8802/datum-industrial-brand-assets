# Datum Industrial — Project Architecture

**Purpose of this document:** a fast-orientation guide for any developer picking up this codebase for
the first time. Everything below was generated directly from the current state of the repository, not
from memory or assumption — file counts and structures are accurate as of this audit.

**Stack:** Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS · Framer Motion

---

## 1. Folder Structure

```
src/
├── app/                      Routes (Next.js App Router — folder = URL path)
│   ├── layout.tsx            Root layout: fonts, global metadata, Header/Footer wrapper
│   ├── page.tsx               Homepage
│   ├── error.tsx               Error boundary (catches runtime errors within the layout)
│   ├── global-error.tsx        Error boundary for failures in the root layout itself
│   ├── not-found.tsx           Custom 404 page
│   ├── loading.tsx             Global loading state (route transitions)
│   ├── sitemap.ts              Dynamic sitemap.xml generator
│   ├── robots.ts               Dynamic robots.txt generator
│   ├── manifest.ts             PWA manifest.json generator
│   ├── opengraph-image.tsx     Code-generated default OG share image (no photo required)
│   ├── globals.css             Tailwind directives + global CSS (focus states, scrollbar, etc.)
│   │
│   ├── [13 service slugs]/page.tsx        e.g. reverse-engineering/, 3d-scanning/, cad-design/...
│   ├── [13 industry slugs]/page.tsx       e.g. mining/, heavy-equipment/, rail/...
│   ├── [13 industry slugs]/[service]/page.tsx   Cross-pages, e.g. mining/[service]/
│   │
│   ├── capabilities/page.tsx   Services index/hub
│   ├── industries/page.tsx     Industries index/hub
│   ├── projects/               Index + [slug] dynamic case study pages
│   ├── blog/                   Index + [slug] posts + category/[category] taxonomy pages
│   ├── about/, technology/, why-datum/, contact/, faq/, service-areas/
│   └── privacy-policy/, terms-of-service/
│
├── components/
│   ├── layout/                Header.tsx, Footer.tsx — used on every page via root layout
│   ├── sections/              Larger composed sections (Hero, FAQSection, ProcessSection, etc.)
│   ├── templates/              Page-type templates: ServiceTemplate, IndustryTemplate, CrossTemplate
│   └── ui/                     Small reusable primitives: Button, Tag, Card-style components, etc.
│
├── data/                      All site content as typed data — see Section 3
│   ├── services/               One file per service (13) + index.ts aggregator
│   ├── industries/             One file per industry (13, some grouped) + index.ts aggregator
│   ├── site.ts                  Centralized company info, nav structure, process steps
│   ├── types.ts                  Shared TypeScript types (ServiceContent, IndustryContent, etc.)
│   ├── projects.ts, blog.ts, testimonials.ts, cross-pages.ts
│
└── lib/
    └── seo.ts                  Metadata builder, JSON-LD schema generators
```

**Route count:** 39 static page files + 16 dynamic route template files (which expand into roughly 95
additional URLs at build time: 70 cross-pages, 9 blog posts, 9 blog categories, 7 project case studies).
**Total live URLs: approximately 135.**

---

## 2. Shared Components

| Component | Location | Used by |
|---|---|---|
| `Header` | `components/layout/Header.tsx` | Every page (via root layout) |
| `Footer` | `components/layout/Footer.tsx` | Every page (via root layout) |
| `ServiceTemplate` | `components/templates/ServiceTemplate.tsx` | All 13 service pages |
| `IndustryTemplate` | `components/templates/IndustryTemplate.tsx` | All 13 industry pages |
| `CrossTemplate` | `components/templates/CrossTemplate.tsx` | All 70 cross-pages |
| `PageHero` | `components/sections/PageHero.tsx` | Every interior page's banner |
| `FinalCTA` | `components/sections/FinalCTA.tsx` | Most pages' closing call-to-action |
| `FAQAccordion` | `components/ui/FAQAccordion.tsx` | Service/industry FAQ sections, FAQ hub page |
| `Tag`, `IndexCard`, `RelatedLinkCard`, `StatCard` | `components/ui/` | Cross-link pills, index grids, related-content cards, project stats — see `Documents/Component Inventory/` for full detail |

See `Documents/Component Inventory/Component-Inventory.md` for the complete list with props and exact
usage locations.

---

## 3. Data Architecture

This is the most important pattern in the codebase to understand: **almost nothing is hardcoded into a
page file.** Instead, content lives in typed data objects under `src/data/`, and a small number of
templates render whatever data object they're given.

```
ServiceContent (type, in data/types.ts)
  → one object per service in data/services/*.ts
  → aggregated into ALL_SERVICES in data/services/index.ts
  → rendered by components/templates/ServiceTemplate.tsx
  → one ~15-line page.tsx per service imports the object and passes it to the template

IndustryContent → same pattern, data/industries/*.ts → IndustryTemplate.tsx
{ ServiceContent, IndustryContent } pair → data/cross-pages.ts (derives valid combinations) → CrossTemplate.tsx
ProjectContent → data/projects.ts → projects/[slug]/page.tsx
BlogPost → data/blog.ts → blog/[slug]/page.tsx and blog/category/[category]/page.tsx
```

**Why this matters for future development:** adding a new blog post or case study means adding one
object to a data file — no new route file, no template change. Adding a new service or industry means
one new data file plus one ~15-line route file that already follows an established pattern. This is
also why the site can scale toward 150+ pages without restructuring, per the original project brief.

**Cross-page generation specifically:** `data/cross-pages.ts` does NOT generate a full cartesian product
of every service against every industry (13 × 13 = 169 possible combinations). It only generates a page
where a service's own `industriesServed` array already declares that industry relevant — currently 70
pages. This was a deliberate choice to avoid thin, near-duplicate SEO content.

---

## 4. Configuration Files

| File | Purpose |
|---|---|
| `src/data/site.ts` | **The single source of truth for company info** — name, tagline, phone, email, address, social links, main navigation structure, and the 4-step process copy. Any page needing company info imports from here; nothing is hardcoded elsewhere. |
| `tailwind.config.js` | All design tokens: colours, font families, custom type scale, letter-spacing, animations, the grid background pattern. |
| `next.config.js` | Image optimization settings, security headers, one redirect rule. |
| `tsconfig.json` | TypeScript config, including the `@/*` import alias pointing to `src/*`. |

---

## 5. Reusable Utilities

| File | Purpose |
|---|---|
| `src/lib/seo.ts` | `buildMetadata()` — the single function every page calls to generate its title/description/Open Graph/Twitter metadata, with sensible defaults and a fix for a title-template-duplication bug found during development. Also exports JSON-LD schema generators: `organizationSchema`, `serviceSchema`, `faqSchema`, `breadcrumbSchema`, `articleSchema`, `caseStudySchema`. |

---

## 6. Routing Structure

Standard Next.js App Router conventions:
- A folder = a URL segment. `src/app/mining/page.tsx` → `/mining`
- `[service]` = a dynamic segment. `src/app/mining/[service]/page.tsx` → `/mining/reverse-engineering`,
  `/mining/legacy-parts`, etc., with `generateStaticParams()` defining which values are valid
- `[slug]`, `[category]` follow the same pattern for blog posts, project case studies, and blog
  categories

---

## 7. SEO Architecture

- **Per-page metadata:** every `page.tsx` calls `buildMetadata()` from `lib/seo.ts`, which builds title,
  description, canonical URL, Open Graph, and Twitter Card metadata consistently.
- **Title handling:** the root layout sets a `title.template` (`"%s | Datum Industrial"`); every page
  passes a *bare* title with no brand suffix so the template adds the brand name exactly once. (This
  was a real bug found and fixed during development — see project history for detail if investigating
  title-related issues.)
- **Structured data (JSON-LD):** Organization schema site-wide; Service schema on service pages; FAQPage
  schema anywhere an FAQ accordion renders; BreadcrumbList schema via the `Breadcrumbs` component;
  Article schema on blog posts; CreativeWork schema on project case studies.
- **Sitemap & robots:** generated dynamically from the actual data (`ALL_SERVICES`, `ALL_INDUSTRIES`,
  `ALL_PROJECTS`, `BLOG_POSTS`, `getCrossPagePairs()`) rather than hardcoded, so new content is
  automatically included without manually editing the sitemap file.
- **Open Graph image:** generated programmatically via `next/og` (`opengraph-image.tsx`) — no
  photography dependency for social link previews.

---

## 8. What This Architecture Deliberately Avoids

- No CMS — content lives in version-controlled TypeScript data files, which is appropriate for content
  that changes by code deploy, not by a non-technical editor needing daily access. If a future need for
  non-technical content editing arises, that would be a deliberate architectural change, not an oversight.
- No image files committed for content that doesn't exist yet — see `Photos/` and `Website Assets/` in
  this asset library for the honest accounting of what's missing and why.
