# 043 — Pagination

**Approved:** 19 Dec 2026 by Augustin (Work ✅ 081: "cool"). **Built 19 Dec** (Components › Navigation › Pagination, set `414:803`), contract `components/pagination/` (PR #63).

## What
- **Type Numbered** (default): previous / next = Icon Button Subtle Small; pages = Toggle Button Subtle Small, at least 32 wide; current page = Selected look; "…" for gaps. Shows first, last, current ± 1. 4 apart.
- **Type Compact:** "Page 3 of 12" (`body/sm`) between two Icon Button Outline Small, 8 apart. Phones and narrow panels (below 640).
- Previous / next are disabled at the ends, never hidden. After a page change, focus goes to the top of the results.
- **Keys:** `<nav aria-label="Pagination">`, current page `aria-current="page"`.
- **Skeleton:** none.

## Not a component
- "Show more" (G4) = a Button + a count. Table footer (G3) comes with Table.
