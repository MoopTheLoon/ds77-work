# Material 3 Design Kit — audit (6 Dec 2026)

Source: Augustin's copy of the Material 3 Design Kit (Community), https://www.figma.com/design/j2f4Z1QuFdlI4ITavjjTjr. Read with the Plugin API. Material is a reference, not a source of truth; DS:77 must not clone it.

## Buttons
- One set per colour style: `Button` (filled), `Button - tonal`, `- outline`, `- text`, `- elevated`. ✅ DS:77 does the same (one set per emphasis).
- Props: Label text, Show icon (leading only), Icon (swap), Show focus indicator, `Type` = Round / Square, `Size` = XSmall / Small / Medium / Large / XLarge, `State` = Enabled / Hovered / Focused / Pressed / Disabled.
- Default variant: Small (40). ✅ DS:77 Medium 40.
- Sizes and text: XS 32 label/large 14/20 icon 20 · S 40 label/large 14/20 icon 20 · M 56 title/medium 16/24 icon 24 · L 96 headline/small 24/32 icon 32 · XL 136 headline/large 32/40 icon 40. **Icon = text line height at every size** ✅ (DS:77 rule).
- State layers: hover 8%, **pressed 8%** (relies on the ripple), focus 10%. DS:77: 8 / 16 (no ripple) — deliberate.
- Focus indicator 3 px. DS:77 2 px + 2 px offset (AAA area) — deliberate.

## Icon buttons
- `Icon button` (filled), `- tonal`, `- outline`, `- standard`. Width Narrow / Default / Wide. No dropdown width (menus use Split button / menu button). DS:77 adds Dropdown — deliberate.
- Icon sizes: XS 32 → 20, S 40 → 24, M 56 → 24, L 96 → 32, XL 136 → 40. At 40 the icon is one step bigger than in the button. DS:77 keeps button and icon button equal — deliberate (013).
- Widths (XS / S / M): narrow 28 / 32 / 48, wide 40 / 52 / 72. DS:77 uses one control size down / up (tokens) — deliberate.

## Toggles
- **Separate components:** `Toggle button` (+ tonal, outline, elevated) and `Icon button togglable` (+ tonal, outline, standard), `Selected` = False / True, `Icon (selected)` swap. Normal buttons have no Selected. → DS:77 decision 014 follows this (Toggle Button, Icon Toggle Button).
- Colours in the current kit: filled off = surface container + **grey icon**, on = primary; tonal off = secondary container, on = **solid secondary**; outlined off = border, on = inverse surface; standard off = grey icon, on = primary icon.
- Shape morph: a Round toggle becomes square when selected (and the reverse). Possible extra cue for DS:77 later.

## Selected elsewhere
- Filter chip, segmented button, list item, navigation pill: **secondary container** tint (+ check on chips / segments). Tabs: primary label + indicator. ✅ DS:77 rule: selected tint + one extra cue.
- `Selected` = True / False everywhere (chips, tabs, nav items, list items, switch, radio).

## Next components
- **Checkbox:** one set, `Type` = Unselected / Selected / Indeterminate / Error unselected / Error selected / Error indeterminate × 5 states. No checkbox group component (groups are list items).
- **Chips:** Assist (action), Filter (selectable), Input (removable value, avatar / icon), Suggestion; Style Outlined / Elevated; Dragged state. No read-only tag (Carbon has one).
- **Lists:** list item with leading / trailing slots (icon, avatar, image, checkbox, radio, switch, icon button, text), `Selected`, states incl. Dragged; density variants (0 / −2 / −4).
- **Switch:** `Selected` × 5 states × optional icon. **Radio:** `Selected` × 5 states.
- **Navigation:** nav items with Selected, State, Badge (none / small / large).
- **Badges:** Small (dot) / Large (number).
