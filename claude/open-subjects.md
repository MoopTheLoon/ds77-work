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

## 4. Calendar past days — done (062, PR #90 merged, 22 Dec)
- Later (test page only): arrow keys between days in the Period picker.

## 5. Rich Text Editor + Comment Box — built (063, 22 Dec), waiting for Augustin's look
- T1 + CB1 in Figma, contracts, CHANGELOG, PR, test page, Work ✅ 119. **Left:** merge the PR, publish Components.
- CB2 = Prompt Input, its own component, with the AI components.

## 6. Repo and files
- **Branch `combobox-line1`** (PR #82, closed): stale, safe to delete.
- **Branch `archive/design-system-ops-helpers`:** keep forever (never merge, never delete).
- **Branch `morning-review-21dec`:** stale, safe to delete; Claude can't delete branches here.
- **title/md:** key unchanged in Foundations; import into Work failed twice: a library glitch, not an edit.

## Clean-up, when 0–6 are closed (Augustin, 22 Dec 19:26)
- Move what is still open to `claude/backlog.md`, then delete `open-subjects`, `change-ledger-21dec`, `audit-21dec` from the project (kept in ds77-work history). Keep `057-review-21dec` (decisions).
- Test page: remove the "Icon Button icons" switch (Work 100).
- Figma Work: keep ✅ pages.

## Next, after 1–6
- Text components.
- AI components (roadmap rows). Asked 04:39: research them in Work, starting from the Sanofi page (AI [Sanofi]) plus other sources. **Not started.**

## Waiting, not active
- Work 096, 097, 020, 023, Button Group vs Segmented Control.
- Parked: 026, 100, italic, year / month picker.
