# Fonts — Status: Not bundled (licensing & practical reasons, not a gap)

## What belongs here

Static font files for the three typefaces used across the website: Inter Tight, Inter, and JetBrains
Mono.

## Why font files aren't included directly in this library

All three typefaces are open-source Google Fonts, loaded by the website automatically via Next.js's
built-in font system (`next/font/google`) — the website downloads and self-hosts them at build time,
with no manual file management required for the site itself.

Rather than bundle static copies here (which would go stale if Google ever updates the font files, and
which isn't necessary for web use), this folder documents exactly what's needed so anyone working on
print, signage, or other offline materials can get the current, correct files directly from the source.

## Where to get the actual font files

Download directly from Google Fonts:
- **Inter Tight** — https://fonts.google.com/specimen/Inter+Tight — weights needed: 500, 600, 700
- **Inter** — https://fonts.google.com/specimen/Inter — weights needed: 400, 500, 600
- **JetBrains Mono** — https://fonts.google.com/specimen/JetBrains+Mono — weights needed: 400, 500

All three are licensed under the **SIL Open Font License (OFL)**, which permits free use — including
commercial use, modification, and embedding — in web, print, signage, vehicle graphics, and any other
medium, with no royalty and no attribution requirement on physical signage (attribution is appreciated
but not legally required under OFL for most use cases; check the specific licence text bundled with each
font family for full terms).

See `Documents/Font List/Typography.md` for full usage documentation (which weight is used where, type
scale, letter-spacing tokens) and `Documents/Licensing Notes/` for the licence summary.

## Suggested naming convention if you do save local copies

```
InterTight-Medium.ttf
InterTight-SemiBold.ttf
InterTight-Bold.ttf
Inter-Regular.ttf
Inter-Medium.ttf
Inter-SemiBold.ttf
JetBrainsMono-Regular.ttf
JetBrainsMono-Medium.ttf
```
