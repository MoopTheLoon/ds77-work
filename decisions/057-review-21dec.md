# 057 — Review of 21 Dec: content, lists, tables, editor

**Approved:** 21 Dec 2026 by Augustin (Work ✅ 110, 111, 112, 113, 116, 118, plus review messages). Built in Components (PR #79, #80, #81). Amends 056.

## Decided
- **Stat, Metadata List, Citation (110):**
  - Stat: Medium / Large, change, sparkline.
  - Metadata Row + Metadata List: Plain / Divided.
  - Citation: Inline Code shape. Citation Source: number, title as a link, domain.
- **List Item nesting (107, amends 056):** a "Level 2" option. The indent is as wide as the Start box, so with the row gap a child lines up with its parent's label. One level only.
- **Headings (112 B):** List Heading and Nav Heading have 8 below.
- **Past days (113):**
  - P1: past days you can pick (reports) are subtle, with hover.
  - P2: days you can't pick (delivery) are Disabled and struck through.
- **Data Table selection bar (116 B3):**
  - No fill, 1 px divider below.
  - Clear = Icon Button before the count; secondary actions = Icon Buttons with a Tooltip; the main action stays a Button.
  - Selected rows get a hover (Table Row "Selected Hovered").
- **Rich Text View (118):** every Markdown part uses a DS:77 component.
  - Tables: Table Header Cell + Table Cell, no outer box.
  - Footnotes: Citation + Citation Source.
  - Definition lists: Metadata List.
  - Highlight: warning background + default text.
  - Prose lists stay plain text.
- **Rich Text Editor + Comment Box (111):** E1 fixed toolbar, plus E2 extras (bubble on selection, "/" blocks, "@" people); M1 Comment Box. Layout reworked in 119 (open).
- **Code Block (review 04:33, 11:08):**
  - One variant: no header or language label, no outline, no line numbers.
  - Syntax colours S1.
  - Copy always visible, top right, in its own column. With one line it's centred.
- **Combobox (106 review, 117):**
  - At rest: one line + "+N more" (screen readers hear what it hides).
  - Focused: up to 3 lines, then scrolls (F2).
  - Menu: Select all, separator, options, separator, Clear all + Done (D1).
- **Footnotes:** no ↩ back link. Citation looks the same in the text and in the list.
- **Markdown task lists (review 04:33):** checkboxes use Checkbox Group spacing, not loose prose spacing.
- **Code font:** GT Flexa Mono (already 006; Figma shows Geist Mono until the font is installed).
- **Button:** State Loading (same width, spinner, aria-disabled, never disabled).

## Open on 21 Dec, all closed on 22 Dec
- Small markers → 059. Code Block and code colours → 060, 024. Combobox, chip 24, menu separators → 061. Past days → 062. Editor toolbar, Comment Box → 063.

## Parked
- **Calendar / Date Picker (review 04:37):** a way to jump to a year or month; use the native picker on phones.
