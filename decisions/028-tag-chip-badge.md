# 028 — Tag, Chip, Badge

**Approved:** 13–14 Dec 2026 by Augustin (Work ✅ 045: "A", "ellipsis is good", "groups are great", "C1", "sizes look good", "T3", "go with S2").
**Amended:** 19 Dec 2026 by Augustin (Work ✅ 075 B: "option B for both") — **Badge anchor rule:** on an icon button or avatar, the badge centre sits on one point of the host: the icon's top-right corner (Icon Button), the picture's edge at 45° (Avatar; bottom-right kept for presence). Same look at every size; code positions from that point, no numbers per size. PR #59.
**Amended:** 18 Dec 2026 by Augustin (Work ✅ 073, 024 amended) — **category Tags use accent colours only**: `Colour` = Grey (was Neutral, now `…/accent/grey/…`), Brand (new, `…/accent/brand/…`) and the 12 hues. 36 Brand variants added. PR #58 (code value `neutral` → `grey`).
**Amended:** 17 Dec 2026 by Augustin (Work ✅ 058: "option 1", "add this to the tag … keep the decision parked on how to handle statuses") — **Status Tag gets `Type` Static / Dropdown**: the whole tag is a menu button to change a status in place (like Atlassian's lozenge dropdown trigger), chevron inside, not a separate button. **How statuses are handled across components stays parked** (status icons in chips, filter chips with a chevron): rules to write later.
**Amended:** 17 Dec 2026 by Augustin (Work ✅ 057: "go for option 1", "P1") — **a Tag can link to a page about itself** (blog category, topic page): it gets `State` Rest · Hovered · Pressed · Focused. Reopens "no link tags". Rest = the static Tag, unchanged.
**Amended:** 16 Dec 2026 by Augustin (Work ✅ 053: "keep S1", "C2 for Figma and C3 in code") — Badge stays one size (Count 16 / Dot 8; bigger sizes parked). **The cut takes the colour of the surface it sits on** (`surface/background/default`, Surface collection, 030), not the page colour; in code it is a real hole (mask).
**Amended:** 15 Dec 2026 by Augustin (Work ✅ 052: "g1") — **status tags built as their own Figma set, "Status Tag"** (Figma can't mix the category colours and the 7 tones in one set; code may still say `Tag kind="status"`). One drawing: Emphasis Subtle / Bold × Size; the Tone mode picks colour **and** icon (`tone/icon/name`, 029). The icon is **fixed per tone, no choice** (was "changeable within the set"): Neutral `circle` · Brand `progress_activity` · Info `info` · Success `check_circle` · Warning `warning` · Danger `error` · Discovery `star`.
**Amended:** 14 Dec 2026 00:30 by Augustin (Work ✅ 049: "X1, I2") — sizes named by height with no text exception; icons in category tags. 00:42: a Filter Chip's check replaces its leading icon when on ("ok do that"). 00:53: "Clear all" = Link. 00:56: Badge `Show Cut` ("ok for show cut"). 00:59: Chip Group keyboard = one Tab stop, arrows inside ("ok").
**Built:** 14 Dec 2026 01:00–01:25 — Tag (Kind Category), Chip, Badge (+ Show Cut) in Figma + contracts. 15 Dec — Status Tag. 17 Dec — Tag `State` (468 variants); Status Tag `Type` + `State` (36 variants). 18 Dec — Tag Grey + Brand (504 variants). 19 Dec — Badge examples on the anchor rule.
**Sources:** Vitaly Friedman, "Badges vs. Pills vs. Chips vs. Tags" (static vs interactive); Carbon Tag (4 types, border = interactive, 18 / 24 / 32 for every type, 8 between, < 20 characters, ellipsis + tooltip); Atlassian Tag / Lozenge / Badge (tag = low-priority category, never status, max width 200, colour swatch) and Lozenge dropdown trigger; Primer Label / Token / CounterLabel; Fluent Tag / Interaction Tag / Badge / Counter Badge; Material 3 chips (32, corner morphing in Expressive; chip sets use a roving tabindex; filter chip with a dropdown arrow); WAI-ARIA APG keyboard interface (composite widgets: one Tab stop, arrow keys inside; menu button); Firefox Acorn badges (anchored to the icon's 24 box).
**Changes:** 026 D4 — Tag stays in the Tone list (only `Kind = Status` uses it); Badge is counts and dots only. 006 / index — size scale gets an **Extra Small** step (24 / 12).

## What

### Three components (T3, like Primer)
1. **Tag — static by default.** No border. `Kind`:
   - **Category:** accent colours only (024, 18 Dec): Grey (default), Brand and the 12 hues. Colours carry no meaning. **Leading visual (I2): None / Icon / Dot.**
     - Icon: any glyph **except the status set**; takes the tag's colour (`icon/accent/<hue>/default`).
     - Dot: `background/neutral/default` fill + 8 px dot in `background/accent/<hue>/solid`, for when the colour itself means something (projects, calendars, epics).
   - **Status (Figma set "Status Tag", 15 Dec):** Tone colours (7 modes: Neutral, Brand, Info, Success, Warning, Danger, Discovery), **icon always, one fixed glyph per tone** from `tone/icon/name` (circle · progress_activity · info · check_circle · warning · error · star). Colour alone is not enough (WCAG 1.4.1); the status icon is also what tells a status from a category. Emphasis Subtle (default) / Bold (solid, for the one status that must stand out).
     - **`Type` Static (default) / Dropdown (17 Dec, Work 058 option 1):** Dropdown = the whole tag is a menu button that changes the status in place. Chevron (Icon `expand_more`, `expand_less` when open) after the label; chevron side padding = icon side padding (4 / 8 / 12, dropdown rule). `State` Rest · Hovered · Pressed · Focused · Open: state layer in the tone's text colour (8 / 16 %), Focused = hover + ring, Open = pressed look + chevron flips. Menu = our Menu, every status with its icon in the Start Box and a check on the current one. Keyboard: APG menu button (Enter / Space / ↓ open on the current status, Escape closes and returns focus); name "Status: Blocked".
     - The chevron is **not a separate button**: one action, one target, one Tab stop. A second action on the tag (e.g. filter by this status) would need a split with an `.Inset Icon Button`: not built, decide first.
   - Contract + lint: a category tag may not use a status glyph.
   - **Clickable Tag (17 Dec, Work 057, P1):** a category Tag that **opens a page about itself** (blog category, topic page). `State` Rest · Hovered · Pressed · Focused on the Tag set: Hovered / Pressed = state layer in the tag's own text colour (`opacity/state/hovered` / `pressed`, `radius/sm`); Focused = hover + focus ring 2 px, 2 px outside (`radius/focus/sm`). No border, no underline: the context (an article, a list of posts) says it's a link. Code: give the Tag an `href` → `<a>` with states; without it, a `<span>` with none.
     - It never runs an action (Chip or Button) and never toggles (Filter Chip).
     - **Never mix clickable and static Tags in the same group or row** (they look the same at rest): put the static information elsewhere (Status Tag, text).
     - Target ≥ 24 (AA) at Extra Small, 44 on touch with invisible padding (AAA).
     - Status Tags never link; their only interactive form is Dropdown.
2. **Chip — interactive, bordered.** `Type`:
   - **Filter:** on / off like a checkbox; on = the selected look (014) + check icon. **The check replaces the leading icon** (like Material; "on" is already shown by tint, border colour and the check).
   - **Input:** a value someone added; remove button = `.Inset Icon Button`.
   - No Action chip (a small Button does it). Filtering by status = a Filter Chip carrying the status icon; the chip itself stays neutral.
3. **Badge — a count or a dot**, always on or inside another component (icon button, avatar, tab, chip, menu item). Round, 16 tall (count) / 8 (dot), one size next to every control (S1, 16 Dec). Danger solid = "needs you", Neutral = plain totals. Screen readers get the meaning from the parent ("Notifications, 3 new"). **`Show Cut`:** a 2 px ring behind the badge when it sits on top of an icon or avatar, so it never blends into the picture (like Avatar's cut); off when it sits after a label. The ring uses `surface/background/default` (030), so it matches the surface the badge sits on; in code it is a real hole (mask). **Position (19 Dec, Work 075 B):** centre on the icon's top-right corner (Icon Button) or on the picture's edge at 45° (Avatar).

### Shape (S2)
- Tag: `radius/sm`. Chip: `radius/full` in every state (off, on, input). Badge: `radius/full`.
- Why: in context (Work 045 shape test) chips with button corners (S3) looked exactly like the "Sort" / "Open" buttons beside them; the morph (S4) helped only the chip that is on and would commit every selectable control to a morph rule.

### Sizes — named by height, like buttons and fields (X1, amended 14 Dec)
**Same name = same height = same text, everywhere. No exception.**

| Size | Height | Text | Icon | Tag | Chip |
|---|---|---|---|---|---|
| Extra Small | 24 `size/control/2xs` | 12 `label/sm` | 16 | ✅ default | — (too small to tap) |
| Small | 32 `size/control/sm` | 14 `label/md` | 16 | ✅ | ✅ default |
| Medium | 40 `size/control/md` | 14 `label/md` | 16 | ✅ | ✅ |
| Large | 48 `size/control/lg` | 16 `label/lg` | 20 | only if needed | ✅ |

- Extra Small is a new size name, not an exception: the 12 text step (`label/sm`, `body/xs`) on the smallest control height. Badge counts and Avatar Extra Small can use the same pair.
- Icons follow the icon rule (= line height, like buttons of the same height). (045 drew 12 px icons: wrong.)
- Padding: text side Extra Small 8 · Small 12 · Medium 16 · Large 24; icon side one inset step less (4 · 8 · 12 · 16); gap 4. Input chip: 4 from the edge to the remove button (24 / 32 / 40). Status Tag Dropdown: chevron side = icon side.
- Chips: tap area padded to 44 (`size/target/min`), 8 between chips. Small chips mostly on pointer screens; on touch, Medium or Large.
- No 20 px tag: no new token needed.

### Long labels
- One line, never wraps. Max width 200, then ellipsis; the full label in a **Tooltip** on hover and focus, always read by screen readers. Long labels are fine only when users write them.

### Groups
- **Chip Group:** one label for screen readers (like Checkbox Group), 8 between; **"Clear all" = a Link** after the chips (Link size = the chips' text: Small chips → Link Small), shown when one is on (Augustin, 14 Dec 00:53; size 17 Dec).
- **Chip Group keyboard (Augustin, 14 Dec 00:59 — the WAI-ARIA APG composite pattern, like Material chip sets):**
  - The group is **one Tab stop**: Tab enters it, the next Tab leaves it.
  - ← → (and ↑ ↓) move between chips; Home / End jump to the first / last; coming back, focus returns to the last chip used.
  - Filter: Space (and Enter) toggles the focused chip. Group = `listbox` + `aria-multiselectable="true"` + a label; chips = `option` + `aria-selected`.
  - Input: Delete / Backspace removes the focused chip; focus moves to the next chip, or to the field when none is left. Group = `grid`; the remove button sits inside the chip, labelled "Remove <label>", not an extra Tab stop.
  - A chip on its own (outside a group) is a normal Tab stop (`button` + `aria-pressed` for Filter).
  - Always: focus ring visible, focus never trapped (WCAG 2.1.1, 2.1.2, 2.4.3, 2.4.7).
- **Tag Group:** layout only, wraps, 8 in both directions. "+3" overflow later, not now. Clickable tags in a group: each is a link (one Tab stop each, like any list of links).
- Input chips inside a field belong to a future Combobox / Tag Input, not to Text Field start / end (044).

## Why
- Things you can act on must look different from things you only read (Vitaly, Carbon, Atlassian). Border + shape say it twice. **Exceptions kept small (17 Dec):** a category that links to its own page is a habit people know from blogs and news sites; a status that opens a menu is a habit from Jira, Linear, Notion, and its chevron says it. The "never mixed" rule keeps static and clickable tags from sitting together.
- Most systems have three jobs: static label, interactive chip, count / dot. Status and category share one anatomy, so one Tag with a Kind; counts sit on other components, so their own Badge.
- One size scale lets a tag and a chip sit in the same row and reuses existing control sizes; naming sizes by height keeps "same name = same text" true across every component.
- A fixed status icon per tone keeps a category with an icon from looking like a status, and a status from showing the wrong icon.
- One Tab stop per chip group keeps the page's Tab order short however many chips there are; arrow keys inside are the platform convention (APG).
- One badge size: Material 3 and Atlassian use one badge size for every control; a bigger dot matters mostly on big avatars (Avatar status, later).
- Badge anchor (19 Dec): the badge belongs to the icon or the person, not to the box around them, so it stays next to them at every size.
- Clickable Tag as a State on Tag (P1), not a second set (P2): one component, two looks that are the same at rest would only confuse.
- Status Dropdown on Status Tag (058 option 1), not a Chip with a chevron (option 2): in a list the status colour helps scanning ("Blocked" in red); one button with the chevron inside, like Icon Button Dropdown and Select (one action = one button).
- Accents only for categories (18 Dec): one list of colours with no meaning, all on the same ladder.

## Rejected
- **B:** one Tag with Type = Read-only / Dismissible / Selectable / Operational (Carbon): one name for static and interactive things.
- **S1** all pills (border is the only cue), **S3** chips with button corners (look like buttons), **S4** morph on selection (helps only the on chip; would set a rule for all selectable controls — still parked for Toggle Buttons / Segmented Control).
- **C2:** Tone on category tags (a green "Done" and a green "Gardening" would look the same).
- **T4:** Tag + Status + Chip + Badge (Atlassian): Status and Tag would share almost all their anatomy.
- Tag Small 20 (needed a new size token).
- **Small 24 / 12** (028 first version: "Small" meant 24 here and 32 on buttons and fields) and **X2** Small 24 / 14 (cramped, same naming problem).
- **I1** no icons on category tags (no file-type or topic icons, no colour dot); **I3** any icon on any tag (a category with a check reads as a status).
- Check next to the leading icon (two icons, wider chip).
- "Clear all" as a Subtle Button.
- A Tab stop on every chip (long Tab order; not the APG pattern for groups).
- Wrapping labels, Action chip.
- ~~Link tags~~ → allowed since 17 Dec as clickable Tags (Work 057). Rejected for them: a Chip that opens a page (heavier, loses the soft colours), a plain Link (loses the label), a separate "Tag Link" set (P2).
- Status in place (Work 058): the chevron as a separate icon button (one action doesn't need two targets).
- Status icon picked from a set (15 Dec, Work 052 G2 / G3): two places to set one thing, or a free choice.
- `new_releases` for Discovery: reads like a check.
- Badge cut in the page colour on every surface (Work 053 C1, 16 Dec).
- Badge on the box corner (Work 075 A: drifts from the icon on big buttons, off the circle on avatars) and on the rounded corner (075 C). The Material / Firefox count offset (further over the icon) hides half of a 16 icon.

## Open
- Badge S2 (20 / 10 from Large 48 controls and big avatars): parked (Work 053, 16 Dec).
- Status Tag Large (48): only if a real case needs it.
- **How statuses are handled across components (parked by Augustin, 17 Dec):** status icons inside chips (filter by status), a Chip with a chevron for filter bars (058 option 2), a Select with a status icon in forms (058 option 3), and whether the Tag / Chip split needs new rules. Write the rules later.
