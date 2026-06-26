# Brand Evolution Roadmap

This document identifies brand assets that exist today only as functional code-based stand-ins, and
recommends what should eventually be professionally developed to replace them — sequenced by what
matters most as the company grows toward the goal stated in its standing project brief: becoming the
leading industrial reverse engineering company in Western Canada.

---

## Current State Summary

The website has a complete, consistent **design system** (colour, type, spacing, component patterns —
all documented in `Brand/Brand Guide/`), but is missing the assets a growing company typically needs
once it operates beyond its website: a finished logo, real photography, and physical/print collateral.

This is a normal, expected state for a company at this stage — it is not a sign anything was done
incorrectly. The roadmap below exists to make the next steps deliberate rather than reactive.

---

## Priority 1 — Foundational (do before any physical/printed use of the brand)

### 1. Final Vector Logo
**Current state:** No logo exists. The header/footer use plain text ("DATUM INDUSTRIAL") next to the
`DatumMark` icon — a functional code-based treatment, not an exported, designed logo.
**Why this is highest priority:** every other physical brand application (signage, vehicles, business
cards, trade show graphics) depends on having a finished logo first. Building any of those before the
logo exists risks having to redo them once a real logo is developed.
**Recommendation:** commission a logo designer to develop a combination mark, likely building on or
evolving the existing `DatumMark` icon (see `Documents/Logo Development/Logo-Development-Notes.md` for
a full assessment of that icon's strengths and limitations as a starting point).

### 2. Brand Icon (evolved from DatumMark)
**Current state:** `DatumMark` — a simple, geometric engineering datum/target symbol — already exists
and is used consistently (16 files, always in the brand's orange accent colour). It works well as a
small UI icon and favicon.
**Why this matters:** before commissioning a new icon from scratch, evaluate whether `DatumMark` itself
can be refined and elevated into the permanent brand icon, since it's conceptually strong (a real
engineering/surveying reference symbol, directly tied to the company name "Datum") and already has
brand recognition built into the live site.
**Recommendation:** bring `DatumMark` to the logo designer as a candidate starting point, not as a
disposable placeholder.

---

## Priority 2 — High customer-facing impact

### 3. Photography — Shop, Equipment, and Process
**Current state:** zero real photographs exist anywhere in the codebase. 51 distinct spots across the
site currently show a styled placeholder graphic instead of a photo.
**Why this matters:** for a company whose entire pitch is "we solve real industrial problems," real
photography of the actual shop, scanning equipment, and process is one of the highest-trust-building
assets available — arguably more persuasive than any copywriting on the site.
**Recommendation:** see `Documents/Photography Shot List/Photography-Shot-List.md` for a complete,
prioritized shot list built directly from the site's actual image needs.

### 4. Team Photos
**Current state:** none exist; no team member is currently named or pictured anywhere on the site.
**Why this matters:** industrial buyers making a high-trust decision (often a six-figure or
mission-critical equipment repair) want to know who they're dealing with. A "Meet the Team" presence
is a common, high-impact addition for exactly this kind of B2B trust-building.
**Recommendation:** pair with Priority 2's photography pass — team photos are typically scheduled
alongside shop/equipment photography in a single session.

### 5. Equipment Photos
**Current state:** covered within the broader photography gap above; called out separately here
because scanning equipment specifically is the company's primary differentiator and deserves dedicated,
deliberate photographic attention (not just an incidental shot while photographing the shop generally).
**Recommendation:** see the "Scanner" and "Measuring" sections of the Photography Shot List.

---

## Priority 3 — Growth and market-presence assets

### 6. Vehicle Graphics
**Current state:** none exist.
**Depends on:** Priority 1 (final logo) being complete first — do not wrap a vehicle using the current
placeholder text+icon treatment.
**Recommendation:** once the logo exists, a vehicle wrap or decal package becomes a strong, low-cost
ongoing marketing asset (mobile advertising) appropriate for a company doing on-site scanning work
across Western Canada.

### 7. Trade Show Graphics
**Current state:** none exist.
**Depends on:** Priority 1 (logo) and ideally Priority 2 (photography) — trade show graphics typically
combine both.
**Recommendation:** prioritize this once the company is actively pursuing trade shows as a customer
acquisition channel; not urgent before then.

### 8. Social Media Templates
**Current state:** none exist. The website has no current social media presence documented in its
codebase (`src/data/site.ts` includes a LinkedIn URL placeholder but no confirmed active account).
**Recommendation:** a small set of templated graphics (case study announcement, blog post share card,
quote/testimonial card) using the established colour and type system would let whoever manages social
media post consistently without needing design support for every post. Reasonable to build internally
using the existing Brand Guide rather than commissioning a designer for this specific item.

### 9. Presentation Templates
**Current state:** none exist.
**Recommendation:** a PowerPoint/Keynote template using the established colour palette and typography
would support sales presentations and any future investor or partner conversations. Lower priority than
items 1–7 unless an active sales or fundraising motion makes this urgent sooner.

---

## Suggested Sequencing Summary

```
Now:          Use this asset library as-is for digital/web purposes.
Next (1-2):   Commission the logo. Evaluate DatumMark as a starting candidate.
Then (3-5):   Schedule a photography session — shop, equipment, team, process.
Later (6-9):  Vehicle graphics, trade show materials, social templates, presentation deck —
              roughly in that order, adjusted based on which customer-acquisition channel
              the business is actually pursuing first.
```

This roadmap should be revisited and re-prioritized as the business's actual growth channels become
clearer — the order above is a reasonable default, not a fixed plan.
