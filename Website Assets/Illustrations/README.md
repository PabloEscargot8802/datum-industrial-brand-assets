# Illustrations — Status: One real asset extracted

## What's in this folder

`scan-to-solid-motif.svg` — a static export of the website's signature illustration: a point-cloud scan
resolving into clean engineering line work, used in the homepage hero. This visualizes the core
"Scan → Reverse Engineer → Design → Fabricate" process the entire brand is built around.

## Important note on this export

On the live website, this graphic is **animated** (built with Framer Motion): a sparse point cloud fades
out first, then a white outline draws itself stroke-by-stroke, then an orange highlighted edge and a
small orange origin point appear last, with a caption ("POINT CLOUD → SURFACE → MODEL") fading in at the
end.

The SVG in this folder is a static snapshot of the **fully resolved end-state** of that animation — the
single frame most useful as a standalone brand asset (for print, presentations, or anywhere animation
isn't possible). It is not the only possible export; if a different frame, or the point-cloud stage
specifically, is needed for some other use, the full animation source is in
`src/components/sections/Hero.tsx` in the website codebase and can be re-exported at any stage.

## Recommended use

This is the single most distinctive visual asset Datum Industrial has, separate from the `DatumMark`
icon and any future logo. Consider using it on business cards, in presentation decks, on trade show
graphics, or anywhere the brand needs a visual that communicates "we turn scan data into real,
manufacturable parts" at a glance.
