# 066 — File Upload

**23 Dec 2026, approved by Augustin.** Options were on the test page (Inputs, File Upload). Built in Figma the same day, page "File Upload".

## Decided
- **Four looks:** Default (big area), Expressive (big area, violet tint and three file sheets), One Line, Button (phones: One Line turns into it). Expressive only when adding files is the main task of the page.
- **Area:** radius lg (12), dashed line 4 inside the edge with radius md (8 = 12 − 4). One Line has no line and the same size and padding as a file.
- **File:** radius 12, padding 8 on every side, picture 48 with radius 4 (12 − 8). Same numbers everywhere, and they still nest in the Rounded and Sharp shapes.
- **File icon:** a small sheet, the big top right corner = the radius of the row. Extension in GT Flexa Mono, 8 from the bottom and the left, measured from the letters. PDF orange, images blue, everything else teal. Photos and videos show a square picture.
- **States:** Waiting, Uploading, Checking (moving bar), Done, Failed (Try Again), Refused (wrong type or too big).
- **Hover never touches the icon.** On a file and on the area, only the background or the dashed line changes. The icon's colour says the file type, so it must not move. The icon box in the area is white all the time.
- **Dragging:** solid violet in every look, softer violet icon box, white icon. The line stays where it is.
- A finished file opens on click; the trash (not a ×) is a separate button.
- Long names are cut in the middle, so the extension stays visible (code; Figma cuts the end).
- Label above = Input Label. Types and size limit inside the area. A problem with the whole list = Help Text below.

- **Names (23 Dec):** Normal → Default, New → Expressive: "new" gets old, and Expressive already means "important moments only" in motion (010).

## Rejected
- One file replaces the area. Different padding around the picture (N2). A white icon box while dragging (A). Grey while dragging.

## Known
- Files as cards: parked (backlog). Small file row (48, padding 4): with the AI components.
- No disabled look yet.
- White text on the solid violet is 6.44:1 in light: AA, not AAA, like the Solid button.
- The Expressive title can't be linked to its text style by the plugin (064).

Sources: Uber Base, shadcn attachment.
