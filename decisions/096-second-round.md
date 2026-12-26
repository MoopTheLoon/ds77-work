# 096 — Points decided, second round

**26 Dec 2026, decided by Augustin** (points page, second round; 10, 24, 28, 42 confirmed at 17:02). Numbers = numbers on the points page.

## What it is
**New components**
- **Vertical Tabs (28):** one component, two looks. Line by default ("hover rounded on the right only"), Row = the same row as Side Navigation, one shared part.
- **Calendar History (8):** every day a tile, violet when done, a line when partly done. A dot marks today, because the line already means "partly".
- **AI Label (38):** violet "AI" tag by default, grey and icon only as options, a floating Popover. It was parked, it is built now.
- **Item Start (10):** the list of what can start a menu item: Icon, Avatar, Flag, Checkbox (ours), Status, Custom.

**New options (today's look stays the default)**
- **Chip (6):** a status icon (the check replaces it when on), and a type that opens a Menu.
- **Toast (44):** Dark, dark in light and dark mode. No new token: the Toast sets the Dark mode on itself, like Lightbox.
- **Bottom Sheet (42):** one that does not block the page. Blocking stays the default.
- **Tag (24):** "+3", names on hover, a Popover without a header on click.

**Changed**
- **Nav Item (29):** the number and the arrow are centred in the same box.

**Stay as today**
- **Orange (13):** "keep as it is for now, i dont want to make exceptions".
- **Banner (25):** the link stays on every banner, no button. 080 stays.

## Claude's calls, to check
- Chip with a menu: shows "Status: In progress" when picked, without a check; picking it again clears it.
- Calendar History shows its legend (can be hidden). A day to come is grey like a day not done, but it is not read as "not done".
- AI Label: one per text, at the end of its title; not in a conversation with an assistant; removed when a person has rewritten the text.
- Vertical Tabs become Tabs or a Select below 640.
- Dark Toast: one look for the whole product.

## Checks
- Contracts 0 problems, contrast 0 fail, 27/27 tests. Test page: no error, no overflow at 1280 and 390, light and dark; nothing to click under 24.
- Tiles: text 7.2 or more at rest (AAA), 4.9 or more in every state (AA). Line of "partly": 5.8 or more.

## In Figma (Components)
Chip `316:422` (100 variants) · Item Start `695:59666` · Calendar History `697:8959`, Day `697:8955` · Vertical Tab `695:61887`, Vertical Tabs `695:61966` · Toast is now a set `696:551` · AI Label page `697:10412`, set `697:10489`. Examples light and dark on each page.

## Still open
- **1, icon size** and **4, font of the text (Geist or Open Sauce One):** two switches on the test page.
- 2, 26, 27: with Layouts.
