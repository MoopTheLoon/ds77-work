# 010 — Layout (part of Foundations)

**Status: PART 1 APPROVED 6 Dec 2026 → `decisions/009-layout.md`** (Tailwind; grid OK; surfaces A default + C option; density changes padding). Part 2 approved 6 Dec (two densities; model v2). Page: "DS:77 layout". Scope agreed 6 Dec: Foundations, including grids, app frame and page layouts at block level (regions, panes), no nav component details. Also settles: 004 vs 94/96 (reopened), density, padding vs density, nested radii.

## Proposal, part 1
### Breakpoints (Tailwind widths, from 003)
base 0 · sm 640 · md 768 · lg 1024 · xl 1280 · 2xl 1536. Material: compact < 600, medium 600, expanded 840, large 1200, extra-large 1600.

### Grid
| | base | sm | md | lg | xl | 2xl |
|---|---|---|---|---|---|---|
| Columns | 4 | 8 | 8 | 12 | 12 | 12 |
| Gutter | 16 | 16 | 24 | 24 | 24 | 24 |
| Margin compact / comfortable / spacious | 16 / 16 / 24 | 16 / 24 / 32 | 16 / 24 / 32 | 24 / 32 / 48 | 24 / 32 / 48 | 24 / 32 / 48 |
| Max content width | — | — | — | — | — | 1440 |

- All values from the gap ladder (007).
- Phones: density moves the margin less (compact = comfortable), as Salt's mobile density does.

### App frame (blocks only)
- Regions: header, navigation, body. Navigation: bottom bar (base, sm), rail (md), sidebar (lg+).
- Body holds panes: 1 pane below lg, 2 panes (list-detail) from lg. Material canonical layouts: list-detail, supporting pane, feed.
- Grid spans the body only, not the navigation (Atlassian: span only the main content container).

### Surfaces (004 vs 94/96, reopened)
Three options on the page, light and dark:
- A — 94/96 + frame role: frame grey 5 / 90, content page white / 94 (Google Calendar).
- B — 004 original: frame = page white / 90, content = recessed 5 / 95.
- C — flat: one surface, lines between regions.

### Density and padding (open)
- Switch on the page: density changes card padding (12 / 16 / 24) or not (16 fixed, 007 today).
- Nested radii follow through container tokens: inner = radius − padding, floor = child's own radius.

## Benchmarks
- Material: window size classes; panes, not columns; margins 16 compact, 24 wider.
- Carbon: 320 / 672 / 1056 / 1312 / 1584; 4 / 8 / 16 columns; gutter 32; margins 0 / 16 / 16 / 16 / 24.
- Atlassian: 6 breakpoints (small 320–1023, large 1024+); columns, margins and gutters per range.
- eBay: 8 columns (320–511, margin 16), 16 columns (margins 32, 48, then auto above 1680).

## Questions
1. Breakpoints: keep Tailwind's, or Material's?
2. Grid values OK?
3. Surfaces: A, B or C?
4. Density changes padding: yes or no?

## Part 2 — in review (6 Dec)
- Logo stays in the header, sidebar or rail, whichever holds the navigation. To refine later.
- **Two separate axes** (page updated):
  - Frame tone: tonal (frame 5 / 90) or one tone.
  - Panes: panels (inset 8, rounded xl) or flat (edge to edge, lines).
  - So "flat with frame tone" exists: tonal + flat.
- **Navigation:** position side / top (phones: menu button or bottom bar); style attached / floating.
  - Floating sidebar = a pane on the frame. Tonal: same colour as content panes. One tone: raised surface + shadow.
  - Its items keep their own radius (md): they are not in the pane's corners.
- **Pane resize:** Augustin likes Material's pane drag handle. Later, with components / Layouts library.
- **Pane radius:** proposal: panes are containers in 008 (radius xl, padding = page margin, inner-radius computed). Most children fall below the floor and keep their own radius.

## Part 2 — review 1 (6 Dec, Augustin)
- Panes as containers in 008: **yes**.
- Loves Material's panes; wants a flatter option too. Found the axes illogical and listed bugs (one-tone panels had no visible split; separator touching the sidebar; floating did nothing for top nav or in flat; sidebar + top nav missing).

## Part 2 — model v2 (page updated)
Three settings, one job each:
1. **Frame tone:** tonal (frame 5 / 90) or one tone.
2. **Pane style:** panels (inset 8, radius xl) or flat (edge to edge).
3. **Navigation:** sidebar, top nav, or both. **Where it sits:** on the frame, or in its own pane (floating).
Rules that remove the bad cases:
- "Own pane" exists only with panels. In flat, navigation is always on the frame.
- One tone + panels: panes get a 1 px line (no tone to separate them).
- Flat: one tone uses lines between regions; tonal needs none (the tone change separates).
- Phones (< 768): always flat; sidebar → bottom bar, top nav → menu button.
- Logo stays in the header.
