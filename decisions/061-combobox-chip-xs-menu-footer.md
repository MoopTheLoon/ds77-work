# 061 — Combobox Multiple, Chip Extra Small, Menu Footer

**Approved:** 22 Dec 2026 by Augustin (18:42, 18:54, 19:11, on the test page). Closes Work 117 and 121. Amends 106, 028 (no Extra Small chip) and 019 (inset dividers).

## Decided
**Chip Extra Small (24)**
- 8, text 12, **2**, × button 24, nothing after. The × takes the full height: it reuses our 24 button.
- Only inside a field. Never alone.

**Combobox Multiple**
- At rest: one line, as many chips as fit, then "+N more".
- Focused: every chip, up to 3 lines, then it scrolls.
- Same space above, below and at the start: 4 in Small, 8 in Medium and Large. 4 between chips. One line is as tall as any input (32 / 40 / 48).
- Chips are 24 in Small and Medium, 32 in Large (Claude's choice for Large and Small, to confirm).
- The arrow stays in the middle.
- Room to type: at least 64, on a new line if needed.

**Menu**
- Dividers run the full width, in every menu. Items keep 4 on the sides and 2 between them.
- New Menu Footer: Clear all + Done, always visible.

**Blockquote**
- Size Medium (14) or Large (16): the same size as the text around it.

## Rejected
- 0 or 4 between the text and the × (Extra Small).
- Arrow on the first line.
- Inset dividers.

## Known
- The × in a 24 chip is 24 × 24: WCAG AA (2.5.8), not the 44 of AAA. Every value can also be removed in the menu, on full-size rows, or with Backspace.
