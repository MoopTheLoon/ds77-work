# 021 — Button Group

**Approved:** 9–10 Dec 2026 by Augustin. Work page: "028 · Split Button + Button Group — joined radius". Components page: "Button Group" (Actions). Built from the buttons recipe.

## What
- **`Button Group`:** container, `Items` slot (preferred: the 4 item sets), gap 2.
- **`Button Group Item / Solid · Default · Outline · Subtle`** (4 sets like Button, 480 variants each):
  - **Content** Label (+ Icon Start / Icon End, like Button) / Icon (width = height).
  - **Position** Start / Middle / End: outer corners from the Shape token on the free side, `radius/joined` where items touch (Middle: joined on all 4). Round = half the height. Focus ring: `radius/focus/md` or half + 4 outside, `radius/focus/joined` on joined sides.
  - **Size** Small 32 · Medium 40 · Large 48 · Extra Large 64 · **Shape** Default / Round · **State** Rest / Hovered / Pressed / Focused · **Disabled**.
  - **Selected** (single or multiple choice): the toggle looks of 014 — neutral at rest, brand when on.
- **Use:** actions side by side (like the Claude app's top-right actions), view switching (Grid / List), formatting (Bold / Italic), time filters (Day / Week / Month). Selected may replace a separate Segmented Control (to confirm after use).
- **Position is set by hand in Figma** (first = Start, last = End); code sets it automatically.

## Why
- Material: button groups (standard and connected) work with every button size and style; connected groups replace segmented buttons and support single and multi select.
- Spectrum action group: icon only / icon + label / label only, quiet or emphasized, single or multiple selection.
- Polaris: segmented groups of normal buttons (Bold / Italic / Underline).
- No tone on groups anywhere: neutral at rest; the brand shows when selected (Material, our 014).

## Rejected (for now)
- A Brand / Danger tone on group items (doubles the sets; brand already shows when selected).
- A separate Segmented Control (revisit after using Selected in the group).

## Open
- Focus ring of an item can sit under its right neighbour in Figma (z-order); code raises the focused item.
