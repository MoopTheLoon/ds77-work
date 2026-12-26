# 091 — Power Search

**26 Dec 2026, decided by Augustin** (10:59 version A, 11:17 hover). Uses 017, 028, 061.

A search with its filters inside the field.

## What it is
- One chip per filter in the field, before the text: "Status: **In review or Late**", "Owner: **not Grace Hopper**".
- Focus or typing opens our Menu: the fields to filter by, then the values that match what is typed.
- Menu of one filter: its name with **is / is not** (Segmented Control Small), values with a Checkbox, Done.
- A result matches every filter, and any value inside one filter. The number of results is written and read out loud.
- Chips 24 in Small and Medium, 32 in Large, like Combobox (061). At least 64 to type.

## Hover of a chip with two buttons
- **It follows the Chip (028, 061):** the × is our 24 button and its hover is the button. To the edge in the 24 chip, 4 inside in the 32 one.
- The name does the same as the ×: same height, same round shape, 8 % (pressed 16 %). 8 before and after the text. Focus ring inside each button.
- **Why:** one rule for every chip. First version: a pill that stopped before the ×, not the same left and right.

## Chip, Input
- Hover and pressed are on the × only. The whole chip had one in Figma, but its name does nothing on click. Keyboard focus stays on the whole chip.

## Parts
- **Power Search**, **Power Search Filter**, **Power Search Condition**. The filter is its own part and not a new Chip option: it has two buttons, only lives here, and Chip stays simple.

## Rejected
- **B:** chip cut in parts (name, is, value, each clickable): heavier, more Tab stops.
- **C:** filters under the field, with a Filter button.
- **Hover 1:** each side fills its half of the chip, with a straight line in the middle.
- **Hover 2:** round shapes 2 inside the edge, in Power Search and Combobox. Picked at 11:01, then dropped at 11:12: the Chip rule stays.

## Open
- "or" between two filters, and saved filters: when a real case needs them.
