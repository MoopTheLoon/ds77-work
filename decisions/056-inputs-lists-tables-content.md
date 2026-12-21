# 056 — Number Input, Dates, Combobox, List, Table, text content

**Approved:** 21 Dec 2026 by Augustin (Work ✅ 104, 105, 106, 107, 108, 109). **Built 21 Dec** in Components, PR #78, Figma version "Content, Number Input, List, Combobox, Dates, Table". 21 contracts.

## What
- **Number Input (104):** Style Inside (A, buttons in the box) / Joined (B, joined add-ons). − left, + right, value centred, Show Unit. Disabled button at min / max. No buttons = Text Input. Code: role spinbutton, ↑↓ / Page / Home / End.
- **Dates (105):** **Date Input** (DI1: one field, format in the help text, calendar button). **Calendar Day** (40, Today ring, Selected circle, range band, Outside, Disabled) + **Calendar** (C1: 12 around, ‹ month ›, Show Previous / Next). **Date Picker** Single (P1, Popover) / Range (P2: presets, two months, one-month paging, Cancel / Apply). Phones: Bottom Sheet, one month.
- **Combobox (106):** Single / Multiple. Multiple = Input Chips; not focused → "+N more" (Tooltip lists them); focused → all chips + typed text after the last one. List = Menu (groups, rich options, loading / recent / error, Select all with checkboxes). Phones full screen.
- **List (107):** **List Item** Small 40 / Medium 56 / Large 72, Look Flush / Rounded, states, Selected, Start / End slots, Show Divider. **List Heading.** **List** Divided / Card / Plain. Nesting, reorder, swipe = code (menu fallback).
- **Table (108):** **Table Cell** (Text, Number, Status, Avatar, Link, Tags, Progress, Checkbox, Actions, Custom slot) · **Table Header Cell** (Align, Sort) · **Table Row** (Compact 40 / Comfortable 56, Hovered, Selected) · **Table Header Row** · **Table Message Row** (Empty / Error / Loading) · **Data Table** (Outline / Flush; Toolbar / Body / Footer slots; Show Selection Bar). Density is a variant (no new token). Code only: resize, frozen, sticky, virtual scroll, drag. Phones → List Items.
- **Text content (109):** **Inline Code** (2 px gap from words) · **Code Block** (C1 header / C2 floating Copy) · **Blockquote** (Q1) · **Timestamp** (Relative / Short / Long, tooltip) · **Rich Text View** (every Markdown Guide element, rhythm 2× above / 1× below).

## Also
- Input Label Disabled variants now follow the Label property (bug).
- Button: State Loading (same width, spinner, aria-disabled, never disabled).

## Open
- Italic: Geist has no italic (parked).
- Next to draw in Work: Stat, Metadata List, Citation (Work ⏳ 110 drawn).
