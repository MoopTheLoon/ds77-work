# Open subjects: one at a time (from 21 Dec)

The only list of what's open. One subject at a time, in this order. A subject closes only when every step is ticked and Augustin has checked it. What changed and where: `change-ledger-21dec.md`.

**Steps for each subject:**
1. Copy Augustin's words (with time) and list every place the subject lives.
2. Check Figma.
3. Ask, or draw in Work.
4. Augustin decides.
5. Build in Figma.
6. Update contract, CHANGELOG, PR, and decision doc.
7. Update the test page.
8. Check with a screenshot plus the page check (0 errors, no empty block).
9. Augustin checks. Close.

## 0. Built, waiting for your look
- **List Item "Level 2"** (the indent, 11:54): a boolean on List Item in Components › List. Indent = Start box width, so a child lines up with its parent's label (approved in 107). Test page: List › "5 · Reorder, expand (level 2)".

## 1. Small text markers: Inline Code, Citation number, Citation link chip
- **Asked:**
  - 03:06: "inline code is a bit squished with the adjacent text".
  - 03:47: Citation "based on the code inline layout: rounded corners, same padding… beware of the round 1 and 2 that aren't round/circle".
  - 11:08: "citations should be square/round if just 1 number, or use numeral".
  - 11:35: "inline code should be aligned to baseline", "a 3rd component of the same kind, like citation with text inside? treat them all at the same time", "I can't see what I told you about citation: square, numeral".
  - 11:54: "thinking a source chip".
- **Lives in:**
  - Work 115 (padding, next to Citation, shapes).
  - Work › AI [Sanofi] › "Sources / Citation" (Style Number / Link).
  - Components: Inline Code, Citation, Citation Source.
  - Test page: Code, Citation, Rich Text.
- **Decided:**
  - Citation looks the same in the text and in the list (test page done).
  - No footnote ↩ back link (test page done; Figma never had it).
  - The third member is the source chip: Sanofi "Sources / Citation" Style Link (globe icon + name, e.g. "SOP-102").
- **Open:**
  - One shape rule for the three markers.
  - Padding.
  - Baseline alignment.
  - Square or circle for numbers.
  - Tabular numerals, shown clearly.
- **Picked (14:55, Work 115 redone):** N1 Square, radius xs (2) for all three; number text 14; markers 20 tall in 16 px text, 16 tall in 14 px text.
- **Still open:** digits in Geist with tabular figures, or mono (Work 115, "Digits").
- **Status:** waiting for the digits answer, then build.

## 2. Code Block
- **Asked:**
  - 04:33: 2 px around Copy + nested radius; one variant (no language, no separator, 2 columns); no outline, no line count, colours.
  - 11:08: Copy always visible, top right, any length; one line = centred; "didn't we say we'd remove the title?".
  - 11:35: explain B and C, or add a one-line version.
- **Lives in:** Work 114 (Copy position A / B / C, S1 colours, v2 one block); Components Code Block; test page Code + Rich Text.
- **Decided:** one variant, no header, no outline, no line numbers, S1 colours, Copy always visible in its own column.
- **Open:**
  - Copy position: explain B / C with a one-line case.
  - Softer accent step for syntax colours (foundation, needs approval).
- **Status:** explain + one-line drawing, then build.

## 3. Combobox (+ chip size, + menu separators)
- **Asked:**
  - 04:36: one line at rest, limit lines when focused, menu Select all / options / buttons with separators.
  - 11:09: chevron not aligned.
  - 11:10: separators full width, bottom one hidden, buttons stuck to the bottom.
  - 11:35: "3 lines max ok, bottom padding still not = top", "maybe add a chip size?", "chevron: middle when expanded? in the screenshot it was offset on a one-line box".
- **Lives in:**
  - Work 117 (focus, chips C1 / C2, D1 menu).
  - Work 121 (separators).
  - Components: Combobox, Chip, Menu Section.
  - Test page: Combobox.
  - PR #82.
- **Decided:** F2 (3 lines max), D1 menu, full-width separators look better (121).
- **Open:**
  - Chevron: middle or line 1 when the box grows.
  - New Chip size 24.
  - Bottom padding in 117.
  - Separator: clip + radius bug in the 121 drawing.
- **Status:**
  - PR #82 waits for the chevron answer.
  - Test page fixed: one-line offset, "+N more" bug, menu footer.
  - Chips back to Figma's 32 until the size is decided.

## 4. Calendar past days
- **Asked:**
  - 11:10: "how could we show past days better?".
  - 11:35: "I meant the past days that aren't selected; do we have a text disabled token?".
- **Lives in:** Work 120; Components Calendar Day (Past, Disabled); test page dates.
- **Open:** pickable past days in text/disabled or text/subtlest. text/disabled reads as "can't pick" and is exempt from contrast only when the day really can't be picked.
- **Status:** answer the question, redraw only that part.

## 5. Rich Text Editor + Comment Box
- **Asked:**
  - 11:06: toolbar radius; Comment Box padding.
  - 11:13: no "Sent:" line; layout like the Sanofi Prompt Bar.
  - 11:35: "T1 / CB1 and CB2 depending on the use".
- **Lives in:** Work 119; Components Rich Text Editor, Comment Box; test page.
- **Decided:** editor toolbar T1; Comment Box CB1 for comments, CB2 for prompts (the future AI Prompt Input); layout from 119; "Sent:" line removed.
- **Status:** build.

## 6. Repo and files
- **PR #82** (chevron on line 1): hold until subject 3 decides.
- **Branch `combobox-line1`:** PR #82's branch.
- **Branch `archive/design-system-ops-helpers`:** keep forever (never merge, never delete).
- **Branch `morning-review-21dec`:** stale, safe to delete; Claude can't delete branches here.
- **title/md:** key unchanged in Foundations; import into Work failed twice: a library glitch, not an edit.

## Next, after 1–6
- Text components.
- AI components (roadmap rows). Asked 04:39: research them in Work, starting from the Sanofi page (AI [Sanofi]) plus other sources. **Not started.**

## Waiting, not active
- Work 096, 097, 020, 023, Button Group vs Segmented Control.
- Parked: 026, 100, italic, year / month picker.
