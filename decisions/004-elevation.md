# Decision 004 — Elevation

**Date:** 5 Dec 2026 · **Status:** approved by Augustin · **Builds on:** decision 003 (structure), spec `colour-palette.md`
**Page:** https://claude.ai/artifact/1BDrbF722eqy5UwsfiurQv · Research log: `docs/drafts/006-elevation.md`
**Amended:** 6 Dec 2026 by 009 — 94/96 confirmed after the layout test. New `frame` surface: grey 5 (light) / 90 (dark), for the app frame around content (tonal, like Google Calendar). Flat option: one surface, regions split by lines.
**Revised:** 5 Dec 2026, Augustin — dark page 94, recessed 96, raised 90, overlay 85 (was 95 / 90 / 85 / 80). Layered shadows tested (B: 3 layers; C: 1px ring instead of the halo): no visible gain, shadows stay as agreed (A).
**Amended:** 26 Dec 2026 (095) — scrim and shadow colours are links: neutral 96 + an opacity token. Same values.

## What
A level = four things that always go together: **surface** (grade per mode) + **shadow** + **border rule** + **layer** (stacking order, code only).

| Level | Light surface | Dark surface | Shadow | Used for | Layer |
|---|---|---|---|---|---|
| Recessed | grey-5 | grey-96 | none | columns, wells, sidebars | base |
| Default | white | grey-94 | none | page, flat cards (with a border), panels | base |
| Raised | white | grey-90 | raised | cards you can move, one focal element | base |
| Overlay | white | grey-85 | overlay | menus, popovers, dialogs, toasts, floating toolbars | dropdown · modal · toast |
| Lifted | white | grey-85 | lifted | only while dragging | dropdown |
| Overflow | — | — | overflow | scroll edge of tables, tight UI | — |
| Scrim | — | — | — | behind dialogs: darkest grey 40% (light), 60% (dark) | modal |
| Tooltip | inverse | inverse | none | no level, top layer | tooltip |

"grey" = whichever neutral the theme uses (grey, clay, sand, sage, mist, slate, mauve).

### Shadows (Fluent recipe)
- shadow = ambient + key. Ambient: `0 0 2px` (soft halo, no hard line). Key: offset = half its blur.
- Blur: raised 4 · overlay 16 · lifted 32 (×4 per step).
- Colour: darkest grey of the neutral. Opacity: light 12% / 12%, dark 24% / 28% (Fluent doubles in dark).
- Overflow: 14px fade at the scroll edge (light 14%, dark 50%).
- **No border** in either mode.

### Dark mode
- Page grey-94 (revised 5 Dec, was 90). Higher = lighter surface: 96 / 94 / 90 / 85.
- Needs half steps **85, 94, 96** (elevation only), added to every scale.

### Rules
- Always pair a surface with the shadow of the same level.
- Recessed only on default.
- Raised sparingly; group with a border or space instead.
- Overlays can stack and stay overlay (a menu in a dialog keeps the overlay shadow).
- Dialogs add the scrim. Tooltips: inverse colours, no level, top layer.
- Drag → lifted, drop → back.
- Hover / pressed on surfaces = colour change (R12), never a bigger shadow.
- Sticky headers use a border; overflow shadow only where a border could be missed.

## Why
- **Atlassian's model** (surface + shadow pairs, sunken/default/raised/overlay, overflow, tooltip with no level, higher = lighter in dark). Atlassian dark page #1F1F21 ≈ our grade 88; sunken darker in both modes.
- **Fluent's shadows** (key + ambient) look natural; the hard 1px edge of v2 read as a second outline.
- **Few shadows:** three plus overflow (Fluent has six). Overlay keeps one: a white menu on a white page has no other separation.
- **Dark page grey-94 (revised 5 Dec):** Material's page (tone 6) and recessed level (tone 4), as grades 94 / 96. Dark enough for colours to stand out, still not black, with a darker recessed level 2 grades below. With palette v5, slate at 94 / 96 = Material exactly (#141218 / #0F0D13). First choice was grey-90 (Atlassian, ≈ 88): rejected after testing, colours looked flatter.
- **No border:** Augustin's preference. Material and Fluent web do the same. (Atlassian adds a faint 1px line to overlays in dark only; GitHub, Radix, shadcn use borders in both modes.)

## Rejected
- v1 shadows (Material values): too strong.
- v2 hard 1px edge: unnatural.
- Light page off-white: white chosen.
- Dark B (raised = overlay), dark page grey-95, borders in dark / both modes.

## Consequences
- Palette grades: 5, 10, 20, 30, 40, 50, 60, 70, 80, **85**, 90, **94**, 95, **96**.
- Dark alpha twins measured on grey-94. Dark chart colours mirrored around grey-94 (≥ 3.57:1).
- Text checked on every surface: secondary text AAA, third level AA, in both modes.
