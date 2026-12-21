# 012 — Icons, focus, opacity, layers (+ accessibility page)

**Status: APPROVED 6 Dec 2026 → `decisions/011-icons-focus-opacity-layers.md`.** Augustin (6 Dec): icon weight thinner than 400 (300 or 200), outlined; focus 2 px / 2 px; layers with common values; write an accessibility page; no writing / tone page.

## Icons (Material Symbols, sizes from 007)
- **Style:** outlined. Filled (`FILL 1`) only for a selected or active state.
- **Weight:** 300 by default. A brand value, like text weights (006): a brand can pick 200–400.
  - 200 looks very thin at 16 and 20 px; icons that carry meaning need 3:1 contrast (1.4.11), and thin strokes read lighter. 300 is the safer default; 200 only for large sizes or decorative use.
- **Grade:** a fine thickness adjustment, not the optical size. 0 in light mode, −25 in dark mode (light icons on dark backgrounds look bolder; −25 compensates). Optical size follows the icon size (20–48; 12 and 16 use 20).
- **Axes range (Material Symbols):** weight 100–700, grade −25 to 200, optical size 20–48.

## Focus
- `focus/width` 2 px, `focus/offset` 2 px, `color/border/focus` 60 (light) / 40 (dark) (005).
- Ring radius = element radius + offset (008).
- Meets WCAG 2.4.13 (AAA): area of at least a 2 px perimeter, 3:1 between focused and unfocused states.

## Opacity
- Primitives `opacity/<%>` (003).
- Semantic: `opacity/state/hovered` 8 · `opacity/state/pressed` 10 (005, R12) · `opacity/scrim` 40 (light) / 60 (dark) (004).
- Never used for disabled (own colours, 003).

## Layers (code only, `layer/*`)
| Token | Value | For |
|---|---|---|
| base | 0 | page content |
| sticky | 100 | sticky headers, nav |
| dropdown | 200 | menus, popovers, selects |
| scrim | 300 | dimmed background |
| modal | 400 | dialogs, sheets, drawers |
| toast | 500 | notifications |
| tooltip | 600 | tooltips (always on top) |

Steps of 100 leave room between layers.

## Accessibility page (docs, no tokens)
Contrast rules (text AAA, the rest AA; grade gaps 40 / 50 / 70), touch area 44, focus ring, reduced motion, colour never alone (icon or text too), and the checks run on every build (AA / AAA reported per pair).

## Questions
1. Icon weight 300 (brand value, 200–400)?
2. Grade −25 in dark mode?
3. Layers OK?
