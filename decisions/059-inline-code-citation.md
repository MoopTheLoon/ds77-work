# 059 — Inline Code and Citation

**Approved:** 22 Dec 2026 by Augustin (17:40–18:18). Built in Components (PR #83). Replaces 058. Amends 109 (Inline Code) and 110 (Citation).

## Decided
**Inline Code**
- Same size as the text around it, in headings too.
- Box as tall as the font, no padding above or below. 4 on the sides at every size.
- Radius xs (2); radius sm (4) in headings (24 and up).
- Never changes the line height.
- Font: GT Flexa Mono (006).

**Citation**

| | Text / box | Notes |
|---|---|---|
| Number | 12 / 16 everywhere | tabular figures, one digit = square, 2 px after its word, never wraps away from it |
| Source | 14 / 20, icon 16 | icon + name |
| Source in 12/16 text | 12 / 16, icon 12 | never bigger than the text around it |

- Same box as Inline Code: neutral subtle fill, radius xs, 4 on the sides.
- Hovered = 8% state layer; Focused = 2 px ring.

## In Figma
- Inline Code has one variant per text style: Text = Body XS / SM / MD / LG, Heading SM / MD / LG. In code there is no such prop.
- Citation: Style Number / Source, Size Medium / Small (Small = in 12/16 text; the number looks the same in both).

## Why
- Primer Brand sizes code from the text (1em − 1 px), with 4 on the sides and radius 2, 4 in headings. We keep the full size: every size is already a token.
- Code is part of the sentence, so it matches the words. A citation number is a marker, so it stays quiet. A source is a name to read, so it's one step up.
- Full benchmark: `research/small-markers-benchmark.md`.

## Rejected
- 058: box = line height − 4, code one step smaller. Too strict, and no answer for headings.
- A taller line in headings to keep boxes apart: one more rule for a rare case.
- Geist Mono.
- Citation following the text size; one size (12) for number and source.

## Known, accepted
- Headings with code on two lines in a row: the boxes can touch or overlap by a few pixels.
- 14/20 text: the source box fills the line, so it can touch a box right above or below.
- Figma can't show tabular figures. Claude can't load GT Flexa Mono there: the code layers are Geist Mono until Augustin sets them to `type/family/mono`.
- Devices without GT Flexa Mono show their own mono font until the web font (licence) is added.
