# 084 — AI: the conversation

**25 Dec 2026, decided by Augustin** on the test page. First of three AI groups (next: reasoning and sources, then cards). Follows his Sanofi work, drawn with our own parts. Prompt Input = CB2 (063).

**Amended 26 Dec 2026 (088):** actions under messages are 0 apart; reasoning, sources, almost full and "check this" added.

## New components
- **Prompt Input:** 12 on every side, radius 16. **Two Lines** (96) for a page, **One Line** (56) for a panel or a phone; it opens into two when the text gets long. Send becomes Stop while the assistant answers. Listening never sends by itself.
- **User Message:** on the right, **grey box**. Edit starts again from that message.
- **AI Message:** no box, full width. Running, Complete, Stopped, Waiting, Error. A stopped answer keeps its text.
- **File Row:** 48 tall, the same before sending, in a message and in a comment. Remove always visible. Error: the row stays grey, only the icon and the reason are red.

## Rules
- **Name and time:** hidden by default, an option for when several people or agents answer. They share one baseline.
- **Text 14 by default (amended 25 Dec, 22:56)**, 16 for a page that is only a conversation. Prompt Input 14.
- **Suggestions** = Button Outline Round, with an icon. Not a Chip: a chip filters, this sends a question.
- **Back to latest** = Button Outline Round 40 with a shadow. It always says why: Writing, Answer ready, Needs your answer.
- Error = Banner with Try again.
- The Conversation itself is an example, not a component.

## Rejected
- Outlined box for the user's message: looks like a field.
- Two components for files, remove only on hover (Sanofi): one row is enough, and touch has no hover.
