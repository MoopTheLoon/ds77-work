# 053 — Popover

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 080: P2, "Close can be hidden"). **Built 21 Dec** ("1. ok do it") — Components › Containers and Overlays › Popover (set `462:630`), contract `components/popover/` (PR #75).

**Amended 26 Dec 2026 (087):** header 16 on every side.

## What
- **A panel attached to a button.** Opens on click next to its trigger and can hold anything: inputs, buttons, short lists. Unlike a Rich Tooltip it takes actions; unlike a Dialog it doesn't block the page.
- **Parts (P2):** Panel Header **Small** (title `title/md`, Close Small, `Show Close` can be hidden; 16 left, 12 right, 12 above and below) · **Content** slot (sides 16, 16 below) · **Footer** with **Actions** slot (`Show Footer`; sides 16, 16 below, right-aligned, 8 apart).
- **`Header` True / False.** Off when the trigger's label already names the panel: content starts 16 from the top.
- **Look:** 320 wide (like Rich Tooltip), `background/surface/overlay` + `elevation/overlay`, `radius/lg`.
- **Placement:** the tooltip rule — 4 from the trigger, below (above if no room), 8 from the screen edge, never cut. Code: `placement` bottom / top × start / end, flips to stay on screen.
- **Behaviour:** non-modal. Click outside or Escape closes; focus goes to the first field (or the panel) on open and back to the trigger on close. Trigger: `aria-haspopup="dialog"`, `aria-expanded`, `aria-controls`; panel `role="dialog"` labelled by its title (or the trigger).
- **Not for:** one line of help (Tooltip / Rich Tooltip), a list of actions (Menu), a blocking question (Dialog). Never a Popover inside a Popover.

## Why
- Same header as every other panel (035): titles and close buttons look and work the same everywhere. 320 and radius lg keep it the same family as the Rich Tooltip.

## Rejected
- P1 (no header, padding 16 only), P3 (arrow pointing to the trigger: would be the only overlay with one).

## Open
- On phones, a Popover with fields may open as a Bottom Sheet: decide with Date Picker.
