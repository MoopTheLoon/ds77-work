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

## 2. Code Block — built (060), last steps
- **Built (22 Dec):** Figma, contract (0 differences), CHANGELOG, PR #84, test page (Code, Rich Text), Work ✅ 114.
- **To close (Augustin):**
  - Figma, Components › Code: set the font of the code layers to `type/family/mono` (7 Inline Code variants + Code Block).
  - Check Code Block in Figma, then merge PR #84.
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
