# 084 — AI: the conversation

**25 Dec 2026, decided by Augustin** on the test page. First of three AI groups (next: reasoning and sources, then cards). Follows his Sanofi work, drawn with our own parts. Prompt Input = CB2 (063).

## New components
- **Prompt Input:** 12 on every side, radius 16. **Two Lines** (96) for a page, **One Line** (56) for a panel or a phone; it opens into two when the text gets long. Send becomes Stop while the assistant answers. Listening never sends by itself.
- **User Message:** on the right, **grey box**. Edit starts again from that message.
- **AI Message:** no box, full width. Running, Complete, Stopped, Waiting, Error. A stopped answer keeps its text.
- **File Row:** 48 tall, the same before sending, in a message and in a comment. Remove always visible.

## Rules
- **Name and time:** hidden by default, an option for when several people or agents answer. They share one baseline.
- Text 16 on a page, 14 in a panel.
- **Suggestions** = Button Outline Round. Not a Chip: a chip filters, this sends a question.
- **Back to latest** = Button Outline Round with a shadow. It always says why: Writing, Answer ready, Needs your answer.
- Error = Banner with Try again.
- The Conversation itself is an example, not a component.

## Rejected
- Outlined box for the user's message: looks like a field.
- Two components for files, remove only on hover (Sanofi): one row is enough, and touch has no hover.
