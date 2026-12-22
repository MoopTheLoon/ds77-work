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

## 1. Small text markers — done (059, PR #83 merged)

## 2. Code Block — done (060, PR #84 merged)
- **Built (22 Dec):** Figma, contract (0 differences), CHANGELOG, PR #84, test page (Code, Rich Text), Work ✅ 114. Code font bound to `type/family/mono` in Figma (22 Dec).
- **Later:** web licence + font files for GT Flexa Mono.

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
- **Answered (22 Dec, 18:42):** Chip gets a new size, 24 (padding to confirm); menu lines full width.
- **Open:**
  - Chip Extra Small 24, proposed: 8, label 12, 2, × button 20 (icon 16), 2. Needs `.Inset Icon Button` Extra Small 20. Hit area 24.
  - Arrow: first line (suggested, Fluent) or middle (MUI, Ant Design, React Select, Calcite). Ours only grows on focus, so in the middle it moves under the pointer.
  - Full-width lines in Figma: Menu's side padding (4) moves from Menu to Menu Section (heading and items), so the Divider reaches the edges. Changes every Menu. The Combobox footer (Clear all / Done) needs a part.
- **Fixed in the drawing, to port:** bottom space equal to the top (the scroll area is inside the padding; the arrow is outside it).
- **PR #82:** closed; chevron comes back with this subject.

## 2b. Code colours — reopened as a question (22 Dec, 18:42)
- Softer step for syntax colours: new tokens `text/accent/*/default` on the existing palette, light 70 (about 8.2:1) and dark 20 (about 9:1), both AAA. Preview: test page, Content › Compare: code colours. Foundation change: waits for Augustin.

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
- **PR #82** (chevron on line 1): closed 21 Dec (one open PR at a time); branch kept, comes back with subject 3.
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
