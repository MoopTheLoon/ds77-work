# 068 — See-through grey for placeholders

**23 Dec 2026, token approved by Augustin.** Use on Skeleton and the empty Image: approved, after he has seen the test (test page, Skeleton).

## Problem
`background/neutral/subtle` is a solid grey. In dark it is the same colour as menus, dialogs and hover cards; in light, the same as grey surfaces. Placeholders disappear there.

## Decided
- **New token `background/neutral/subtle-alpha`:** the see-through twin of `subtle` (light: slate 5, dark: slate 85). Same look on the page, visible everywhere else. `subtle` does not change.
- **The dark twins of slate are recalculated on our own dark page** (141218), not on pure grey (131313): exact match. The other tinted greys keep the old rule (unused).

## Checks
- Contrast: 30 new pairs, 0 fail. `text/subtle` on it in a dark dialog is 6.93:1 (AA, just under AAA); everything else AAA.

## Open
- Code Block, Inline Code, read-only inputs, One Line file upload: same problem, shown in test 2 on the test page. To decide.
- Skeleton and Image in Figma: after his OK on the test and after Foundations v0.5 is published (a new token can't be used in Components before).
