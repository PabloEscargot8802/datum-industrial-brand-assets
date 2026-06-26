# Datum Industrial — Component Inventory

All data below was generated directly from the current codebase (prop types, function signatures, and
usage counts via grep) — not written from memory.

---

## Layout Components

### Header
- **Location:** `src/components/layout/Header.tsx`
- **Purpose:** Site-wide navigation — desktop mega-menu, mobile accordion menu, phone number, Request
  Quote CTA. Renders on every page via the root layout.
- **Props:** none (self-contained; reads navigation structure from `src/data/site.ts`)
- **Used on:** every page (1 usage site — the root layout — but renders site-wide)

### Footer
- **Location:** `src/components/layout/Footer.tsx`
- **Purpose:** Site-wide footer — company info, full sitemap-style link columns (Capabilities,
  Industries, Company), legal links.
- **Props:** none (reads from `src/data/site.ts` and `src/data/industries`)
- **Used on:** every page (via root layout)

---

## Page Templates

### ServiceTemplate
- **Location:** `src/components/templates/ServiceTemplate.tsx`
- **Purpose:** Renders a complete service page from a `ServiceContent` data object — hero, intro, process
  steps, capabilities, industries served, FAQ, related services, final CTA.
- **Props:** `{ service: ServiceContent }`
- **Used on:** all 13 service pages (e.g. `/reverse-engineering`, `/3d-scanning`)

### IndustryTemplate
- **Location:** `src/components/templates/IndustryTemplate.tsx`
- **Purpose:** Renders a complete industry page from an `IndustryContent` object — hero, intro,
  challenges, how-we-help, applications, related capabilities, related industries, FAQ, final CTA.
- **Props:** `{ industry: IndustryContent }`
- **Used on:** all 13 industry pages (e.g. `/mining`, `/heavy-equipment`)

### CrossTemplate
- **Location:** `src/components/templates/CrossTemplate.tsx`
- **Purpose:** Renders a service × industry combination page, synthesizing content from both source
  objects rather than duplicating either page's full content.
- **Props:** `{ service: ServiceContent; industry: IndustryContent }`
- **Used on:** all 70 cross-pages (e.g. `/mining/reverse-engineering`)

---

## Section Components

| Component | Location | Purpose | Props |
|---|---|---|---|
| `Hero` | `sections/Hero.tsx` | Homepage hero with the animated scan-to-solid SVG | none |
| `PageHero` | `sections/PageHero.tsx` | Interior page banner (breadcrumb + eyebrow + H1 + subhead + image) | `eyebrow: string; h1: string; subhead: string; breadcrumbs: Crumb[]; imageQuery: string` |
| `ServicesOverview` | `sections/ServicesOverview.tsx` | Homepage's "What We Do" services grid | none |
| `IndustriesOverview` | `sections/IndustriesOverview.tsx` | Homepage's industries grid | none |
| `ProcessSection` | `sections/ProcessSection.tsx` | "Scan → Reverse Engineer → Design → Fabricate" process steps | none |
| `FeaturedProjects` | `sections/FeaturedProjects.tsx` | Homepage's featured case studies | none |
| `WhyDatumSection` | `sections/WhyDatumSection.tsx` | Differentiators + testimonials | none |
| `FAQSection` | `sections/FAQSection.tsx` | Homepage FAQ wrapper around `FAQAccordion` | none |
| `FinalCTA` | `sections/FinalCTA.tsx` | Reusable closing call-to-action, used across most pages | `heading?: string; body?: string` (both have sensible defaults) |
| `QuoteForm` | `sections/QuoteForm.tsx` | The site's one real form — quote request with file upload UI, validation, and error state | none (self-contained, client component) |

---

## UI Primitives

| Component | Location | Purpose | Props | Used in (files) |
|---|---|---|---|---|
| `Button` | `ui/Button.tsx` | Styled link button, 3 visual variants | `href: string; children: ReactNode; variant?: "primary" \| "secondary" \| "ghost"; className?: string; showArrow?: boolean` | 4 |
| `Tag` | `ui/Tag.tsx` | Small uppercase pill — clickable (renders as Link) or static (renders as span); light or dark variant | `children: ReactNode; href?: string; dark?: boolean; className?: string` | 2 |
| `IndexCard` | `ui/IndexCard.tsx` | Numbered hover-invert card for index/hub page grids | `href: string; index: number; title: string; description: string; ctaLabel?: string; as?: ElementType` | 4 |
| `RelatedLinkCard` | `ui/RelatedLinkCard.tsx` | Compact "related capability" card, no index number | `href: string; title: string; ctaLabel?: string` | 2 |
| `StatCard` | `ui/StatCard.tsx` | Large value + small mono label, orange accent border | `value: string; label: string; delay?: number; className?: string` | 1 |
| `DatumMark` | `ui/DatumMark.tsx` | The site's one custom icon — engineering datum/target symbol | `className?: string; size?: number` | 16 |
| `DatumLine` | `ui/DatumMark.tsx` (same file) | `DatumMark` + a horizontal rule, used as a section-divider motif | `className?: string` | 1 |
| `Breadcrumbs` | `ui/Breadcrumbs.tsx` | Breadcrumb trail with BreadcrumbList JSON-LD schema built in | `items: Crumb[]` (where `Crumb = { name: string; href: string }`) | 6 |
| `FAQAccordion` | `ui/FAQAccordion.tsx` | Expand/collapse FAQ list with FAQPage JSON-LD schema built in | `faqs: FAQItem[]` | 6 |
| `IndustrialPlaceholder` | `ui/IndustrialPlaceholder.tsx` | On-brand placeholder graphic standing in for real photography | `label: string; alt: string; className?: string; aspect?: string` | 7 |
| `Reveal` | `ui/Reveal.tsx` | Scroll-triggered fade-up animation wrapper, respects `prefers-reduced-motion` | `children: ReactNode; delay?: number; className?: string` | 24 |
| `Container` | `ui/Layout.tsx` | Max-width content wrapper with responsive padding | `children: ReactNode; className?: string` | many (layout primitive) |
| `Section` | `ui/Layout.tsx` | Light/dark section wrapper with consistent vertical padding | `children: ReactNode; className?: string; id?: string; dark?: boolean` | many (layout primitive) |
| `Eyebrow` | `ui/Layout.tsx` | The small uppercase orange label above section headings | `children: ReactNode; className?: string` | many (layout primitive) |

*Note on "Container", "Section", and "Eyebrow" usage counts: these three are used so pervasively (nearly
every page and section uses at least one) that an exact file count is less useful than understanding
they are the basic structural building blocks of every page — see `Documents/Project Architecture/` for
how they fit into the overall page structure.*

---

## How to Use This Inventory

If modifying any component listed above, check the "used in" count first — a change to a
widely-used primitive like `Reveal` (24 files) or `DatumMark` (16 files) ripples across most of the
site, while a change to `StatCard` (1 file) is comfortably isolated. This is the same impact-assessment
discipline required by the project's standing Change Approval Workflow.
