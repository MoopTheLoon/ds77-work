# 075 — Swipe Actions

**24 Dec 2026, decided by Augustin.** Built in Figma the same day, page "Swipe Actions".

## Decided
- **One component, three types** ("can we have them all?"):
  - **Buttons:** slide, square buttons appear and stay, tap one.
  - **One Move:** slide past 40 %, grey turns to full colour and the icon fills, let go, it's done. Icon and label never change size.
  - **Both:** short slide = the buttons. Long slide (60 %) = the button at the edge takes all the space, its icon fills, let go, it's done. Same on both sides.
- **Full colour**, from the Tone mode (Brand, Success, Danger). **Amended 25 Dec by Augustin: neutral actions (Archive, Skip) are grey, not black** (`background/neutral/strong`), so Delete stands out. Figma: `Emphasis` Solid / Default.
- **Avatar (amends 027):** the name shows in a Tooltip on every avatar, not only in a group; not when it is written next to it. Letters stay as they were: one at 24, two from 32.

## Claude's choices, built as defaults (he can change them)
- The same actions are always in the row too (More menu or a button): some people can't slide (WCAG 2.5.7).
- A slide never deletes: Delete is a button to tap, never the one at the edge.
- Undo after Archive and Delete. Save and Done can be turned off with the same slide.
- One action per side in One Move, two at most in the others. Buttons are square up to 104 wide.
- Done = `check_circle`: a plain check looks the same when filled.

## Rejected
- Round buttons. Soft colours. Making the icon bigger when ready.

## Parked
- Avatar Group Small: the overlap leaves 20 px to click on each avatar (AA asks 24). Augustin: keep as is. In `backlog.md`.
