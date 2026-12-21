# 017 — Field (Text Field, Password Field, Search Field, Text Area, Phone Field)

**Approved:** 7 Dec 2026 by Augustin. Work page: "✅ 017 · Field — outline + background/input, 14 text, action = sm". Components page: "Text Field".
**Amended:** 20 Dec 2026, afternoon (049) — **every field's label is now the shared Field Label**, nested and exposed (Text Field, Text Area, Select, Code Field; Password Field and Phone Field through Text Field; Checkbox Group and Radio Group use it as their legend). The fields' `Label`, `Show Requirement`, `Requirement` props moved onto it (Figma breaking change; code props unchanged). Field Label `State` Disabled is set in the fields' Disabled variants. **Large fields: label 16** (Field Label Large, the same-size rule; was 14). PR #68.
**Amended:** 20 Dec 2026 (Work ✅ 087, decision 049) — requirement text **"• Optional" / "• Required"** (dot + word, `text/subtle`) in every field (the password rule text is not a requirement). New shared **Field Label** part (label, requirement, info icon → Rich Tooltip, description) and **Input Group** (add-ons joined 2 apart). Password strength empty segments = the level's tint (052). PR #66.
**Amended:** 16 Dec 2026 (Work "✅ 054", O1) — `.Keyboard Key` gets `Style` Filled (default) / **Outline**: no fill, 1 px `border/default` drawn inside (takes no space), Disabled `border/disabled`; normal surfaces only. Outline for keys in running text and docs; Filled stays the default in fields and tooltips. (K1 "bordered" was rejected as *the* look on 14 Dec; Outline is now a second look next to Filled.)
**Amended:** 15 Dec 2026 — Phone Field rules confirmed by Augustin: Disabled keeps the flag in colour (it identifies, it doesn't act); Read-only hides the chevron (nothing to open). `.Keyboard Key` gets Size Extra Small (16, for Tooltip) and Surface On Solid (005 on-solid family).
**Amended:** 14 Dec 2026, 00:45 (Work "✅ 047" + "✅ 048") — **the fields are finished.** New types: `.Field Start` **Unit** and **Prefix**; `.Field End` **Unit**, **Suffix** and **Shortcut**. New private part **`.Keyboard Key`**. **Prefix / Suffix are part types now, not text props** (Figma can't move a prefix only when no start part is shown): a Prefix can't sit next to a start icon, a Suffix can't sit next to an end button. Country holds the dial code (Phone Field's "+33" moved there, same look). `Show End Action` → **`Show End`**. **In-field placement rule:** icons in a square box (icon 8 / 12 / 12 from the edge, like an icon button); buttons with text in a box (the hover area); **Prefix, Suffix and keys at equal space = (field height − item height) / 2 → 6 / 10 / 12**; the value text stays at 12 / 16 / 16. Accepted: a Prefix no longer lines up with the values of the fields above and below.
**Amended:** 14 Dec 2026, 00:20 (Work "✅ 041" B + "✅ 044" D) — **start and end are private parts with a Type**: `.Field Start` (Icon, Country, Avatar, Spinner) and `.Field End` (Button, Spinner). Only these types; size and state follow the field. **Phone Field is a wrapper of Text Field** (Start = Country). `.Inset Icon Button` Dropdown padding 4 / 8 / 8 (013 rule).
**Amended:** 13 Dec 2026 late (Work "✅ 033" §5, option A) — Phone Field: country button inside the field. `.Inset Icon Button` gets `Width` Default / Dropdown. New `Flag` part.
**Amended:** 13 Dec 2026 (Work "✅ 039") — `Start Icon` variant replaced by a `Show Start` boolean (Text Field 36 → 18 variants, Select 42 → 21); same positions. New "Which size" guideline.
**Amended:** 9 Dec 2026 (Work "✅ 024") — Search Field `Shape` Default / Round and `Button` = Inside (Google-like); `.Inset Icon Button` gets `Shape` Default / Round.
**Amended:** 8 Dec 2026 (Work "✅ 022") — layout C, `Start Icon` variant, icons 16 / 16 / 20; Text Field = master, Password = wrapper, Search = its own component. Old version archived (Components page "🗄 Archive — Text Field v1", Work "🗄 017").
**Amended:** 7 Dec 2026 (Work "✅ 018") — the in-field button is a separate shared component `.Inset Icon Button` (Components page "Shared"), not Icon Button. Not fully satisfying: revisit later. `.Message` moved to "Shared"; Checkbox Group and Radio Group use it.

## What
- **Names:** "Field" = anything with a label. Text Field, Password Field, Search Field, Text Area, Phone Field. Hidden parts: `.Requirement`, `.Strength Meter` (page "Text Field"); shared `.Help Text`, `.Inset Icon Button`, `.Field Start`, `.Field End`, `.Keyboard Key`, `Flag`, **Field Label** (page "Shared").
- **Anatomy:** **Field Label** on top (never floating: label + requirement in words **"• Optional" / "• Required"**, mark whichever is rarer, never a lone "*"; optional info icon and description) · input · **Help Text below the input** (amended 7 Dec). Small / Medium fields use Field Label Medium (14), Large uses Large (16); a disabled field sets Field Label State Disabled.
- **Help Text = one shared part `.Help Text`** (page "Shared"): Type Neutral / Error / Warning / Success / Info, Message, Show Icon, Show Message, Show Counter, Counter. An error replaces the help text in the same place (Spectrum, Carbon, Material). In a field the error icon is already in the field, so the error line has no icon (Spectrum); in groups it keeps its icon. Text `body/xs` 12/16, icon 16 (line height rule). The counter sits on the same line, right, same size; it can show without a message (Show Message off). Used by every field and by Checkbox Group and Radio Group.
- **Placeholder:** optional, an example only, never the label. `text/subtlest` (6.5:1 light, 7.4:1 dark; Carbon's 2.6:1 fails AA). Prefix / suffix stay `text/subtle` (part of the value). **A fixed unit or currency (€, kg, %, https://) is a Prefix / Suffix** (a part type since 14 Dec); one that can change is a **Unit**. A separate choice or action next to the field (protocol, currency list, Copy) is an **Input Group add-on** (049).
- **Sizes = control heights:** Small 32 · Medium 40 (default) · Large 48. Padding left 8 / 12 / 16.
- **Which size (13 Dec):**
  - **Medium** by default: apps, settings, forms among other controls, desktop.
  - **Large** when the form is the page's only job (sign up, log in, checkout, one question), or on touch-first screens.
  - **Small** in dense places: toolbars, tables, filters.
  - Not a reason for Large: iOS zoom. Web code already sets 16 on touch screens (below).
- **Text inside:** 14 (body/sm) in Small and Medium, 16 (body/md) in Large. Want 16? Use Large. A `Text Size` property only if a real case shows up. Code Field follows the same rule (023).
- **iOS zoom:** web code sets field text to 16 on touch screens (one CSS rule). Not in Figma, not a token, not a mode.
- **Look:** outline 1 px `border/input` (3:1) · fill `background/input` (= `surface/raised`: white in light, raised grey in dark) · radius `radius/md` (like buttons).
- **States:** Rest · Hovered (`border/strong`) · Focused (2 px `border/focus`, brand; focus = active, no pressed) · Error (`border/danger`, icon in the field, message always) · Disabled (disabled look, label greyed too) · Read-only (`background/neutral/subtle`, no border, full-contrast text, can be selected and copied).
- **Success:** message only. No green border, no icon in the field.
- **Messages:** Error, Warning, Success, Info; each has an icon (never colour alone), except an error inside a field (the field shows it).
- **Inside the field (8 Dec, solution C; amended 13–14 Dec):** right padding always 4. The value / placeholder sits in a box with 4 px padding. Result: text alone at 12 / 16 / 16 from the edge; with a start part, the part is 4 from the edge and the text follows 4 px after it (32 / 40 / 48 with an icon). **Icons 16 / 16 / 20 = the icons of a Button / Icon Button of the same height**, including the in-field button. Value and placeholder: one line, truncated.
- **Start and end = parts with a Type (14 Dec, Work ✅ 044 D, types added in ✅ 047 / ✅ 048):**
  - `.Field Start` Type: **Icon** (`icon/subtle`), **Country** (`.Inset Icon Button` Dropdown + `Flag`, then the dial code: `Dial Code`, `Show Dial Code`), **Unit**, **Prefix**, **Avatar** (Extra Small / Small / Medium, the avatar box = the icon box), **Spinner**. `.Field End` Type: **Button** (`.Inset Icon Button`), **Unit**, **Suffix**, **Shortcut**, **Spinner**. Each × Size (Small / Medium / Large) × State (Default / Disabled / Read-only).
  - Shown with `Show Start` / `Show End`. People pick the Type on the field (exposed part); the field sets the size and state, so they always match.
  - **Only these types** (Augustin): nothing else goes in a field. A new type is added to the part first, in all 3 sizes.
  - **Placement (14 Dec):** icons in a square box (at least 24 / 32 / 40, no padding, centred): the icon lands 8 / 12 / 12 from the edge, like an icon button. Buttons with text (Country, Unit) in a box: the box is the hover area. Things with a visible shape (key, avatar, hovered button) and Prefix / Suffix: **same space on every side = (field height − item height) / 2 → 6 / 10 / 12.** Centring, not tokens (Figma: field padding 4 + 2 / 6 / 8).
  - **Unit (Work ✅ 047):** a short choice inside the field (currency at the start, unit at the end). Built like Country with text: `text/subtle`, chevron, padding 4 / 8 / 8, gap 4, radius sm. **Symbol by default (€), code as an option (EUR)**; the menu (019) shows symbol + code + name ("€ EUR · Euro") because symbols are shared ($). Can't change → Prefix / Suffix, no chevron. Read-only: no chevron, looks like a Prefix. Disabled: greyed, chevron kept. Code: a button with aria-label "Currency: Euro", or a select next to the number.
  - **Shortcut (Work ✅ 048):** `.Keyboard Key`, one key per key (⌘ K), 4 apart, optional "+" (`text/subtlest`, `Show Plus`), up to 3 keys (`Show Key 3`). Equal space on top, bottom and right. Hides when the field has focus or a value (only a hint). Code: `<kbd>` hidden from screen readers, `aria-keyshortcuts` on the input. Menus keep plain-text shortcuts (019).
  - **`.Keyboard Key`:** `Style` **Filled** (default: `background/neutral/default`, no border, like shadcn Kbd) or **Outline** (16 Dec: no fill, 1 px `border/default` inside, Disabled `border/disabled`, normal surfaces only), text `text/subtle`, radius `xs` (smallest elements), 20 / 20 / 24 tall, text 12 / 12 / 14, padding 4, at least square. Not a button. Extra Small (16) and Surface On Solid (`background/neutral/on-solid-subtle`, text `text/neutral/on-solid`) are for Tooltip (15 Dec). Outline for keys in running text and docs; Filled in fields and tooltips.
  - Why not a slot or a swap (tested 13 Dec): a slot takes anything and what you put in keeps its old size when the field changes size; an instance swap shares one default for every size. Material's kit avoids the problem with one field size only.
- **`Show Start` boolean (13 Dec):** in Figma, a "Main" frame wraps text, status icon and end with padding 4 / 8 / 8, and the input gap is −4 / −8 / −8. A hidden start drops its gap, so the text lands at 12 / 16 / 16; shown, it lands 4 after the part.
- **Icon next to a line of text (help text, requirements):** the normal rule, icon = line height, no wrapper; top-aligned so it stays on the first line when the text wraps.
- **In-field button = `.Inset Icon Button`** (show/hide password, clear, calendar): 24 / 32 / 40 in Small / Medium / Large, 4 px from the edges, Ghost look (hover 8 %, pressed 16 %), focus ring inside the button. Disabled: `icon/disabled`. Status icons (error) are not buttons.
- **Rule: Icon Button is for buttons that stand alone. A button that lives inside another control (field; later tag, chip, select) is `.Inset Icon Button`**, built to the nested rule. It uses the same tokens as Icon Button, so token changes reach both.
- **`.Inset Icon Button` Width:** Default (square) or **Dropdown** (icon + chevron `expand_more`, hugs, gap 4). Dropdown padding follows the Icon Button rule (013): the icon inset rounded down to a token = 4 / 8 / 8 → widths 44 / 52 / 60. The icon can be swapped for a `Flag`.
- **Nested corners:** inset button radius = field radius − 4 = `radius/sm` in every preset (Default 8−4, Rounded 12−4, Sharp 0).
- **Density:** never changes padding inside a control. It only picks the default size (Medium / Small) and the gaps between things.
- **Label weight:** stays 600. The "too bold" look came from missing font smoothing in code, now fixed (13 Dec).
- **Password Field:** wrapper of Text Field; show/hide action, optional strength meter (Segmented Bar, 044: empty segments = the level's tint, 052), optional requirement list that updates as you type: a `Rules` slot (preferred instance `Requirement`), shown with `Show Rules`.
- **Search Field:** no visible label → needs an accessible name. Clear action when there is a value. Own component: Size × Shape (Default / Round) × Button (None / Inside / Icon / Text) × State. Round = `radius/full` on the field, Clear and the search button. **Button = Inside** (9 Dec): the search icon becomes an `.Inset Icon Button` that submits, circle only on hover (Google). Needs the label "Search"; Enter still submits.
- **Phone Field (14 Dec): wrapper of Text Field**, like Password Field: Show Start on, Start Type = Country (flag button + dial code, `text/subtle`, 4 after the button and 4 before the number). A Text Field change reaches it. The country button opens a Menu of countries (019), with search when the list is long. **Disabled: chevron `icon/disabled`, the flag stays in colour** (a picture that identifies, confirmed 15 Dec). **Read-only: no chevron** (nothing to open, confirmed 15 Dec). Code: one `input type="tel" autocomplete="tel"`, country from the locale, pasting "+33…" switches it, store E.164.
- **Flag:** sizes = Icon (16, 20) so it swaps with an icon; picture 4:3, `radius/xs`; Figma shows a placeholder, code loads the real image (never emoji: Windows doesn't show them). Library from `flag-icons` (MIT) later.
- **`.Inset Icon Button` Shape:** Default (`radius/sm`) / Round (`radius/full`), same names as Icon Button.
- **Text Area:** same parts; resize handle = the browser's corner grip (two short diagonal lines), `Show Resize Handle` off by default; counter on the right of the help line.

## Why
- Top label, no floating label, no placeholder as label: GOV.UK, NN/g, Carbon, Atlassian.
- 32 / 40 / 48: Carbon text input sizes; same names as buttons.
- 14 inside: Carbon and Atlassian; 16 everywhere (Material) felt big. 16 on touch only to stop iOS zoom.
- Size guideline: Carbon (Medium default, Large for spacious forms, Small for dense UI) and Atlassian (compact in tables).
- Lighter field in dark: Carbon, Material Filled, Apple. Dedicated input token: Atlassian.
- Read-only must not look editable: Carbon read-only pattern.
- Success without green border: Atlassian and Carbon.
- Separate in-field button: Spectrum keeps clear / in-field / close buttons apart from its normal buttons.
- Boolean instead of variant: a hidden layer drops its gap, so a negative gap gives the same two paddings.
- Phone Field A: compact and common (Stripe, Revolut). Wrapper: one field to maintain.
- Parts with a Type: the only Figma build that keeps size and choice in sync and limits what goes in (Work 044 tests). In code, most systems take any node (Fluent `contentBefore`, MUI adornments, Atlassian `elemBeforeInput`); DS:77 limits it on purpose.
- Equal space for things with a visible edge: the eye measures the edge of a filled key, not where its text starts (Work 048). Augustin chose equal space for Prefix / Suffix too (Work 047).
- Keyboard Key filled, one key per key: shadcn Kbd; Vercel and Raycast fill, GitHub and Linear border. Outline O1 (Work 054): quiet, from the border family; reads well inside a sentence.
- "• Optional" (20 Dec, L1b): a dot keeps the requirement quiet and separate from the label without brackets.
- One shared Field Label (20 Dec): one label for every field and group, so info icon, description and disabled look come for free everywhere.

## Rejected
- Field layouts Previous, A, B, B2, B3, B4, B4 · 8, D (Work "✅ 022", draft 018). A base `.Field Box` with a slot.
- Icons in button-size boxes + text box with its own padding.
- Help text above the field (GOV.UK).
- Help text at 14.
- Fill options: transparent; recessed in dark.
- Personality tests: soft filled, pill, brand-tint focus, label inside the box, underline only.
- Grey fill + border (G); dashed read-only.
- A Platform variant or variable mode for 14 / 16.
- Field as a container with computed inner radius.
- In-field button: overrides on Icon Button; a `Placement` variant on Icon Button; Icon Button 24 everywhere; a variable collection / mode for context.
- Label weight 500 (Work 039).
- Phone Field B (Select + field joined) and C (two fields): Work 033 §5. Phone Field as its own copy of Text Field (Work 041 A).
- Start / end as a slot or an instance swap (Work 044, tested).
- Unit: code in `text/default` (A), symbol only (C) (Work 047). One "Dropdown" type for Country and Unit (Country also sets the dial code).
- Keyboard Key: bordered (K1) as the only look, plain text (K3), one key per shortcut (S2); radius `sm`; key inside a 4 px box (looked squeezed: 8 from the edge vs 16 for text) (Work 048).
- Keyboard Key Outline O2 (`border/strong`: heavy next to text) and O3 (keycap, 2 px bottom: a skeuomorphic detail no other part has) (Work 054).
- Prefix / Suffix kept as text props with equal space only in code; Prefix / Suffix at the text edge (Work 047 / 048).
- Requirement "(optional)" in brackets (until 20 Dec). A 14 label on Large fields (until 20 Dec).

## Consequences
- New Foundations token `background/input` (alias `background/surface/raised`).
- Components file has a "Shared" page for parts used by several components.
- ⚠️ Breaking in Figma: 13 Dec `Start Icon` variant → `Show Start`; 14 Dec start icon → `.Field Start` (existing start icons reset to the default glyph); Phone Field's own text properties gone (set them on the nested Text Field); 14 Dec Text Field `Prefix` / `Suffix` props gone (use Start Prefix / End Suffix), `Show End Action` → `Show End`; **20 Dec label props moved to the nested Field Label** (instances in the Components file kept their values; other files: set the label again on the Field Label).
- Before the first Components publish: check that private parts still update in other files.
- Later: Number stepper, Date picker, Chat input (separate component). Revisit the in-field button logic.
