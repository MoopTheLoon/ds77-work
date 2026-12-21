# 009 — Shape

**Status: APPROVED 6 Dec 2026 → `decisions/008-shape.md`** (proposal v3). Earlier sections kept as history. Structure from 003: `radius/none · xs · sm · md · lg · xl · 2xl · full`, values from Brand; nested radius inner = outer − padding, never below `xs`. Page: "DS:77 shape".

## Proposal
1. **Ladder (default brand):** none 0 · xs 4 · sm 8 · md 12 · lg 16 · xl 24 · 2xl 32 · full (9999). All values from the size scale (007).
2. **Use by element size:**
   - xs: checkbox, badge, tooltip
   - sm: tag, chip, small button, menu item
   - md: button, field, select, list item
   - lg: card, menu, popover
   - xl: dialog, large container
   - 2xl: bottom sheet, hero media
   - full: pills, avatars, switches
   - none: tables, full-width bars
3. **Roundness per brand = three presets**, each the default moved one step on 0, 2, 4, 8, 12, 16, 24, 32, 48:
   - Subtle: 2 / 4 / 8 / 12 / 16 / 24
   - Default: 4 / 8 / 12 / 16 / 24 / 32
   - Round: 8 / 12 / 16 / 24 / 32 / 48
4. **Buttons: brand option** "same as fields" (md) or "pill" (full).
5. **Checkbox never goes above 4**, so it never looks like a radio (Radix does the same).
6. **Radius never changes with breakpoint or density.**
7. **Nested corners** (003): inner = outer − padding, never below xs.
8. **Focus ring** follows the element's shape (radius + offset). Details in Focus.

## Benchmarks
| | xs | sm | md | lg | xl | 2xl |
|---|---|---|---|---|---|---|
| Atlassian | 2 | 4 | 6 | 8 | 12 | 16 |
| Material 3 | 4 | 8 | 12 | 16 | 28 | 32 |
| Polaris | 4 | 8 | 12 | 16 | 20 | 30 |
| DS:77 default | 4 | 8 | 12 | 16 | 24 | 32 |

- Atlassian maps radius by element type (xsmall badges/checkboxes, medium buttons/inputs, large cards/menus, xlarge modals) and ships a "Shape rounder" theme.
- Radix Themes: one radius setting (none / small / medium / large / full) per theme; result depends on the component; full makes buttons pills but checkboxes never round.

## Open questions
1. Default ladder: rounder than Atlassian, close to Material. OK?
2. Three presets (subtle / default / round), or also "sharp" (all 0 except full)?
3. Buttons: same as fields or pill, as a brand option?

## Review 1 (6 Dec, Augustin)
- Likes Material mixing pills and rounded rectangles, and Material's nested radius ("optical roundness"). Worried the proposal works only in theory.
- Brand decides all roundness values. Add Sharp; three presets may be too many. Checkbox-size elements at 4: OK (Material checkbox = 2). Radius never changes with screen or density: OK.
- Focus ring may sit 2 or 4 px away: it must follow the nested rule too.
- Problems raised: Figma can't do maths; nesting never ends (button › card › recessed › main); button in a card with radius 16 and padding 16 would get 0; padding changes (density, layout) would change radii.

## Proposal v2 (page updated)
- **Brand sets every radius.** Presets: Sharp (0, checkbox 2, full kept) and Default (4 / 8 / 12 / 16 / 24 / 32). A brand can set its own ladder (growing, values from the size scale).
- **Material mix kept:** each component picks a ladder step or full (buttons: brand option md or full).
- **Nested only when an element hugs the container's corner** (image, inner panel, selected segment, full-width row). Everything else keeps its own radius. Apple: corners far from the container's corners get no concentric radius; `concentric(minimum:)` falls back to a minimum.
- **Floor:** if outer − padding < xs, the element keeps its own radius (the button in a 16 / 16 card stays 12).
- **The chain starts from the outer container** that has a radius; the page and full-width bars are none. Each level only looks at its direct parent.
- **Figma:** no maths, so nested values must be tokens. Outer − padding lands on the ladder for most pairs (lg 16 − 8 = 8, xl 24 − 8 = 16, 2xl 32 − 8 = 24…). Off-ladder pairs (24 − 4, 32 − 4, 32 − 12) are avoided. Table on the page.
- **Padding changes:** inset is fixed (007), so container padding inside components never changes with density; gaps change, not padding. Radii stay put.
- **Focus ring = nested outward:** ring radius = element radius + offset (12 + 2 = 14, 12 + 4 = 16). Code: CSS outline follows the radius by itself. Figma: ring radius as a component token per control.

## Review 2 (6 Dec, Augustin)
- Density: not sure padding should stay fixed; wants density free to change padding, but shapes kept simple.
- Off-ladder values (like Material's 28) are fine, and extra tokens are fine, if the logic is good.
- Pills only matter for buttons, icon buttons, chips.
- No brand ladder: three options, the brand picks one: Sharp / Default (slight) / Rounded (like Material).

## Proposal v3
- **Presets:** Sharp 2 / 0 / 0 / 0 / 0 / 0 (xs stays 2 for checkboxes) · Default (slight) 2 / 4 / 8 / 12 / 16 / 24 · Rounded 4 / 8 / 12 / 16 / 28 / 32 (Material: xs 4, sm 8, md 12, lg 16, xl 28, xl-increased 32). full in all three.
- **Pills option** (brand): buttons, icon buttons, chips only. Switches, avatars, badges always full.
- **Container tokens:** each container that can hold a corner-hugging child (card, panel, dialog, sheet, menu) has three tokens: radius, padding, inner radius. inner = radius − padding, computed by the build, never typed by hand. Stored per preset (brand) and per density mode, so if density changes a container's padding, its inner radius changes with it. Figma gets plain numbers; no maths needed. Off-ladder results are allowed (they are tokens, not ladder steps).
- **Floor:** if inner < xs, the child keeps its own radius.
- Nested only for children that hug a corner; others keep their own radius.
