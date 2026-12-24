# 071 — Command Palette, and the layer behind dialogs

**24 Dec 2026, approved by Augustin.** Built in Figma the same day, page "Command Palette".

## Decided
- **Search stuck to the top**, a line, then the results. A light last row with the keys (12 above and below).
- **Filter row** (All, Pages, People, Files, Actions): on or off. On when there are many kinds of results.
- **Context in the search:** a Tag before the text says what the palette opened on (a file), or which second list you are in (Remind me). It stays while typing.
- **Shortcut ⌘K:** on the page's search field, the one that opens the palette. Not inside it: it is already open.
- **Highlight = purple** (selected colours): what Enter opens. Mouse and keys move the same one.
- Shortcuts are **Keyboard Key** boxes; Outline on the highlight.
- **Second lists** for actions that need a choice. Delete is red and always asks again, "No" first.
- Four uses, one component: a small site, a work app, actions on one thing, choosing one thing.

## Layer behind Dialog, Side Panel, Bottom Sheet
- `background/scrim` already holds 40 % (light) and 60 % (dark). `opacity/scrim` was applied on top: 16 % and 36 %. Fixed in Figma, contracts and test page.
- **No blur.**

## Rejected
- Framed search (B). Preview panel (C). Filter by typing # and coloured type tags on each row (E): hidden and busy. App logos.

## Open
- **Hover on photos (Avatar and other pictures)** has the same mistake: 16 / 24 % of a colour that is already see-through = about 6 / 10 %. It needs the same dark colour without transparency, so a new token: waiting for Augustin.
- `opacity/scrim` is no longer used by any component: keep or remove, with the token above.

References: five Dribbble shots from Augustin (24 Dec).
