# 078 — Chip Row, Media Item, Logo Strip, Image Fit

**25 Dec 2026, decided by Augustin** (chips "B", project card "A and C", logos "A + C", images "go for A"). Built in Figma the same day.

## Decided
- **Chip Row:** when chips don't fit on one line (phones), they scroll and the edge fades on the side where there is more.
- **Media Item** (was "project card"): picture and text on the page, no box. Picture Top for grids, Picture Start for the one to show first. **The version in a box is our Card** (its "project" recipe): not built twice.
- **Logo Strip:** Row, or Moving with a Pause button.
- **Image Fit:** Cover (as before) or Contain, the whole picture with space around, for phone screens. **The list of ratios doesn't change.** Website screenshots (1264 × 817) use 3:2.

## Claude's choices, built as defaults (he can change them)
- The name Media Item: "card" means a box in DS:77.
- Clear stays at the end of the Chip Row, because "Clear all" after the chips would be hidden.
- Logos in one colour (`text/subtle`), and the same area for each logo, not the same height.
- Contain: 16 from the edges, corners 8.

## Rejected
- Chips: cut without a fade, arrows. Logos: grid. Images: a new 9:16 ratio.

## Learned
- Figma: a mask on a slot doesn't show. The fade is a small layer in the surface colour, masked on its own.
- The plugin can't place Tag Mono (GT Flexa Mono): Media Item shows plain tags in Figma.
