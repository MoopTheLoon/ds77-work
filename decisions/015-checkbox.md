# 015 — Checkbox + Checkbox Group

**Approved:** 6 Dec 2026 by Augustin. Tests: Figma "DS:77 Work", page "✅ 015 · Checkbox" (proposal, round 2, how others do hover, radius tries).
**Amended:** 13 Dec 2026 — **same size name = same text size** (rule in the index). Medium is now 14 text / box 16, Large is 16 text / box 20 (the old Small becomes Medium, the old Medium becomes Large). Approved by Augustin after the side-by-side test (test pages, tab "Text sizes", option A). **Done in Figma 13 Dec** (Components: Checkbox + Checkbox Group + Examples; versions saved before / after), contracts re-extracted (PR #27), changelog in PR #26.
**Figma:** "DS:77 Components" › page Checkbox (`Checkbox` 79:1050, `Checkbox Group` 81:412, Examples).

## Amended 13 Dec — sizes
| Size | Text | Box | Check | Gap | Row |
|---|---|---|---|---|---|
| **Medium** (default) | body/sm 14/20 (description body/xs 12/16) | 16 | 12 | 8 | ≥ 44 |
| **Large** | body/md 16/24 (description body/sm 14/20) | 20 | 16 | 12 | ≥ 44 |

- Why: in a form, the field label, the field value and the option labels were 14, 14 and 16 at "Medium". Options looked like a bigger component. Now every Medium component shows 14 text and every Large one 16 (like Carbon and Atlassian; Material uses 16 for what you read or type and 14 for what you press, with 56 px fields).
- The box = line height − 4 rule stays. No Small for now (it would need 12 text and a 12 box: too small to hit and read).
- Checkbox Group: Medium legend body/sm/strong, Select All indent 24; Large legend body/md/strong, indent 32.
- Rejected: keep 16 option labels next to 14 fields ("text next to a control = body text", Material's logic) — reads as two sizes in one form.

## What (6 Dec, sizes replaced by the table above)
### Checkbox
- **Sizes (rule: box = text line height − 4):** Medium = body/md 16/24, box 20, check 16, gap 12 (`space/inset/md`) · Small = body/sm 14/20, box 16, check 12, gap 8 (`space/inset/sm`). Box bound to `size/icon/sm` / `size/icon/xs`.
- **Row:** box sits on the first line of the label; whole row clickable, at least 44 high (padding 10 / 12).
- **Box:** radius `radius/xs` (2 in Default and Sharp presets, 4 in Rounded — no per-instance shape), border 2 (`border-width/strong`) in `border/input` (3:1).
- **Checked / Indeterminate:** tone solid fill + on-solid check / dash (Material Symbols `check` / `remove`, weight 300 like every icon). **Tone** = Brand (default) / Neutral.
- **Hover / Pressed — on the box (like most systems):** unchecked → border `border/strong` + text-colour layer 8 / 16 % inside the box; checked → on-solid layer 8 / 16 % on the fill. No circle, no row highlight.
- **Focus:** ring around the box, `radius/focus/xs`, 2 px.
- **Error:** unchecked = `border/danger/default`; checked / indeterminate = danger fill + white check. Always with an error message (group, icon `icon/danger/default`).
- **Disabled:** one disabled look (fill 10 / 80, border, icon, label disabled).
- **Properties:** Label, Show Label, Description, Show Description · Size · Tone · `Checked` (False / True / Indeterminate) · `Error` · State · Disabled. 120 variants. Default: Medium, Brand, unchecked, Rest.

### Checkbox Group
- Legend (body/md/strong or body/sm/strong) + Help Text (body/sm subtle), items, Error Message (icon `error` + body/sm, danger).
- **Orientation:** Vertical (rows stack, 44 each) / Horizontal (gap 24, `space/inset/xl`).
- **Select All** (vertical only): an indeterminate parent; children indented by box + gap (32 Medium / 24 Small).
- Up to 5 items (Show Item 4 / 5), items are exposed Checkbox instances.

### Foundations added (approved)
- `border/<role>/default` (60 / 40, 3:1) and `icon/<role>/default` (70 / 20) for brand, danger, warning, success, info, discovery. The `/default` leaves room for other steps.

## Why
- Box 20 / 16: 16 is the common size (Carbon, Polaris), Material 18, eBay 18 / 24; Atlassian dropped its small size for accessibility. Our labels are 16/24, so 20 reads better; the − 4 rule keeps Small consistent.
- Hover on the box: what most systems do (Atlassian, Fluent, Pluma, DXC…); a whole-row highlight is the list item's job (Wix offers it as an option only).
- Error state: Material, Carbon, Atlassian, Workday, Amex have it; used when a choice is required to continue. Never without a message (colour alone is not enough).
- Radius from the preset: one look per product; 8 px would read as a radio button (008: checkbox ≤ 4).

## Rejected
- Circle state layer (Material); whole-row highlight; radius 8; per-instance shape; bolder check (600).

## Later
- Error message and help text move to a shared **Field** piece (label, help, error) when Text Field is built; Checkbox Group will use it.
