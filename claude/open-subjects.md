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

## 3. Combobox — done (061, PR #89 merged, 22 Dec)
- Augustin 19:18: "ok good" (Small and Large sizes included). Blockquote: Size Medium 14 / Large 16.

## 2b. Code colours — done (22 Dec)
- Foundations published, PR #86 merged. Code Block uses `text/accent/*/subtle` in Figma and contract.
- Blockquote text 16 → 14 (same size as the text around it), task lists = Checkbox Medium. Augustin, 19:06: "both checkboxes and their text + the quote a little big".

## 4. Calendar past days
- **Asked:**
  - 11:10: "how could we show past days better?".
  - 11:35: "I meant the past days that aren't selected; do we have a text disabled token?".
- **Lives in:** Work 120; Components Calendar Day (Past, Disabled); test page dates.
- **Open:** pickable past days in text/disabled or text/subtlest. text/disabled reads as "can't pick" and is exempt from contrast only when the day really can't be picked.
- **Status (22 Dec):** three options on the test page, Inputs › Compare: past days. A = today · B = text/subtlest, other-month days hidden (recommended) · C = text/disabled, other-month days hidden (3.2:1, under AA). Waiting for his pick.

## 5. Rich Text Editor + Comment Box
- **Asked:**
  - 11:06: toolbar radius; Comment Box padding.
  - 11:13: no "Sent:" line; layout like the Sanofi Prompt Bar.
  - 11:35: "T1 / CB1 and CB2 depending on the use".
- **Lives in:** Work 119; Components Rich Text Editor, Comment Box; test page.
- **Decided:** editor toolbar T1; Comment Box CB1 for comments, CB2 for prompts (the future AI Prompt Input); layout from 119; "Sent:" line removed.
- **Status:** build.

## 6. Repo and files
- **Branch `combobox-line1`** (PR #82, closed): stale, safe to delete.
- **Branch `archive/design-system-ops-helpers`:** keep forever (never merge, never delete).
- **Branch `morning-review-21dec`:** stale, safe to delete; Claude can't delete branches here.
- **title/md:** key unchanged in Foundations; import into Work failed twice: a library glitch, not an edit.

## Next, after 1–6
- Text components.
- AI components (roadmap rows). Asked 04:39: research them in Work, starting from the Sanofi page (AI [Sanofi]) plus other sources. **Not started.**

## Waiting, not active
- Work 096, 097, 020, 023, Button Group vs Segmented Control.
- Parked: 026, 100, italic, year / month picker.
