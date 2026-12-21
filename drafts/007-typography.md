# 007 — Typography

**Status: APPROVED 6 Dec 2026 → `docs/decisions/006-typography.md`.** Kept as history. Page: "DS:77 typography".

## Agreed (5 Dec)
- **Families (Brand layer, default brand):** text = **Geist**; display = **GT Flexa Medium** (display, heading, numeral); mono = **GT Flexa Mono** (code).
- **One ratio: 1.2.** Sizes above 16 = 16 × 1.2ⁿ, rounded to 4: 20, 24, 28, 32, 40, 48, 56, 68 (Atlassian's method).
- **Only display changes with the screen** (changes decision 003, which said display and heading). Phones (under 768): steps 5–7. Tablet and wider: one step up (6–8). Two fixed steps, no fluid `clamp`.
- **Headings are fixed** on every screen: 32 / 28 / 24 (= Material's headline sizes).
- **Title 20 / 16 / 14**: titles of blocks (cards, list items, dialogs). Bold inside text = `body … strong` (003).
- **Numerals:** `numeral` lg / md / sm for big figures (KPIs, prices, timers), display font, **tabular figures** (`tnum`). Tabular figures also on in table and data styles, not in running text.
- **Body 16 on every screen** (GOV.UK: smaller text on small screens hurts people with low vision).

## Scale

| Style | Family | Phones | Tablet and wider | Line height | Weight |
|---|---|---|---|---|---|
| display lg / md / sm | display | 56 / 48 / 40 | 68 / 56 / 48 | ×1.15 | 500 |
| heading lg / md / sm | display | 32 / 28 / 24 | same | ×1.2 → 40 / 32 / 28 | 500 |
| numeral lg / md / sm | display, tabular | 48 / 32 / 24 | same | ×1.15 → 56 / 36 / 28 | 500 |
| title lg / md / sm | text | 20 / 16 / 14 | same | ×1.4 → 28 / 24 / 20 | 600 |
| body lg / md / sm (+ strong) | text | 18 / 16 / 14 | same | ×1.5 → 28 / 24 / 20 | 400 (strong 600) |
| label lg / md / sm | text | 16 / 14 / 12 | same | ×1.25 → 20 / 16 / 16 | 500 |
| caption | text | 12 | same | 16 | 400 |
| code | mono | 14 | same | 20 | 400 |

Line heights rounded to the 4 px grid. rem in code. Smallest size 12.

## Why
- **Fixed headings, responsive display:** Carbon keeps product headings fixed and makes only its editorial (website) headings responsive; Material keeps one size per style; GOV.UK changes heading sizes between mobile and tablet. Product UI needs stable sizes; big display titles need to shrink on phones.
- **One ratio:** the most replicable rule. Wide screens move display one step up the same scale, instead of a second ratio (1.25 would give 48 / 60 / 76).
- **No `clamp`:** Figma modes are fixed steps; fluid sizes (Utopia, Carbon expressive) would differ between design and code.

## Accessibility (WCAG 2.2)
- Body 16, smallest 12. Paragraph line height 1.5, line length ≤ ~70 characters (1.4.8 AAA).
- rem: text resizes to 200% (1.4.4); styles survive text-spacing overrides (1.4.12).
- No all caps, no justified text.

## Licences
- GT Flexa and GT Flexa Mono (Grilli Type): desktop, web (monthly visitors) and app (per developer) licences are separate. Each product needs its own. The Brand layer lets a product swap to a free font.
- Geist: SIL Open Font License.

## Agreed (6 Dec)
- **Weights live in the Brand layer** (Material: `md.ref.typeface.weight-*`). Default brand: display = GT Flexa Medium (500); text = two weights only: regular 400 and strong 600 (Geist SemiBold), used by title, label and body strong. Another brand may define a medium if its font needs it. Another brand sets its own values.
- **Numeral** = display sizes (phones 56 / 48 / 40, tablet and wider 68 / 56 / 48), display font, tabular figures always on.
- **Tabular figures** are off by default everywhere. Used for tables, amounts in lists, numbers that change in place (timers, counters, number fields), chart axes.
- **Token logic for tabular:** a separate token (`font-numeric/tabular` = `tnum`), not part of the text styles. Code: a `tabular` on/off option on the Text component, works with every style (CSS `font-variant-numeric: tabular-nums`, SwiftUI `monospacedDigit()`, Compose `fontFeatureSettings = "tnum"`). Figma: decide when building the file (extra styles or an override).

## Still to decide
1. Letter spacing: calculated (0 up to 24 px, then −1.33 % per doubling, display font only) or Material-like (per style, from Material's px values; tighter only at display lg, looser on small text). Material's values are tuned for Roboto.

## Review of Fluid's type scale (for the record)
Good: body 16 fixed, 4 px grid, sizes aliased to global sizes, all bound to variables. Issues: no ratio (steps +4 / +8 / +16), heading md and lg identical on mobile, body lg at 1.33 line height, display XL / 2XL at 1.0, six display sizes, no label / caption / code / title, letter spacing 0 at 88 px, two modes only, italic stored as a weight.
