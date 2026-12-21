# 020 — Split Button

**Approved:** 9 Dec 2026 by Augustin. Work page: "028 · Split Button + Button Group — joined radius". Components page: "Split Button" (Actions). Built from the buttons recipe (`tools/figma/recipes/buttons.json`, script `tools/figma/build-split-button.js`).

## What
- **Two buttons side by side, 2 px apart:** Leading = Button (icon + label), Trailing = Icon Button, square (width = height), chevron.
- **Each part = the standalone button of the same size:** same height, padding, icon, label style, colours, states. Outer corners = the Shape token (`radius/md` Default; Round = half the height 16 / 20 / 24 / 32). Touching corners = **`radius/joined`** (Sharp 0 · Default 4 · Rounded 4).
- **Focus ring per part:** 4 px outside; outer side `radius/focus/md` (Round: half + 4); joined side **`radius/focus/joined`** (= joined + 4).
- **Sets like Button:** `Split Button / Solid · Default · Outline · Subtle`, 144 variants each.
- **Properties:** Tone Brand / Neutral (no Danger) · Size Small 32 / Medium 40 (default) / Large 48 / Extra Large 64 · Shape Default / Round · **Leading State** and **Trailing State** (Rest / Hovered / Pressed / Focused; trailing also **Open**) · Disabled · Label · Show Icon.
- **One part out of Rest at a time:** each part reacts alone (hover on the chevron lights only the chevron; Tab goes to the label part, then to the chevron).
- **Open:** only the chevron flips (expand_less). No colour, no shape change.
- **Accessibility:** two real buttons; the trailing one has its own name ("More save options"), `aria-haspopup="menu"`, `aria-expanded`. Touch area handled in code like Icon Button.

## Why
- Material's kit: one split button set with separate leading and trailing states, inner corners smaller than outer ones, built from its own frames (no Button instances).
- Atlassian: a split button is two buttons in a wrapper; the second opens the menu.
- Kept simpler than Material: no shape morph when open (Augustin).
- Trailing square: 32 (Narrow) was too tight, especially in Round; square = Icon Button Default; 48 too heavy.

## Rejected
- Trailing narrow (32) or wide (48); Material's morph to a circle when open (changes width).
- Inner corners 0 (one block), 2, 8 (= md in Default); gap 4.
- Open state with a colour (pressed layer).
- Danger tone.
- One set with Emphasis as a variant (Material): kept 4 sets like Button.

## Consequences
- New tokens `radius/joined` and `radius/focus/joined` (008 amended).
- Round joined parts use half the height (plain numbers, geometry): `radius/full` next to a small corner shrinks every corner (Figma and browsers).
- Button Group uses the same rule (to build).
