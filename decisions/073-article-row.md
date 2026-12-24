# 073 — Article Row

**24 Dec 2026, approved by Augustin ("can we keep all 3 ?").** Built in Figma the same day, page "Article Row".

## Decided
- **One component, three layouts:**
  - **Picture End** (default): source, title, summary, tags and buttons; square picture at the end. Reading lists.
  - **Picture Start:** 4:3 picture first. Visual lists. No picture = our empty Image, so titles stay lined up.
  - **Compact:** site icon, title, source and time. Long lists.
- One layout per list.
- **Unread** = dot and bold title. **Half read** = "3 min left".
- **Save and More** are always visible.
- Only the title is a link; it covers the row. The buttons work apart.
- Titles up to 2 lines, 3 on phones.
- **Source Icon** (new small part, R8): 16, or 16 in a 32 box; a globe when the site has none, never a letter.

## Why
- List Item has one line of title and no picture, source or tags. Flick needed all of it (real screens, 21 Dec).
- The dot alone is easy to miss. Buttons only on hover don't exist on touch screens.

## Learned
- On phones, Picture Start leaves about 150 for the text: no site icon there, and the site name is cut before the time.

## Open
- The dot + bold and the visible buttons were Claude's suggestion, built as defaults: Augustin can still change them.
- Swipe actions: their own subject.

References: Inclusive Components (cards), Adrian Roselli (block links), Instapaper, Matter, Readwise Reader.
