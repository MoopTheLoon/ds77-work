# 042 — Accordion (and Collapsible)

**Approved:** 19 Dec 2026 by Augustin (Work ✅ 079: "keep text size as a choice", "I like everything else, chevron at start and all the layouts"). **Built 19 Dec** (Components › Containers and Overlays › Accordion: Accordion Item `414:483`, Accordion `414:541`), contracts `components/accordion-item/`, `components/accordion/` (PR #63).
**Amended:** 20 Dec 2026 by Augustin — Work ✅ 098: hover stays on the whole header, content right under it (no gap). Work ✅ 103 **F3** spacing: "i'd go with F3, divided hover = whole header for better cohesion". Built 20 Dec (PR #74).

**Amended 26 Dec 2026 (088):** 8 between title and text (was 0). In Boxed, the hover is rounded like the box, open or closed. Divided and Contained: no change.

## What
- **Accordion Item** = one section that opens and closes. Alone it is the **Collapsible**; in an **Accordion** it is one item.
- **Header** = a button: title + chevron Icon 20 (`text/subtle`), `expand_more` closed / `expand_less` open. Hover = state layer on the whole header, every look; focus ring on the header edges.
- **Spacing (F3, 20 Dec):** title with **12 above and below** (`space/inset/md`); the header has no fixed height (Medium 44, Large 48). It is not tied to control heights: an accordion is never placed next to a button. Content: 0 above (the header's 12 is the gap), **16 below**.
- **Size** (choice kept): **Medium** (default) title `body/sm/strong`; **Large** title `body/md/strong`. Content `body/sm`.
- **Look:** **Divided** (default: a line above each item and below the last, no box, **no padding left or right**: title, chevron and text line up with the page), **Boxed** (each item its own box, 8 apart, 16 both sides), **Contained** (one box, lines between items, 16 both sides). Boxes: `border/default`, `radius/lg`, `background/surface/default`.
- **Chevron:** End (default) or Start. With Start, the content lines up with the title.
- Several items open at once by default; one-at-a-time is a code option.
- **Keys:** `<button aria-expanded aria-controls>` inside a heading (APG accordion). Enter / Space toggles.
- **Skeleton:** none (headers are text).

## Why
- One part covers both Collapsible and Accordion. Medium fits the dense places accordions usually live (panels, settings); Large stays for FAQ pages.
- F3: the old header (40, title with 10 above and below, 16 or 0 / 12 on the sides) had uneven space around the title. 12 above and below with 16 on the sides reads like a list row; Divided stays flush so it lines up with page text. The hover in Divided touches the title (no side padding), accepted for one hover look across all three looks.

## Rejected
- Inset hover pill (Work 098 A1), a gap under the header (A2), hover bleeding past the edges, an underline hover in Divided (103 round 3).
- 12 all around (E1), 16 all around (E2 / F2), keeping control heights (E4).

## Open
- Content indent with the chevron at the start is a raw number (32 / 48).
