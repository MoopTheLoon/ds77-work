# 008 — Shape

**Approved:** 6 Dec 2026 by Augustin. Draft: `docs/drafts/009-shape.md`. Page: "DS:77 shape".
**Amended:** 15 Dec 2026 (Tooltip, Work 050) — **tooltip `xs` → `sm`.** It is 24 tall, like Tag Extra Small, so it takes the same radius. Radius follows the element's size, and xs is for checkbox-size elements.
**Amended:** 13 Dec 2026 (decision 019, Select) — **a surface attached to a control takes the control's radius.** Menu `lg` → **`md`** (all menus, one look), menu item `md` → **`sm`** (nested: md − 4 in every preset: Default 8 − 4 = 4, Rounded 12 − 4 = 8, Sharp 0). Fields stay md: making them lg would break "radius follows size" (field = button), the joined field + button corners, and lg = containers.
**Amended:** 9 Dec 2026 (Split Button + Button Group, Work "028") — new token **`radius/joined`** (Sharp 0 · Default 4 · Rounded 4; first set at 2, moved to 4 the same evening): the corners where two parts touch, 2 px apart (split button, button group, field + button). Each part takes the corners of the standalone button of the same size (Button or Icon Button: md or full) on its outer side, `radius/joined` on the touching side. Round joined parts use **half the height** (16 / 20 / 24 / 32) instead of `radius/full`: 9999 next to a small corner makes Figma and browsers shrink every corner, so the joined corners vanish.
**Amended:** 9 Dec 2026 (decision 019, Menu) — menu item moves from sm to **md**: menu `lg` − padding 4 = `md` in every preset (Default 12 − 4 = 8, Rounded 16 − 4 = 12, Sharp 0), so items are concentric with the menu. All items use md, not only corner ones. (Superseded 13 Dec: menu md, item sm.)
**Amended:** 6 Dec 2026 (draft 010) — panes are containers: radius xl, padding = page margin, inner-radius computed like other containers.
**Expected:** values may be adjusted when we build components and layouts. Any change follows the normal process (propose → approve → "Amended" line).

## What
- **Ladder:** `radius/none · xs · sm · md · lg · xl · 2xl · full`, plus `radius/joined`. Radius follows the element's size:
  - xs: checkbox, badge, keyboard key
  - sm: tag, chip, small button, menu item, tooltip
  - md: button, field, select, menu, list item
  - lg: card, popover, rich tooltip
  - xl: dialog, large container
  - 2xl: bottom sheet, large media
  - full: switches, avatars, badges (always); pills when the brand chooses them
  - none: tables, full-width bars, the page
  - joined: corners where two parts of one control touch (split button, button group, field + button)
- **Attached surfaces:** a surface that opens from a control (menu, select list) takes the control's radius, not a container radius.
- **Three presets; each brand picks one:**

  | | xs | sm | md | lg | xl | 2xl | joined |
  |---|---|---|---|---|---|---|---|
  | Sharp | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
  | Default (slight) | 2 | 4 | 8 | 12 | 16 | 24 | 4 |
  | Rounded (like Material) | 4 | 8 | 12 | 16 | 28 | 32 | 4 |

- **Pills (brand option):** buttons, icon buttons and chips use md or full.
- **Checkbox-size elements:** never above 4, so a checkbox never looks like a radio.
- **Radius never changes** with breakpoint or density.
- **Nested corners:** only a child that sits in its container's corner follows it: inner = outer − padding. Anything else keeps its own radius. If inner < xs, the child keeps its own radius (floor).
- **Joined parts:** 2 px gap; each part = the standalone button of the same size (outer corners md or full, full = half the height), touching corners = `radius/joined`. Joined corners always stay smaller than outer ones.
- **Container tokens:** each container that can hold a corner child (card, panel, pane, dialog, sheet, menu) has `radius`, `padding`, `inner-radius`. The build computes inner-radius = radius − padding per preset and per density mode. Figma gets plain numbers. Values off the ladder are allowed here.
- **Focus ring:** nested outward: ring radius = element radius + offset. Code: the outline follows the radius by itself. Figma: ring radius as a token per control.

## Why
- Radius by element type: Atlassian (badges / checkboxes → buttons / inputs → cards / menus → modals), Material (shape scale per component).
- Attached surfaces: Material uses one shape for text fields and their menus; the field and its list read as one control.
- Presets: Atlassian ships a "Shape rounder" theme; Radix has one radius setting per theme. Rounded copies Material 3 (4, 8, 12, 16, 28, 32).
- Nested rule: Material "optical roundness" (outer − padding = inner; e.g. 48 − 14 = 34). Corner-only + minimum: Apple concentric corners (far corners get no concentric radius; `concentric(minimum:)`).
- Joined corners: Material split button (small inner corners, gap between the parts) and the Claude app's grouped actions, kept simpler (no shape change when open). `xs` could not serve: different per preset (2 in Sharp). 4 reads joined but still rounded; 8 equals `md` in Default and loses the joined look.
- Checkbox small radius: Material checkbox 2, Amex 4. Radix keeps checkboxes from going round.
- Container tokens: Figma variables can't do maths; the build does it once, per mode.

## Rejected
- A free brand ladder; Subtle and Round presets one step apart.
- Nesting every child (a button in a 16 / 16 card would get 0).
- Avoiding paddings that land off the ladder (replaced by container tokens).
- Fixed padding as the reason radii stay put (density may change padding; container tokens handle it).
- Joined 2 (too close to square), 8 (= md in Default), gap 4 (parts read as separate buttons).
- Fields at lg to match a lg menu (13 Dec).
- Tooltip at xs (15 Dec): it is tag-sized, not checkbox-sized.

## Consequences
- 003 amended: Brand holds a roundness preset, not a free radius scale; nested floor = the child's own radius.
- Container tokens are a deliberate exception to "component tokens only to fill a gap" (002): they exist because Figma can't compute.
