# 045 — Toolbar (and More Menu)

**Approved:** 19 Dec 2026 by Augustin (Work ✅ 083: "cool"; floating version asked; radius 12 for nested radii). **Built 19 Dec** (Components › Actions › Toolbar, set `415:410`), contract `components/toolbar/` (PR #63).

## What
- **Toolbar** = a row of Icon Buttons / Icon Toggle Buttons Subtle Small (and Button Subtle Small when a label is needed), grouped with vertical Dividers, in an **Items** slot.
- Padding 4, items 4 apart, **radius `radius/lg` (12 = 8 of the buttons + 4)**. Default: `border/default`, no fill.
- **Floating** (True): `background/surface/overlay` + `elevation/overlay`, no border. For text selection, image or canvas editing, bulk actions.
- Every icon-only item has a Tooltip with its name and shortcut.
- **Overflow** (code): items that don't fit go into a More Menu at the end.
- **Keys (APG toolbar):** one Tab stop, ← → between items, Home / End; toggles `aria-pressed`.

## More Menu
- **A pattern, not a component:** Icon Button Subtle (`more_horiz` by default, `more_vert` on cards and app bars) + our Menu (019). Menu items are regular weight.
