# 009 — Layout

**Approved:** 6 Dec 2026 by Augustin. Draft: `docs/drafts/010-layout.md`. Page: "DS:77 layout".
**Scope:** Layout is part of Foundations: breakpoints, grid, margins, app frame and page layouts at block level (regions, panes). Real navigation components and page templates come later (Layouts library, after components).
**Part 2 approved:** 6 Dec 2026 — two densities; frame and navigation model.

## What
- **Breakpoints (Tailwind):** base 0 · sm 640 · md 768 · lg 1024 · xl 1280 · 2xl 1536.
- **Grid:**

  | | base | sm | md | lg | xl | 2xl |
  |---|---|---|---|---|---|---|
  | Columns | 4 | 8 | 8 | 12 | 12 | 12 |
  | Gutter | 16 | 16 | 24 | 24 | 24 | 24 |
  | Margin compact / comfortable | 16 / 16 | 16 / 24 | 16 / 24 | 24 / 32 | 24 / 32 | 24 / 32 |
  | Max content width | — | — | — | — | — | 1440 |

  Values from the gap ladder (007). On phones density moves the margin less (compact = comfortable).
- **App frame (blocks):** header, navigation, body. Navigation: bottom bar (base, sm), rail (md), sidebar (lg+). Body holds panes: 1 below lg, 2 (list-detail) from lg. The grid spans the body only.
- **Surfaces:**
  - **Default — tonal frame:** a `frame` surface role, grey 5 (light) / 90 (dark); content on the page, white / 94. Inset 8 between frame and content panes from md.
  - **Option — flat:** one surface (white / 94), regions split by lines. Picked per brand or per product.
- **Density changes padding:** container padding (cards, panels, dialogs) moves with density; container tokens recompute the inner radius (008). Control padding stays; control height follows density (007).

## Part 2 (6 Dec)
- **Two densities:** comfortable (default) and compact. The model can take more later (spacious, TV) without changes.
- **Frame and navigation, three settings:**
  1. Frame tone: tonal (frame 5 / 90) or one tone.
  2. Pane style: panels (inset 8, radius xl) or flat (edge to edge).
  3. Navigation: sidebar, top nav, or both; it sits on the frame or in its own pane (floating).
- **Rules:**
  - Own pane (floating) only with panels; in flat, navigation sits on the frame.
  - One tone + panels: panes get a 1 px line.
  - Flat: one tone uses lines between regions; tonal needs none.
  - Phones (< 768): always flat; sidebar → bottom bar, top nav → menu button.
  - Logo stays in the header (to refine).
  - Panes are containers (008): radius xl, padding = page margin.
- **Later (Layouts library):** pane resize with a drag handle (Material), canonical layouts, page templates, real navigation components.

## Why
- Tailwind widths: the web default; close to Material's window classes (600 / 840 / 1200 / 1600).
- Grid: Carbon 4 / 8 / 16 columns with 32 gutter; Material margins 16 compact, 24 wider; Atlassian columns, margins and gutters per range; the grid spans only the main content.
- Tonal frame: Google Calendar (content #131314 = our 94, frame #1b1b1b ≈ 90). Material does not mirror: the frame sits lower in light, higher in dark.
- Density and padding: Cloudscape compact reduces padding inside components and margins between them; Salt scales spacing and padding together.

## Rejected
- Three densities for now (spacious waits until needed).
- Floating as a free setting (gave broken cases).
- Material's breakpoints.
- 004 original surfaces (frame = page, content recessed).

## Consequences
- 004 amended: 94/96 confirmed; `frame` role added; flat option.
- 007 amended: container padding changes with density.
- 003: Density collection now holds container padding too.
