# 047 — Segmented Control

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 085: "C1c is perfect"). **Amended 20 Dec 2026 (evening, Augustin):** the selected item does not react to hover or press (it is already chosen); focused selected = ring only. PR #71.
**Built 20 Dec** (Components › Actions › Segmented Control `442:3880`, item `442:3849`), contracts `components/segmented-control/`, `components/segmented-control-item/` (PR #66).

## What
- Pick one of **2–5** views or modes (Day / Week / Month, List / Grid); the view changes right away.
- **Look C1c:** grey track (`background/neutral/default`, radius md, padding 4), selected = white pill (`background/surface/raised`, no shadow), pill radius **sm** (= md − 4: the nested rule, 008, holds in every preset, so no new 6 radius token).
- Sizes by track height: **Small 32 / Medium 40 / Large 48**; items one step down (24 / 32 / 40), sides 8 / 12 / 16. Labels or icons (all the same); icon items get a Tooltip.
- States: hover / pressed = text at 8 / 16 % on unselected items only; Focused = hover + ring (selected: ring only).
- **Motion (code, 20 Dec):** the white pill slides to the new item and resizes (`duration/md`, productive standard); labels change colour at the same time; no movement with reduced motion. Figma shows the end states only.
- **Keys:** radio group — one Tab stop, ← → move and select.

## When not
- Switching panels of content → Tabs. Actions → Button Group. Many options → Select.
- Open (parked): keep one of Button Group / Segmented Control, or document when to use which.
