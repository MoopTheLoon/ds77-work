# 081 — Floating button

**25 Dec 2026, decided by Augustin.** Also closes "Buttons with a shadow". Built the same day.

**Amended 25 Dec, 19:46: its own component, Floating Button.** First built as an option (`Button / Floating`, `Icon Button / Floating`). In Figma these were already two separate sets, so Augustin: "then we can separate". One set, word on or off (`Show Label`), its own page. It also replaces Bottom Bar Action. Button and Icon Button go back to four emphases.

**Amended 25 Dec, 23:57 (086):** new size Extra Small 40.

- **What:** `Floating Button`, `<FloatingButton>` in code. Stays above the page while it scrolls.
- **Colour:** white by default, violet for the main action of the page. Back to top and map buttons are always white.
- **Shape:** both, rounded square by default, or round.
- **Sizes:** Material's three heights: Small 56 (default), Medium 80, Large 96. Icons 24 / 32 / 40.
  - Corners with our tokens: 16 / 24 / 24 (Material: 16 / 20 / 28). Text: label/lg, then title/lg.
  - Heights = `size/control/xl · 3xl · 4xl` (082). Only the side padding 28 has no token.
  - Same names, other heights than a normal button (Small = 32 there): written in the contracts.
- **Shadow:** ours, `elevation/overlay`, no change on hover ("keep ours for now").
- **The word:** closes on scroll on phones, opens on hover and keyboard focus on computers. No tooltip.
- **Rules:** one per screen (maps aside), beside the Bottom Bar when there is one, 16 from the edges, never disabled. The page ends with free space so nothing stays hidden behind it (WCAG 2.4.11).

## Rejected
- Only 56 (Claude's proposal: 80 and 96 are big on a phone). Large is for big screens only.
- Material's own shadow (tighter, darker): a new shadow for one button.
- A shadow that goes higher on hover: not for now.

## Learned
- The general rule for focus (`position: relative` to put the ring above) moved the floating button to the left. It must keep its own position on focus.
