# 091 — Power Search

**26 Dec 2026, decided by Augustin** (10:59 version A, 11:01 hover 2). Uses 017, 028, 061.

A search with its filters inside the field.

## What it is
- One chip per filter in the field, before the text: "Status: **In review or Late**", "Owner: **not Grace Hopper**".
- Focus or typing opens our Menu: the fields to filter by, then the values that match what is typed.
- Menu of one filter: its name with **is / is not** (Segmented Control Small), values with a Checkbox, Done.
- A result matches every filter, and any value inside one filter. The number of results is written and read out loud.
- Chips 24 in Small and Medium, 32 in Large, like Combobox (061). At least 64 to type.

## Hover of a chip with two buttons
- Name and × have the **same** hover: a round shape, 2 inside the edge, 8 % (pressed 16 %). Focus ring around that shape.
- Both take the full height of the chip.
- **Why:** before, the left side was a pill that stopped before the ×, and the × had its own full circle.

## Parts
- **Power Search**, **Power Search Filter**, **Power Search Condition**. The filter is its own part and not a new Chip option: it has two buttons, only lives here, and Chip stays simple.

## Rejected
- **B:** chip cut in parts (name, is, value, each clickable): heavier, more Tab stops.
- **C:** filters under the field, with a Filter button.
- **Hover 1:** each side fills its half of the chip, to the edge.

## Open
- "or" between two filters, and saved filters: when a real case needs them.
- Combobox chips keep the × of 061 (a full 24 circle on hover).
