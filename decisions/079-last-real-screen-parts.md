# 079 — Last real-screen parts, and "rule, then option, then component"

**25 Dec 2026, decided by Augustin** (picks: check button violet; ring B and C; pictures A and C; late B and C; label below: yes, on the right of the article). Built in Figma the same day.

## Decided
- **Order for every new need: a rule, then an option, then a new component.** Augustin: small parts treated as exceptions are not the goal of a design system, but every case must be covered. Written in `spec/components.md`.
- **Done** (a habit, a task): Icon Toggle Button, Solid, Round, check icon. It already turned violet: nothing changed.
- **Ring:** Progress Circle gets the value **inside**, only at 48 and 64 (amends 036), and a ring cut into **2 to 8 parts**. A ring you tap to add one belongs to the app (Ritual), not to DS:77.
- **Label below:** an option on Icon Button and Icon Toggle Button. For a few main actions on a phone, where there is no tooltip. Flick: Keep and More, on the right of the article.
- **Image Group** (new): Row with "+4" when the number matters, Mosaic as the cover of a collection.
- **Two icons in a button:** fine when the end one is `arrow_outward` and the button opens a new tab. The start one is decorative.
- **Late:** in a list, red text with an icon; one item on a card or a page, a Status Tag. Never both.

## Claude's choices, built as defaults (he can change them)
- Figma: "label below" is a small component around the real button (Labelled Icon Button), because Icon Button already has 1,952 variants. In code it is one prop, `labelBelow`.
- More than 8 parts: the normal ring. Mosaic with fewer than 4 pictures: one Image.
- In a Row, the next picture goes on top, so "+4" is never covered.

## Rejected
- Our Checkbox for "done" (looks like a form), green for "done", the fan of pictures, a label in a box or like the Rail, moving Keep and More next to Read.

## Next
- **Floating button:** Keep and More are not floating, they scroll with the page. A real one (always on top of the page) is missing: add it as an option on Button and Icon Button, with "Buttons with a shadow".
