# 067 — Hover Card

**23 Dec 2026, approved by Augustin (B).** Options were on the test page. Built in Figma the same day, page "Hover Card".

## Decided
- **A small preview of what is behind a link:** a person, an article, a project.
- **B, framed picture:** 320 wide, radius 12, picture 8 from every edge with radius 4 (12 − 8), the same rule as the files in File Upload. Text 16 from the edge.
- **Picture** Image (16:9) / Person (tinted band + Avatar) / None.
- **Nothing to click inside.** The link is the action. So everything in the card must also be behind the link.
- Opens after half a second, on hover or keyboard focus; Escape closes it; the mouse can move onto it. No card on touch: a tap follows the link. Same placement as Tooltip.

## Rejected
- A (small picture beside the title), C (picture up to the edges, like most sites). Buttons inside.

## Open
- **Skeleton is invisible in dark on menus, dialogs and hover cards** (same grey as the surface), and in light on grey surfaces. Same for the Image placeholder. Proposed: a see-through grey, `background/neutral/subtle-alpha`. Waiting for Augustin (foundation). Demo: test page, Skeleton.

Sources: Radix and Base UI (preview for sighted users only), GitHub (hovercards by keyboard), Chrome hovercard guide.
