# 040 — Side Panel

**Approved:** 19 Dec 2026 by Augustin (Work ✅ 076: "P1 / S1 yes"). **Built 19 Dec** (Components › Containers and Overlays › Side Panel, set `396:148`, Scrolling False / True), contract `components/side-panel/` (PR #59).

**Amended 26 Dec 2026 (087):** 24 on every side.

## What
- **Overlay only for now:** a panel that slides in from the side above the page, with a scrim, like a dialog. A **docked panel** (a pane in the app frame that makes the page narrower, 009) is Layouts: parked until Layouts is designed. Same Panel Header and padding for both, so the overlay panel can become docked later without changes.
- **P1 look:** full window height, flush against the edge, no radius. Surface = Overlay (030): `background/surface/overlay` + `elevation/overlay`; scrim `background/scrim` × `opacity/scrim`.
- **Width 400** (fixed for now; phones: full width). Grid-column widths like Dialog (`size/dialog/*`) are decided with Layouts.
- **Shell = Dialog's:** Panel Header Medium (Description allowed) + Content slot (fills the height) + Footer with Actions slot (`Show Footer`). Sides 24, bars 16 / 16, content 16 from each line when it scrolls; lines only while scrolling.
- **Actions:** main last on the right, other = Button Default Neutral; phones stacked, main on top, other = Button Outline Neutral (034).
- **Code:** `side` = end (default) / start; `dismissible` like Dialog. Native `<dialog>`: focus trapped, Escape and click outside close, focus back to the trigger (APG dialog).
- **Skeleton:** none (Skeleton goes in the content).

## Why
- Overlay first: it needs nothing from Layouts and covers filters, details and settings. The flush square edge reads as part of the window, like most systems' drawers.

## Rejected
- P2 (flush with round inner corners), P3 (floating, 8 from the edges, radius xl).

## Open
- Docked panel and widths in columns: with Layouts.
