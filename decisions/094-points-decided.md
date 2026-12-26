# 094 — The points decided on 26 December

**26 Dec 2026, decided by Augustin** (points page, 14:42: "ok i filled everything"). 57 points, 41 closed: most built here, 12 left for a second round, the rest with Layouts or on the test page. Numbers below = numbers on the points page.

## What it is
**Changed**
- **Chip (18):** regular text; on = tint and check, no line.
- **Floating Button (54):** the Large size (96) is removed. Breaking, nobody used it. `size/control/4xl` (96) is used by nothing now, but **stays** (Augustin, 26 Dec, 16:34).

**New components**
- **Calendar Months (7):** the title of the calendar opens the 12 months, arrows for the year.
- **Shape and Illustration (31):** our drawings. Circle, square, triangle and their parts, sharp corners, five colours. "Our shapes, our colours."
- **Carousel Indicator (41):** Dots by default, Line or Count. He keeps all three.
- **Feedback Form (39):** "What went wrong?" under a bad answer. Reasons and text, both optional.

**New options (today's look stays the default)**
- **Input Group (19):** one big round field with its button inside.
- **Table (21, 22):** Large (text 16, rows 48), edit a cell, disabled row.
- **Files (6 part 3, 23):** as cards, disabled area. A video shows a play icon (51).
- **Lightbox:** zoom. **Select:** a status in the field. **Italic (20):** the real Geist italic, a few words only.
- **Empty State (34):** Icon Tile, Icon, Illustration. All three, "and for illustration to be able to put my own image, or a drawing with our shapes".
- **Spinner (31):** the three shapes that jump, "just an option, keep spinner as default". 48 and 64 only, for a big wait.
- **Menu (45):** Lines by default, or Blocks with the corners of joined buttons (his note).
- **Icon Button (49):** white, line and quiet on a brand band.
- **Power Search (40):** saved filters, a menu at the end of the field. No "or" between filters.

**Rules**
- **Page band (3):** neutral (recessed grey) or brand (very light violet). New token `background/brand/subtle`.
- **Where shapes appear (31):** covers, websites, documentation, calm moments of a product. Not in forms, tables, cards.
- **Small bounce (32):** only a done check (payment, upload) and a Toast that arrives.
- **Avatar (50):** the colour comes from the name. The ring stays still.
- **Swipe Actions (52):** a light tap in phone apps. **Accordion (53):** the indent is a sum, icon + space.
- **Segmented Control picks one, Button Group acts (5). Phones:** their own picker for one day, our calendar for a period (9). A Popover with fields becomes a Bottom Sheet below 640 (14, 15).
- **Code (35, 36, 37):** a part shows when its content is given; React Native for apps; Storybook.

**Stay as today:** 11, 12, 16, 17, 30, 33, 43, 46, 47, 48, 50 part 2, 55, 56, 57.

## Claude's calls, to check
The new colours (five for drawings, one dark violet) are approved by Augustin (26 Dec, 16:34).
- **Five new tokens** `background/illustration/red · amber · blue · violet · green`: they point to palette colours we already have, the same in light and dark. Needed because a design never uses the palette directly.
- The brand band in dark is a new palette value, `dark/violet/tint` #1f1830: the nearest steps were too vivid.
- The bounce uses a spring we already had (expressive, spatial, fast), written as a curve of 400 ms on the web.
- Menu Blocks: 4 apart as on the points page (joined buttons are 2 apart: too thin between two white surfaces), one shadow per block.
- Empty State, Illustration: Medium and Large only.
- White and line Icon Buttons: on the brand band only. On the other solid colours, the quiet one.
- Avatar: the exact way to go from a name to a colour is in the contract, so every app gives the same one.

## Checks
- Contracts 0 problems, contrast 0 fail, 27/27 tests. Test page: no error, no overflow at 1280 (light, dark) and 390.
- On the light band: text 15.1, subtle 8.2, links 8.3 (AAA); helper text 5.7 (AA). On the dark band: 13.2, 10.0, 10.0, 7.4 (all AAA).
- White Icon Button on the band: at least 7:1 for the icon.
- Less motion: no bounce, no jump; only a fade.

## In Figma
- Foundations v0.9 (published 26 Dec): 7 variables, release note.
- Components: Calendar Months `685:6028` · Shape `688:232` · Illustration `688:249` (page `688:2`) · Carousel Indicator `689:12636` · Feedback Form `689:13499` · Menu is now a set `689:10989`. Examples light and dark on each page.
- **After v0.9 is published:** link the fills of Shape, Illustration and Spinner Shapes to `background/illustration/*`.

## Still open
- **1, icon size in Icon Buttons:** the switch is on the test page.
- **Second round, on the points page:** 4, 6 (parts 1 and 2), 8, 10, 13, 24, 25, 28, 29, 38, 42, 44. **With Layouts:** 2, 26, 27.
