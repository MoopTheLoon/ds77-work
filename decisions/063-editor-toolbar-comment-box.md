# 063 — Rich Text Editor toolbar, Comment Box

**Approved:** 21 Dec 2026 (T1, CB1 / CB2, 11:35) and 22 Dec 2026 (details, 19:30) by Augustin. Closes Work 119. Amends 111.

## Decided
**Rich Text Editor (T1)**
- The toolbar touches the edges, with a line below. Buttons are 4 from the edge, radius 4 (= 8 − 4).
- Text is 14, like Rich Text View: what you write looks like the result.

**Comment Box (CB1)**
- 8 on every side, radius 12, buttons radius 4 (= 12 − 8).
- The text sits in its own box with 8 around it, so it lines up with the icons.
- Send is an arrow only, with "Send" as its name and tooltip. Disabled while the text is empty.

**Prompt Input (CB2)**
- Its own component, built with the AI components: 12 on every side, radius 16. It needs things a comment doesn't (stop button, choice of model).

## Rejected
- T2: the toolbar as a grey bar inside the box.
- CB2 as a second look of Comment Box.
- A "Send" button with a word.
