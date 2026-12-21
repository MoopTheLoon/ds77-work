# 037 — Empty State

**Approved:** 18 Dec 2026 by Augustin (Work ✅ 068: "v1 + v2, but park v3 and v4 / A1", "looking good"). **Built 18 Dec** (Components › Feedback and Status › Empty State), contract `components/empty-state` (PR #54).
**Amended 18 Dec 2026 (Augustin):** Empty State doesn't choose the Icon Tile colour; the choice lives in Icon Tile (031). PR #55.

## What
- Shown where content will appear but there is none: nothing yet, no results, an error, all done, no access. **Kinds are wording and action, not variants.**
- Stack, **always centred (A1)**: Icon Tile, title, description (optional), actions (`Actions` slot, optional).
- **Sizes, by place:**

| Size | Where | Icon Tile | Title | Text | Gap | Max width | Actions |
|---|---|---|---|---|---|---|---|
| Small | card, table, list, menu | Medium 40 | body/md/strong | body/xs | 8 | 280 | one Link |
| Medium | panel, tab, section | Large 48 | body/md/strong | body/sm | 12 | 360 | one Button |
| Large | whole page, first run | Extra Large 64 | title/lg | body/sm | 12 | 440 | up to two, main last |

  Title to text 4; actions 4 (Small) or 8 below; buttons 8 apart. Title `text/default`, text `text/subtle`.
- **Icon Tile:** always an Icon Tile. Its colour follows Icon Tile's own rule (031); Empty State sets none (default Neutral). The words always say what happened.
- Not focusable. After a filter or search empties a list, announce the count (`role="status"`).
- **Skeleton:** none needed (it is what shows when there is no content).

## Why
- One component for every empty case: the place sets the size, the words set the kind.
- Icon Tile reuses an existing component and its sizes (no new tile size needed); one place decides tile colours.
- Centred only: one look, works in narrow panels too.

## Rejected
- A2 (left-aligned in narrow places).

## Parked
- V3 (big icon alone), V4 (illustration slot): with the visual direction.
