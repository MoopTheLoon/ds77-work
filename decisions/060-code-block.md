# 060 — Code Block

**Approved:** 22 Dec 2026 by Augustin (18:25, option B on the test page; review 21 Dec 04:33 and 11:08). Built in Components (PR #84). Closes Work 114. Amends 109 and 057.

## Decided
- **One block:** no title, no language label, no outline, no line numbers. Neutral subtle fill.
- **Copy** is always visible, at the top right, in its own column (Icon Button Subtle Small). Code never goes under it.
- **4 around Copy.** Copy is centred on the first line, so with one line it is centred in the block.
- **One line = 40 tall,** like Medium inputs and buttons.
- **Radius lg (12)** = Copy's 8 + 4 (nested radius, same recipe as Toolbar 045).
- **Code:** 14 / 20, GT Flexa Mono, 10 above and below, 16 from the start.
- **Long lines** scroll sideways inside the code column, never wrap.
- **Syntax colours S1 stay as they are.**

## Rejected
- 2 around Copy (36 tall, radius 10) and 6 (44 tall, radius 14): radii that aren't tokens; 2 feels tight in long blocks.
- Copy on hover only; a header with the language.
- A softer accent step for syntax colours: not needed (Augustin, 22 Dec).

## Known
- 10 above and below is 4 + 6. The 6 isn't a spacing token: it centres a 20 line on the 32 button.
- In light mode the syntax colours are close to the text colour (about 15:1). Accepted.
- Figma: code text is bound to `type/family/mono`. Claude can bind it (range by range) but can't load the font: do text edits first, bind last.
