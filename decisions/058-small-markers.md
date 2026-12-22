# 058 — Small markers: Inline Code, Citation number, Source chip

> **Replaced by 059 (22 Dec 2026).** Kept for history.

**Approved:** 21 Dec 2026 by Augustin (Work 115, 14:55–15:04). Built in Components (PR #83). Amends 109 (Inline Code) and 110 (Citation).

## Decided
- **One family, one box:** Inline Code, Citation number and Source chip share the same box: neutral subtle fill, radius xs (2), 4 on the sides (N1 Square).
- **Size follows the text around it:** box = line height − 4, so a marker never touches the lines above and below.

| Text around it | Size | Box | Marker text |
|---|---|---|---|
| 18/28 | Large | 24 | 16 |
| 16/24 | Medium | 20 | 14 |
| 14/20 | Small | 16 | 14 |

- **Marker text is one step smaller than the words, never under 14 (A).** Picked over B (same size as the words).
- **Text sits on the sentence baseline.**
- **Citation number:** at least as wide as tall (one digit = square). Geist with tabular figures (`font-numeric/tabular`), not mono. text/default.
- **Source chip** = Citation Style Source: icon (16; 12 in Small) + name, e.g. "SOP-102". From the Sanofi "Sources / Citation" Style Link.
- **Spacing:** the number sits 2 px after its word; code and chip get one space.
- **States (Citation):** Hovered = 8% state layer; Focused = 2 px ring. Hover / focus also show the Rich Tooltip (title + URL).
- **Sources list:** numbers use Citation Small.
- In code the size comes from the surrounding text; nobody picks it.

## Rejected
- N2 Round (circle / pill): round reads as a different kind of control.
- N3 Numeral (raised number, no box): hard to spot and to tap.
- B (marker text = word size): code and numbers look heavy in long text.
- Mono digits: a number then looks like code.

## Known
- Figma can't switch on tabular figures; code does.
- In Figma the Source icon is placed absolutely (start padding = 4 + icon + 4) so the name sets the baseline. In code it is an in-flow icon with a 4 gap.
