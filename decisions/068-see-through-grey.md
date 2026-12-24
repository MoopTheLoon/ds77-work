# 068 — See-through grey

**23 Dec 2026, token approved by Augustin.** **24 Dec: approved for every component that uses this grey**, after the test on the test page.

## Problem
`background/neutral/subtle` is a solid grey. In dark it is the same colour as menus, dialogs and hover cards; in light, the same as grey surfaces. Placeholders disappear there.

## Decided
- **New token `background/neutral/subtle-alpha`:** the see-through twin of `subtle` (light: slate 5, dark: slate 85). Same look on the page, visible everywhere else. `subtle` does not change.
- **The dark twins of slate are recalculated on our own dark page** (141218), not on pure grey (131313): exact match. The other tinted greys keep the old rule (unused).

## Checks
- Contrast: 30 new pairs, 0 fail. `text/subtle` on it in a dark dialog is 6.93:1 (AA, just under AAA); everything else AAA.

## Where it is used (24 Dec)
Skeleton, Image (empty), Code Block, Inline Code, Citation, read-only Text Input / Text Area / Select / OTP Input, Add-on (Input Group), Table Message Row (loading), Drop Area Default and One Line.

`background/neutral/subtle` (solid) stays for a fill that must hide what is behind it.

## Why not an elevation token
Elevation says how high a surface is (page, card, dialog). This grey is not a surface: it is a fill drawn on one. A see-through colour follows any surface by itself; an elevation version needs one value per surface and every container to set its mode. Atlassian does the same: solid elevation surfaces, see-through neutral fills.

## Open
- Figma components and their contracts: once Foundations v0.5 is published (a new token can't be used in Components before).
