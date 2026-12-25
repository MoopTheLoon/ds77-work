# Sanofi files, read on 25 Dec 2026

Pages in the Work file: Table `451:2`, AI `457:38164`, Pagination `553:2235`. For inspiration: structure and behaviour, drawn with DS:77. Not copied.

## Pagination v2 (24 Dec)
New for us:
- **Rows per page** (select) and **range** ("1–25 of 200 items")
- **Page select**: "Page [3] of 22" to jump
- **Width Fill** for a table footer: info on the left, pages on the right
- **Previous / Next with words**, optional First and Last buttons
- Presets: Numbered, Compact, Compact + Page Select, Table Footer, Previous / Next
Same as ours: Compact on phones, first and last page always shown.

## Table v2
New for us, to compare with 056 before any choice:
- Group Row, row title (first column in header grey), star, drag handle, nested rows
- Inline edit in a cell (Confirm, Cancel) and an action shown on hover
- Hide, show and reorder columns
- Header: search under the title, frozen columns (two at most)
- Phones: a card per row, with "Show more". Ours turns rows into List Items.
- Filters: at once (fast results) or with Apply (slow results)

## AI (three groups)
1. **Conversation:** Prompt Bar, Attachment, File Card, User Message, AI Message, Conversation, Welcome, Suggestion, Scroll to Latest
2. **Trust and reasoning:** Reasoning Status, Reasoning Activity, Chain of Thought, Task List, Sources, Source Card, Citation, AI Tooltip (source, confidence), Disclaimer, Context Meter, Feedback Dialog
3. **Cards:** one AI Card for all: Question, Approval, Edit, Action, Error, Widget, Chart, Summary, KPI, Email, Form

Behaviours worth keeping:
- Reasoning stays open while it runs and closes when done. A failed step stays visible, with Retry.
- Eight states, each with a word and an icon: Running, Complete, Error, Info, Stopped, Waiting, Partial, Pending
- Sending an email or running an action is always done by the person
- A stopped answer keeps its text. The conversation has two text sizes, 14 and 16.
- We already have: Citation, Code Block, Inline Code, Rich Text View, Prompt Input (063), File Upload, Hover Card, Stat, Banner. So most AI parts are ours put together (079: rule, option, component).
