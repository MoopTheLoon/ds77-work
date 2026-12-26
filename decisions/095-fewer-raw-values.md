# 095 — Fewer raw values in Foundations

**26 Dec 2026, decided by Augustin** (Foundations review, 17:29: "ok" to the five points).

## Decided
1. **Scrim and shadows are links.** `background/scrim`, `shadow/ambient`, `shadow/key` = `color/neutral/…/96` + `opacity/12 · 24 · 28 · 40 · 60`. Same look. The odd decimals (12.16 %) are gone: they came from opacities stored in 255 steps.
2. **Link or raw.** A value that comes from a scale is linked. A one-of-a-kind value stays raw: breakpoints, number of columns, max width, dialog widths, calculated letter spacing.
3. **Line height 56** (`type/display/md`, `type/display/sm`) linked to `size/56`.
4. **Letter spacing of headings = 0** (it was −0.18 and −0.08 px). Display and numeral keep the formula of 006, not rounded: it is a calculation. The three heading tokens stay, so nothing breaks.
5. **Illustration colours stay as they are:** red, blue, green at 40; amber 30 (dull and brown at 40), violet 50 (too close to blue at 40).

## Rejected
- Breakpoints on `size/*`: that scale is for spacing and components and stops at 128.
- All five illustration colours at 40: one rule, but amber turns brown. Picture: `/mnt/project-files/foundations-review/illustration-colours.png`.

## To know
- Amber 30 is 2.3:1 on white: decoration only, never the only carrier of a meaning.
- Figma can link a colour and its opacity separately. A script writes it as `{color: alias, opacity: alias}`.
- In the export: `@colour|@opacity`. The CSS gets the final colour, because a DTCG reference can't carry an opacity.

## Built
Foundations v0.9 (published 26 Dec), `ds77` PR #120 (merged).
