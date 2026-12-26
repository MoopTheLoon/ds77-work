# 088 — AI, reasoning and sources (group 2)

**26 Dec 2026, decided by Augustin** on the test page (00:57, 09:42, 09:51, 09:57). Starts from his Sanofi work. Amends 028, 042, 084 and the Rich Tooltip rule.

## Reasoning
- **One light line, no box:** icon, words, time, chevron. The icon lines up with the answer; the hover goes 8 past it.
- **While it works: one line**, closed, that says the current step. When it ends: "Thought in 3 steps · 6 s". Nothing opens or closes by itself.
- Open it: the steps, the same line. Open a step: what it used (**Reasoning Activity**).
- Complete, Running, Not Started, Stopped are quiet. Only Waiting, Partial and Error have a colour.
- **Plan:** the same lines in a box, for a long task. Nothing to click.

## Sources
- A button at the end of the actions. It opens a **list** below the answer or a **Side Panel**: a choice, no rule.
- The same **Source Row** in both: 12 above and below, 4 between title and site. The sentence used is an option, 8 above it.
- The arrows are under the chevron (list) or under the close button (panel).

## Conversation almost full
- A small orange ring on the right of Prompt Input, no number, from 80 %. Hover, Tab or tap says how much is left.
- Full: the field says so, and Send becomes "Start a new one".

## Something to check
- **A Status Tag only**, at the end of the answer: "Check this", "No source". No help button: hover, Tab or tap says why.
- Words, never a percentage. Shown only when there is something to check.

## Around it
- **Actions under messages: 0 between them.** The first (or last) icon lines up with the text or the box.
- **Accordion:** 8 between title and text (was 0). **In Boxed, the hover is rounded like the box**, open or closed. Divided and Contained keep the straight hover.

## Rejected
- Reasoning in a box; all steps shown while it works.
- Sources as cards under every answer.
- Almost full: a bar above the prompt, a line below it, a ring with "88 %" on the left.
- How sure: the reasoning line, a tag with a help button, "3 sources, 1 to check".
- Accordion Divided with a rounded hover 8 past the text (declined twice, see 042).

## Dropped for now
- "What went wrong?" after a bad answer (backlog).

## Not the same in Figma and in code
- Figma: the hover shape is drawn 8 past the line. Code: the line has 8 of padding and starts 8 before the text. Same picture.
