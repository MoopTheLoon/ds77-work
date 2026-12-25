# 087 — Headers: one padding on every side

**26 Dec 2026, 00:20, decided by Augustin** (version D on the test page). Amends 034 (LC2), 035, 040, 053, 055.

- **Panel Header Medium, Page Header: 24 on every side. Panel Header Small: 16.**
- **Nothing goes over the padding.** The title, the text below, the hover square of the last icon button and the buttons at the bottom are all on the same line.
- Icon buttons in headers (back, actions, close) are **32** in both sizes, **4 apart**. Leading picture 32.
- Dialog and Side Panel: the footer is 24 on every side too (its bottom was 16). Without a footer, the content ends 24 from the bottom. Content stays 16 from the lines when it scrolls.
- Bottom Sheet and Popover: 16 everywhere.
- Heights: 80 (was 72), 64 in Small (was 56).

## Why
Augustin doesn't want different paddings in one block. And the hover square must line up with something.

## Rejected
- **A**, 24 left and 16 elsewhere (before): the icon lines up for the eye, but two numbers.
- **B**, 16 everywhere (built for a few hours): the title is too close to the edge.
- **C**, 24 with icon buttons going 8 over the padding: nice at rest, but on hover the square lines up with nothing, and it needs a trick in Figma and in code.

## Not changed
Toast and Banner: their close button still goes 6 over the padding, to keep one-line messages compact.
