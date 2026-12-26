# 089 — Card looks, Button Surface, no AI cards

**26 Dec 2026, decided by Augustin** (10:14, 10:31), after rebuilding moop.studio with our parts. Amends 012, 033, 084.

## Card: Look
- **Raised** (shadow, default) · **Flat** (no shadow, no border) · **Outline** (1 px `border/default`, no shadow, `background/surface/default`).
- Flat only on a coloured band or a grey background: on the page it disappears. One look for all the cards of a group.

## Button Surface
- White, no border, no shadow. Neutral only. `background/surface/raised`.
- For the second action on a coloured band or a picture. Never on the page.
- Answers R11 (buttons on a tinted band). Icon Button doesn't get it until a real case needs it.

## The assistant asks: no AI card
- Our Card and our parts are enough.
- **Rules:** it asks before it acts · the button names the action ("Publish the notes") · after the answer the card stays and the buttons become a word ("Published").
- **Approval:** Card Outline, Metadata List, Button Outline then Button Solid.

## Rejected
- Question as Selectable Cards inside a Card (a card in a card).
- On moop.studio: a bigger avatar in the header; Download CV as a grey button.

## Waiting for his pick (To validate)
- **Question:** A buttons, B radios in one card, C list.
- **Status Dot halo:** see-through, 16, 24 or 32 %. 24 needs a new opacity token.
- Capitals for small mono titles: allowed on moop.studio only, or everywhere (amends 065)?

## Learned
- Cloning a Card variant turns its slots into frames: link them again with `componentPropertyReferences`; the content of existing cards is kept when the look changes.
- Pictures from his site: capture in four parts, logos on white and on black, to keep their real colours.
