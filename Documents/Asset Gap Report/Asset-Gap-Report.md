# Datum Industrial — Asset Gap Report

A single consolidated summary of what exists, what's missing, and what to do about it — intended as the
starting roadmap for building out the complete Datum Industrial brand library. Every line below is
backed by the detailed documentation elsewhere in this library; this report exists to give a fast,
honest overview without needing to read every individual document first.

---

## Existing Assets

| Asset | Status | Detail |
|---|---|---|
| Colour system | ✅ Complete | 10 colours, fully documented with hex/RGB/HSL and verified real-codebase usage. See `Documents/Colour Codes/` |
| Typography system | ✅ Complete | 3 typefaces, all weights/sizes documented, all licences verified (SIL OFL 1.1, free commercial use). See `Documents/Font List/` |
| Brand icon (`DatumMark`) | ✅ Exists, exported | Original work, consistently used (16 files, always brand orange). Exported as SVG + PNG in 3 colours × 5 sizes. See `Brand/Icons/` |
| Favicon | ✅ Exists, exported | Live production favicon copied and rasterized to PNG at standard sizes. See `Brand/Favicons/` |
| App icons (Apple Touch, Android) | ✅ Exists, exported | Generated at all standard sizes with correct background treatment. See `Brand/App Icons/` |
| Decorative grid pattern | ✅ Exists, exported | The site's background texture, extracted as tileable SVG. See `Website Assets/Decorative Graphics/` |
| Signature illustration ("scan-to-solid") | ✅ Exists, exported | Static export of the homepage's animated hero graphic. See `Website Assets/Illustrations/` |
| Component library | ✅ Complete documentation | Every reusable UI component catalogued with props and usage counts. See `Documents/Component Inventory/` |
| Site architecture | ✅ Complete documentation | Folder structure, data architecture, routing, SEO system all documented. See `Documents/Project Architecture/` |
| Image needs | ✅ Fully catalogued | All 51 image slots identified with exact descriptions, organized by category. See `Documents/Image Usage/` |
| Licensing status | ✅ Fully verified | All third-party assets (fonts, icon library) checked against authoritative sources, not assumed. See `Documents/Licensing Notes/` |

---

## Missing Assets

| Asset | Status | Business Impact if Left Unaddressed |
|---|---|---|
| **Finished logo** (any format) | ❌ Does not exist | **High.** Every other physical brand application — signage, vehicles, business cards, trade show graphics — depends on this existing first. The current text+icon treatment is a code-based placeholder, not a designed mark, and would look unfinished or unprofessional reproduced at large scale or in physical media. |
| **Real photography** (51 identified slots, 0 filled) | ❌ Does not exist | **High.** For a company whose core pitch is "we solve real industrial problems," the complete absence of real photographs of the shop, equipment, and process is a meaningful credibility gap relative to competitors who do show real work. |
| **Team photos / "Meet the Team" presence** | ❌ Does not exist | **Medium-High.** Industrial B2B buyers making a high-trust decision often want to know who they're dealing with; this is a common, low-cost addition with outsized trust impact. |
| **Vehicle graphics** | ❌ Does not exist | **Medium.** Lower urgency until the logo exists (don't wrap a vehicle with a placeholder mark), but a real opportunity once available — mobile advertising for a company doing on-site work across a wide service area. |
| **Trade show graphics** | ❌ Does not exist | **Low-Medium.** Only urgent if trade shows are an active customer-acquisition channel; otherwise can wait. |
| **Social media templates** | ❌ Does not exist | **Low-Medium.** No active social presence currently confirmed beyond a LinkedIn URL placeholder in site config; low cost to build once needed. |
| **Presentation templates** | ❌ Does not exist | **Low**, unless an active sales or fundraising motion makes this more urgent. |
| **True multi-resolution `.ico` favicon** | ❌ Not produced (tooling limitation, not a real gap) | **Negligible.** The live site doesn't need one; only matters for legacy tools that specifically require `.ico` over `.svg`/`.png`. |
| **Lucide icon SVG source files as standalone exports** | ❌ Not extracted (the npm package wasn't installed in the build environment) | **Negligible.** All 14 icons in use are documented by name; anyone can download the identical source files free from lucide.dev in minutes. |

---

## Recommended Priority Order

1. **Logo development** — blocks everything else physical/permanent. See `Documents/Logo Development/` and `Documents/Brand Evolution/Brand-Evolution-Roadmap.md` for a full assessment of `DatumMark` as a starting candidate.
2. **Photography session** — shop, equipment (especially the 3D scanner — the company's core differentiator), process, and team. See `Documents/Photography Shot List/` for a complete, ready-to-use checklist. Note the cost-saving finding in `Documents/Image Usage/`: the 13 industry images alone also serve as the base imagery for the 70 service × industry cross-pages, so **13 well-chosen industry photographs cover 83 page-level image needs** (13 industry pages + 70 cross-pages) without requiring separate photography for every combination.
3. **Interim AI-generated imagery**, if real photography can't happen immediately — see `Documents/AI Image Prompts/` for a ready-to-use prompt for every identified image need, with the explicit understanding (see `Documents/Brand Evolution/`) that this is a stopgap, not a permanent solution.
4. **Vehicle graphics, trade show materials, social templates, presentation deck** — roughly in that order, but genuinely dependent on which customer-acquisition channel the business prioritizes; reorder freely based on actual go-to-market plans.

---

## Estimated Business Impact Summary

The single highest-leverage gap is the **combination of no logo and no photography** — together, these
mean Datum Industrial's actual physical and visual presence (anything beyond the website itself) cannot
yet be built without either using temporary placeholders or waiting. Closing just these two gaps unlocks
nearly everything else on this list: vehicle graphics, trade show presence, a stronger About/Team page,
and more persuasive case studies all become possible once they exist.

Everything else on this list is real but lower-urgency, and several items (social templates,
presentation deck) are inexpensive enough to build internally using the already-complete colour and
typography system once the team has bandwidth, without needing to wait on the higher-priority items
first.

---

## How to Use This Report

Treat this as a living checklist, not a one-time document. As each gap closes (logo finalized,
photography session completed, etc.), update the relevant detailed document (Logo Development Notes,
Image Usage Inventory) and revisit this summary to confirm the priority ordering still makes sense — the
order here reflects what's known today, not a fixed plan.
