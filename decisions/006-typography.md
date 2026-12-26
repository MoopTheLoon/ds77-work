# 006 — Typography

**Amended 22 Dec 2026 (064):** body is no longer 16 everywhere: 14 in apps, 16 on websites with little text, 18 in blog articles; headings stay the same everywhere. `caption` removed (same as `body/xs`).

**Decided:** 6 Dec 2026, Augustin. From draft 007. Page: "DS:77 typography".
**Changes 003:** headings no longer change with the screen; only display (and numeral) do.
**Amended:** 13 Dec 2026 (Augustin, "do all") — letter spacing is now tokens (`type/*/letter-spacing`, px, per breakpoint for display / numeral), linked to the text styles; font stacks with fallbacks in code (decision 026 work).
**Amended:** 26 Dec 2026 (095) — letter spacing of headings is 0; only display and numeral follow the formula.

## Families and weights (Brand layer)
Each brand sets its families and weights. Default brand:

| Role | Family | Weights |
|---|---|---|
| display (display, heading, numeral) | GT Flexa | Medium 500 |
| text (title, body, label, caption) | Geist | regular 400, strong 600 (SemiBold) |
| mono (code) | GT Flexa Mono | regular 400 |

- Weights are brand values (Material: `md.ref.typeface.weight-*`). Another brand may add a medium if its font needs it.
- Title, label and body strong use **strong**. Body, caption use **regular**.

### Fallback fonts (code only, 13 Dec 2026)
Figma only needs the brand font. In code every family is a stack (built by `tokens/scripts/build.mjs`):
1. The brand font.
2. A **size-matched local fallback** when its metrics are known: `Geist Fallback` = Arial adjusted to Geist (ascent 95.94 %, descent 28.16 %, line gap 0, size-adjust 104.76 %, the values Next.js uses). The text doesn't jump when the web font arrives. Add a family to `METRIC_FALLBACKS` when its metrics are known (GT Flexa: not yet).
3. Display falls back to the text font first (GT Flexa → Geist), so headings keep the brand feel.
4. System UI fonts: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans", Helvetica, Arial, sans-serif`, then emoji (`"Apple Color Emoji", "Segoe UI Emoji"`).
5. Mono: brand mono, then `ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace`.

Why: GitHub Primer and GitLab put the system UI fonts after the brand font (GitLab: brand → system → emoji); Next.js and Nuxt (Fontaine) add a metric-adjusted local fallback to stop layout shift. Atlassian's product stack is system fonts only.

## Scale
- **One ratio: 1.2.** Sizes above 16 = 16 × 1.2ⁿ, rounded to 4: 12, 14, 16, 18, 20, 24, 28, 32, 40, 48, 56, 68.
- **Only display and numeral change with the screen,** in two fixed steps (no fluid `clamp`): phones (under 768) use steps 5–7; tablet and wider move one step up (6–8).
- Everything else is the same on every screen. Body 16 everywhere.

| Style | Family | Phones | Tablet and wider | Line height | Weight |
|---|---|---|---|---|---|
| display lg / md / sm | display | 56 / 48 / 40 | 68 / 56 / 48 | 64 / 56 / 48 → 80 / 64 / 56 | display |
| numeral lg / md / sm | display, tabular | same as display | same as display | same as display | display |
| heading lg / md / sm | display | 32 / 28 / 24 | same | 40 / 32 / 28 | display |
| title lg / md / sm | text | 20 / 16 / 14 | same | 28 / 24 / 20 | strong |
| body lg / md / sm (+ strong) | text | 18 / 16 / 14 | same | 28 / 24 / 20 | regular (strong) |
| label lg / md / sm | text | 16 / 14 / 12 | same | 20 / 16 / 16 | strong |
| caption | text | 12 | same | 16 | regular |
| code | mono | 14 | same | 20 | regular |

Line heights on the 4 px grid: display ×1.15, heading ×1.2, title ×1.4, body and code ×1.5, label ×1.25. rem in code.

## Letter spacing
- **Display font:** 0 up to 24 px, then −1.33 % each time the size doubles: tracking = −1.33 × log₂(size ÷ 24) %. Gives −0.30 % (28), −0.55 % (32), −1.33 % (48), −1.63 % (56), −2.00 % (68).
- **Text and mono fonts:** 0.
- The strength (1.33) is a brand value (`.Brand font/tracking-strength`): another display font may need another amount.
- **Tokens (13 Dec 2026):** `type/display · numeral/lg · md · sm/letter-spacing` (Breakpoint collection: phones / tablet and wider) and `type/heading/lg · md · sm/letter-spacing` (Base), linked to the 9 text styles. Values are **px**, because Figma binds letter spacing in px (tested): display / numeral lg −0.91 → −1.36 · md −0.64 → −0.91 · sm −0.39 → −0.64; heading −0.18 / −0.08 / 0. Code: rem. If a brand changes the strength, regenerate the values with the formula.
- Before 13 Dec the text styles held one fixed % (the tablet value), so phones were too tight; the tokens fix that.

## Tabular figures (equal-width digits)
- Off by default in every style except **numeral** (always on).
- Turned on for: tables, amounts and prices in lists, numbered lists (the numbers), numbers that change in place (timers, counters, progress, number fields), chart axes.
- Code (mono) needs nothing: every character already has the same width.
- Tokens: a separate token (`font-numeric/tabular` = `tnum`), not part of the text styles. Code: a `tabular` on/off option on the Text component (CSS `font-variant-numeric: tabular-nums`, SwiftUI `monospacedDigit()`, Compose `fontFeatureSettings = "tnum"`). Figma: decided when the Foundations file is built.

## Accessibility (WCAG 2.2)
- Body 16, smallest size 12. Paragraph line height 1.5, line length ≤ ~70 characters (1.4.8 AAA).
- rem units: text resizes to 200% (1.4.4); styles survive text-spacing overrides (1.4.12).
- No all caps, no justified text. Body never smaller on phones (GOV.UK).

## Why
- **Fixed headings, responsive display:** Carbon fixes product headings and makes only editorial headings responsive; Material keeps one size per style; GOV.UK changes headings between mobile and tablet.
- **One ratio:** the most replicable rule; wide screens move display one step up the same scale instead of a second ratio. 1.2 = Atlassian's ratio; headings 32 / 28 / 24 = Material's headline sizes.
- **Two text weights:** fewest weights; Vercel's Geist system and Carbon use SemiBold for emphasis.
- **Letter spacing:** every system tightens large text (Material −0.44 % at 57, Carbon ≈ −1 % at 60–92, Vercel −6 %, Apple per size). Ours scales with size like Apple's tables; small text stays at 0 (Material's looser small text was too loose for these fonts).
- **Tabular figures:** typography guidance: proportional figures in running text, tabular in columns and changing numbers.

## Rejected
- Inter, GT Flexa for everything (text), Geist Mono / JetBrains Mono (code).
- Ratio 1.25, a second ratio for wide screens, a ratio per breakpoint, fluid `clamp`.
- Headings changing with the screen; numeral sizes separate from display.
- Material letter spacing (too loose for Geist / GT Flexa); medium 500 for Geist.
- Fluid (Augustin's previous system) values: reference only.
- Letter spacing in % tokens (Figma binds px), and one fixed % in the text styles (wrong on phones).

## Licences
- GT Flexa and GT Flexa Mono (Grilli Type): desktop, web (monthly visitors) and app (per developer) licences are separate; each product needs its own. The Brand layer lets a product swap to a free font.
- Geist: SIL Open Font License.
