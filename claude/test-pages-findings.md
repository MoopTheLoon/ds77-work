# Test pages — findings to apply when we build (13 Dec 2026, page refreshed 14 Dec)

Coded test pages: https://claude.ai/artifact/C6ordhnf1eGj2chXyiu5db (tabs Workspace · Sign up · All components · Foundations; switches Theme · Density · Shape). Built on the repo's `tokens/build/web/ds77.css`; components rebuilt by hand in CSS from the decisions (not the real code yet). Local copy of the page: `/home/claude/testpages/` in the session that refreshed it (not in the repo).

**21 Dec: real screens rebuilt** (tabs Moop Studio and Apps: Flick, Ritual). What had to be invented and what DS:77 is missing is in **`claude/real-screens-gaps.md`**.

**Refreshed 14 Dec 01:15:** token CSS from the 13 Dec export (accent icon / border tokens); chevron `expand_more`; Icon Button Dropdown padding 8 / 12 / 12 / 16; field text inset 12 / 16 / 16; Menu redrawn (md menu, sm items, square Start Box, End Box with plain-text shortcut + reserved check, sizes 32 / 40 / 48, arrow keys); new: field parts Unit / Prefix / Suffix / Shortcut / Country (Phone Field in Sign up), Select (check under the chevron), Avatar · Avatar Item · Avatar Group, Tag, Chip (Filter group with one Tab stop + arrows, Input chips, Clear all), Badge (cut on icons / avatars), Keyboard Key (⌘K / Ctrl K focuses the header search). Workspace uses them: badge on notifications, avatar with ring, side nav counts, filter chips, category tags (dot), Status Select, Budget with Unit, Estimate with Suffix, Owner item, Team group, Labels input chips.

Rule (Augustin, 13 Dec): test pages are not for looking good, they feed the build. Each finding below says where it goes.

## Decided (written into the decisions)
| Finding | Where it goes | Status |
|---|---|---|
| Same size name = same text size: Medium 14, Large 16, every component. Checkbox / Radio / Switch move up one name. | 015, 016 amended; index rule (Typography) | ✅ Figma done 13 Dec 18:50 (Components + Examples, CHANGELOG in PR #28). ✅ 5 contracts re-extracted 19:05 |
| Table and list rows: no radius, selected row = tint only. | index (Shape), 008 `none` | apply when Table / List Item are built |
| Nested radius computed from the container, not fixed: Side Navigation items = pane xl − 8; Menu items md − 4 = sm (019, 13 Dec). The container's padding must be equal on the corner's sides (side nav had 16 top / 8 sides → nothing lined up). | index (Shape) | Side Navigation when built; the build computes inner radii per preset (008) |
| A field without a visible label (header search) keeps the field's box sizes and icon boxes. In the page the icon box fell back to 16 instead of 32 (icon 4 px from the edge and from the text). | index (Fields) | code: field size lives on the field box, not only on the labelled wrapper |
| Density does not change component sizes yet (parked). The page first used `size/control/default` (40 → 32 in Compact) for fields and buttons: wrong. | index (Space and size) | when density wiring is designed |
| **Label weight stays 600.** Smoothing was the fix (Augustin, Work 039 §1). | 017 | ✅ 13 Dec, nothing to change |
| **Field size guideline:** Medium by default; Large when the form is the page's only job (sign up, log in, checkout, one question) or touch-first; Small in dense places (Work 039 §2). | 017 amended; text-field / select docs | ✅ 13 Dec, PR #31 |
| **Code Field digits follow the field rule:** 14 / 14 / 16 (was 14 / 16 / 18) (Work 039 §3). | 023 amended | ✅ Figma done 13 Dec, contract re-extracted, PR #31 |

## For the code build (no decision needed)
- **Text smoothing:** base styles set `-webkit-font-smoothing: antialiased` + `-moz-osx-font-smoothing: grayscale` (Mac only). Geist 600 looked far too heavy without it, mostly in dark. Augustin: "font looks much better".
- **Touch:** 40 px controls need a 44 px touch area (`size/target/min`) and 16 px field text on touch screens (017). Not in the test page yet.
- **Font stacks:** done in the 13 Dec token build (006 amended).
- **Shadows:** `elevation/*` not exported; the page computes them from 004 (2 px halo + key, offset = half blur, blur 4 / 16 / 32).
- **State layers** in CSS: `background-image: linear-gradient(color-mix(in srgb, currentColor 8% / 16%, transparent) 0 0)` on top of the fill — one rule for every component, no extra element.
- **Borders inside (rule A):** `box-shadow: inset 0 0 0 1px` / `2px` for focus-within; focus rings = `outline` + `outline-offset` (follows the radius in current browsers).
- **Equal space in fields (14 Dec):** in CSS it's `calc((field height − item height) / 2 − 4px)` on the Prefix / Suffix / keys, with the field's own 4 px padding. Shortcut hides with `:focus-within` and `:has(input:not(:placeholder-shown))`.
- **Badge cut colour:** the page passes the surface colour as `--cut` (header on the frame uses the frame colour). Same open question as in the roadmap (cut on raised / recessed surfaces).
- **Flags:** the page draws simple flags with CSS gradients (placeholder); code uses `flag-icons`.

## Tokens missing from `ds77.css`
Fixed by the 13 Dec export: `radius/joined`, `radius/focus/joined`, `body/xs`, `border/focus/default` + `/on-solid`, accent icon / border. Still check: `link/*` styles and elevation shadows in code. Keyboard Key height 20 / 24 has no token (decided: number).

## Open (Augustin to decide, when the component comes)
- **Banner in a pane corner:** pane xl 16 − padding 16 = 0 < xs → banner keeps its own radius (lg). Correct per 008; revisit if it looks wrong.
