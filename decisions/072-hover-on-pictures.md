# 072 — Hover and pressed on pictures

**24 Dec 2026, approved by Augustin.** Amends 011 and 027. Done in Figma, contracts and test page the same day.

## Decided
- On photos (Avatar and any clickable picture), the layer is the **normal text colour, `text/default`**: almost black in light, almost white in dark.
- **16 % on hover, 32 % when pressed**, the same in light and dark. `opacity/state/on-image/pressed` 24 → 32 (Foundations v0.6).
- **`background/scrim` is only for what sits behind dialogs.** Two jobs, two colours (Augustin's question).

## Why
- The scrim already holds 40 / 60 %. At 16 % on top, hover was about 6 %: hardly visible.
- A dark layer on a dark page can't be seen: in dark it must be light.
- Same rule as every other state (text colour on top), only stronger. So no new token.
- Measured on the test photo: about twice today's change, in light and dark.

## Others
- Atlassian: a token apart from the dialog layer, black 16 / 32 %, white 20 / 36 % in dark. eBay: black 12 / 16 %. CatalystOne: a border, photo untouched.

## Rejected
- 24 / 40 % in light. White 20 / 36 % in dark (washes out the face). A line around: looks like our focus and activity rings. Two new tokens: not needed.

## `opacity/scrim` removed (Augustin, 24 Dec)
- One token for the layer behind dialogs: `background/scrim`, colour and opacity together (option A, like Atlassian). Two tokens (solid colour + opacity) also work, but forgetting the opacity gives a black page.
- States keep their opacity apart, because one opacity works with many text colours.
- Checked first: nothing used it in Foundations and Components; 19 old drawings in Work (065, 066) fixed.
