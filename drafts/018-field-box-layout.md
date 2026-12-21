# Draft 018 — Field box and layout inside fields (open, 8 Dec 2026)

Test page in Components: "⏳ Test — field box A vs B" (temporary; move to Work once decided).
- `.Field Box A` (36 variants) and `.Field Box B` (18 variants), each with a `Content` slot.
- "Compare — all solutions (guides)" and, to its right, "Compare — all solutions (no guides)": same 9 solutions × 5 cases (text only, start icon, password, search + clear, icon + error + button) × 3 sizes, with a same-height Button + Icon Button.

Our Button / Icon Button: icons 16 / 16 / 20 at 32 / 40 / 48, icon at 8 / 12 / 14.
Rule found: with fixed padding (no variant), icon → text gap = left icon distance + text distance (no icon) − 8.

## Solutions (distances from the inner edge of the border, Small / Medium / Large)

| | Icons | Text alone | Left icon | Icon → text | Right button icon | Variant | Pros | Cons |
|---|---|---|---|---|---|---|---|---|
| Previous | 16/20/24 | 8/12/16 | 8/10/12 | 8/14/20 | 8/10/12 | no | — | left side shifts; big gaps |
| A padding + gap | 16/20/24 | 8/12/16 | 8/12/16 | 4/8/8 | 8/10/12 | End Action | text and icon start together; tight gap | right icon closer than left; variant |
| B | 16/20/24 | 8/10/12 | 8/10/12 | 8/12/16 | 8/10/12 | no | all aligned | 10 / 6 off-grid; text close to edge |
| B2 | 16/16/24 | 8/12/12 | 8/12/12 | 8/16/16 | 8/12/12 | no | all aligned, all tokens | Large icons bigger than buttons'; text close; gap 16 |
| B3 | 16/16/16 | 8/12/16 | 8/12/16 | 8/16/24 | 8/12/16 | no | aligned, Carbon-like distances | small icons in Large; gap 24 |
| B4 | 16/16/20 | 8/12/14 | 8/12/14 | 8/16/20 | 8/12/14 | no | aligned; icons = buttons | text padding 10 not a token; text close; big gaps |
| B4 · 8 | 16/16/20 | 8/12/12 | 8/12/14 | 8/16/18 | 8/12/14 | no | all tokens; icons = buttons | Large text 2 px off icons; text close; big gaps |
| C | 16/16/20 | 12/16/16 | 8/12/14 | 8/12/14 | 8/12/14 | Start (None / Icon) | text further; gap smaller; icons level with button and Icon Button | variant on the field |
| D | 16/16/20 | 12/16/16 | 12/16/16 | 4/8/8 | 8/12/14 | no | text further; tight gap; no variant; close to Carbon / Material | left icon 4 px (Large 2) further than the right one |

## Augustin's feedback on B4 · 8
- Text alone too close to the edge.
- Text and icon too far apart.
→ only C (with a variant) or D (no variant, asymmetric icons) fix both.

## Still to decide
1. Solution (C or D now the main candidates).
2. Then: rebuild Text Field / Password / Search on `.Field Box`; Search with its own short props; move the test to Work; delete the temp page.

## Parked
- Border rule for the whole DS (inside / outside / counted), aligned with code.
- Bug: changing End Action on the nested Text Field inside Search resets it.
- Warning orange / `background/<role>/bold` (on hold).
