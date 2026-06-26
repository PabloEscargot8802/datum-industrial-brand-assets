# Licensing Notes

A summary of every third-party asset (fonts, icon library) used in the Datum Industrial brand system,
with licence terms verified via web search against primary/authoritative sources rather than assumed.
**This is general guidance, not legal advice** — consult a lawyer before any high-stakes commercial use
if there's genuine doubt.

---

## Fonts

### Inter Tight
- **Licence:** SIL Open Font License, Version 1.1 (OFL 1.1)
- **Copyright holder:** The Inter Project Authors
- **Verified via:** Google Fonts listing, official GitHub repository (rsms/inter), Font Squirrel licence page
- **Commercial use:** explicitly permitted, free of charge
- **Attribution:** not legally required for embedding in a website, app, or printed material; required
  only if redistributing the font *software itself* as a standalone product (not applicable to Datum
  Industrial's use)
- **Modification:** permitted, but modified/derivative versions must remain under OFL and use a
  different font name (not relevant unless someone plans to edit the font files themselves)

### Inter
- **Licence:** SIL Open Font License, Version 1.1 (OFL 1.1)
- **Copyright holder:** The Inter Project Authors
- **Same terms as Inter Tight above** — same project, same licence.

### JetBrains Mono
- **Licence:** SIL Open Font License, Version 1.1 (OFL 1.1)
- **Copyright holder:** JetBrains s.r.o. / The JetBrains Mono Project Authors
- **Verified via:** official JetBrains font page, official GitHub repository (JetBrains/JetBrainsMono)
- **Commercial use:** explicitly permitted, free of charge. JetBrains' own site states: *"can be used
  free of charge, for both commercial and non-commercial purposes. You do not need to give credit to
  JetBrains, although we will appreciate it very much if you do."*
- **Attribution:** appreciated, not required

**Practical takeaway for all three fonts:** Datum Industrial can use Inter Tight, Inter, and JetBrains
Mono across the website, print materials, signage, vehicle graphics, and any other medium without
royalty, without attribution, and without needing to contact the font creators — provided the font
files themselves are obtained from an official source (Google Fonts, the official GitHub repos, or
Adobe Fonts) and not modified and redistributed as a standalone product.

---

## Icon Library

### Lucide (`lucide-react`)
- **Licence:** ISC License (not MIT — this was corrected during the development of this asset library
  after initial documentation incorrectly stated MIT; ISC and MIT are both short, permissive licences
  with very similar practical effect, but they are not the same named licence)
- **Copyright holders:** Lucide Contributors (2022–present); portions inherited from the Feather Icons
  project, copyright Cole Bemis (2013–2022), under MIT
- **Verified via:** the official Lucide licence page (lucide.dev/license) and the project's GitHub
  repository
- **Commercial use:** explicitly permitted, free of charge
- **Attribution:** not required in the UI for ISC or MIT licensed material; the licence text itself
  must be preserved somewhere in the project's source code (already satisfied — the `lucide-react`
  package, when properly installed via npm, includes its own licence file)
- **14 icons currently in use:** AlertTriangle, ArrowRight, ArrowUpRight, Check, ChevronDown,
  ChevronRight, Loader2, Mail, MapPin, Menu, Phone, Plus, UploadCloud, X — see
  `Documents/Component Inventory/` for where each is used

---

## Datum Industrial's Own Assets

- **`DatumMark` icon** — original work, created specifically for this website. Datum Industrial (or
  whoever holds the IP for this project) owns this outright; no third-party licence applies.
- **The "scan-to-solid" illustration** — original work, same as above.
- **All written copy, page structure, and the colour/typography system itself** — original work.

These do not require any licence documentation for Datum Industrial's own use, but **should be
protected** going forward — see `Documents/Copyright Notes/` for recommendations on formalizing
ownership, especially once a professional logo is commissioned from an outside designer (that
engagement should include an explicit, written IP transfer/assignment clause).

---

## What This Means in Practice

| Use case | Cleared? |
|---|---|
| Using the current fonts on the live website | Yes — already compliant |
| Using the current fonts in print, signage, vehicle graphics | Yes |
| Using Lucide icons anywhere the website already uses them | Yes |
| Extracting individual Lucide icon SVGs for use outside the website (e.g. in a printed document) | Yes — download directly from lucide.dev, same licence applies |
| Modifying `DatumMark` or developing it into a logo | Yes — it's an original asset, no third-party restriction |
| Using any AI-generated images from the Prompt Library | Depends on the specific AI tool's own terms of service — review the chosen tool's commercial-use and ownership policy before relying on generated images commercially; this varies by provider and is outside the scope of what this document can verify |
