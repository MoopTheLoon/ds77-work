# 006 — Elevation (values)

**Status: APPROVED 5 Dec 2026 → decision 004.** (Log below kept for history.) Structure from decision 003. Page: https://claude.ai/artifact/1BDrbF722eqy5UwsfiurQv

## Feedback on v1 (4 Dec 2026)
- Recessed: liked.
- Shadows too strong. Wants a complete system like Atlassian's, not "a few shadows".

## Model (v2)
A level = surface + shadow + border rule + layer (z-order, code only). Always used together (Atlassian: surface and shadow tokens are paired, never mixed).

| Level | Surface light | Surface dark | Shadow | Used for | Layer |
|---|---|---|---|---|---|
| Recessed | grey-5 | grey-95 | none | columns, wells, sidebars | base |
| Default | white | grey-90 | none (border for flat cards) | page, flat cards, panels | base |
| Raised | white | grey-85 | raised | movable cards, one focal element | base |
| Overlay | white | grey-80 | overlay | menus, popovers, dialogs, toasts, floating toolbars | dropdown · modal · toast |
| Lifted | white | grey-80 | lifted | only while dragging | dropdown |
| Overflow | — | — | overflow | scroll edge (tables, tight UI) | — |
| Scrim | — | — | — | behind dialogs (light 40%, dark 60%) | modal |
| Tooltip | inverse | inverse | none | no level, top layer | tooltip |

New vs v1 / decision 003: **overflow** (from Atlassian) and **tooltip = no level** (Atlassian). All 003 levels are kept.

## Shadow formula
- shadow = edge + distance.
- Edge: 1px outline (light: darkest grey 8%; dark: white 7% hairline).
- Distance: offset h, blur 3h; h = 1 (raised), 4 (overlay), 12 (lifted). Darkest grey, 10% light / 40% dark.
- Overflow: 14px fade at the scroll edge (14% light / 50% dark).
- References: key + ambient (Material, Fluent); perimeter + spread (Atlassian overflow); dark mode borders on edges (Elastic EUI, Wikimedia).

## Rules
- Pair surface + shadow of the same level.
- Recessed only on default.
- Raised sparingly (movable things, one focal point). Group with border or space.
- Overlays can stack and stay overlay (menu in dialog).
- Dialogs add the scrim. Tooltips: inverse, no level.
- Drag → lifted, drop → back.
- Hover/pressed on surfaces = colour change (R12), not a bigger shadow.
- Overflow shadow only where a border could be missed. Sticky headers use a border.
- Dark: higher = lighter surface; edge = light hairline.

## Pending
- Light page: white (Atlassian, shown) vs off-white.
- Add grades 15 and 85 (dark raised needs 85). Foundation change.
- Dark page grey-90 → dark alpha twins move from 95 to 90.

## Shadows v3 (4 Dec 2026)
- Feedback: the 1px hard edge read as a second outline; not natural.
- Now Fluent's recipe: ambient = 0 0 2px (soft halo, no hard ring) + key = offset half its blur.
- Blur 4 raised · 16 overlay · 32 lifted. Darkest grey; light 12%/12%, dark 24%/28% (Fluent doubles in dark). Dark hairline removed.
- Fluent reference values (light): 0 0 2px 12% + 0 {b/2}px {b}px 14%, levels 2/4/8/16; 28 and 64 use an 8px halo and 24%/20%.
- Shadows kept to: raised, overlay, lifted (+ overflow for scroll edges). Overlay needs one: a white menu on a white page has no other separation.

## Dark mode exploration (5 Dec 2026)
- Approved: shadows v3 look natural; light page = white.
- Atlassian check: sunken darkens in both modes; dark page #1F1F21 ≈ our grade 88.
- Page options: dark page grey-90 (Atlassian ≈ 88, Apple ≈ 90) or grey-95 (Material 94, GitHub 95, Radix 95). With 95, recessed = black.
- Dark surfaces: A each level its own grey (needs 85) · B raised = overlay. Note: page 95 + B needs no new grade (black / 95 / 90 / 90).
- Edges: shadow only · border in dark only (Elastic does this) · border = edge in both modes (border replaces the shadow's halo; Windows Fluent uses strokes this way).
- color.background.neutral equivalent = our neutral alpha twins (R12): darken on light, lighten on dark, work on any surface.

## Comparison + decisions (5 Dec 2026)
- Approved: A, each dark level its own grey (adds grade 85).
- "Border = edge in both modes" dropped: a border barely shows on a recessed light background.
- Dark page (our grades): shadcn 97 · GitHub 95 · Radix 95 · Material 94 · ours 90 · Atlassian 88.
- Edges: shadow only (Material, Fluent web) · border in dark only (Atlassian overlay: light 1px ring in dark; Elastic) · border both modes (GitHub Primer, Radix Themes, shadcn, Wikimedia).
- Advice: border in dark only, built into the shadow token (like Atlassian), so components just use shadow/raised, shadow/overlay.

- 5 Dec: dark page grey-90 approved. Border: Augustin prefers none. Fact check: Atlassian adds a light 1px ring (#BDBDBD1F) to overlay in dark only, not to raised. Page: No border / Border on overlay (Atlassian) / Border on all, plus a tinted-grey selector.
