# 035 — Panel Header

**Approved:** 17 Dec 2026 by Augustin (Work ✅ 066: "ok for panel", "desc should be optional", "looks good otherwise"). **Built 17 Dec** (Components › Containers and Overlays › Panel Header), contract `components/panel-header/`.

**Amended 25 Dec 2026 (Augustin):** same padding on every side: 16 in Medium (left was 24), 12 in Small (left was 16). Open: does the content of Dialog, Side Panel, Bottom Sheet and Popover follow (16 / 12), so it lines up with the title? Shown on the test page.

## What
- **One header for every panel:** Dialog, Side Panel / Drawer, Bottom Sheet (later Popover with a title). Card does not use it (free content, 033). Name: **Panel Header** (no clash with Page Header, the top of a page).
- **Parts:** Back (Icon Button, `Show Back`) · Leading visual (Icon Tile or Avatar, `Leading` slot + `Show Leading`) · **Title** (always) · Description (`Show Description`, **off by default**) · End slot (Icon Buttons for actions, `Show End`) · Close (Icon Button, `Show Close`, on by default, always last) · `Show Divider`.
- **Sizes:**
  - Medium (dialogs, desktop side panels): 24 left (`space/inset/xl`), 16 right, 16 above and below (`space/inset/lg`) — 034 LC2; title `title/lg` (20/28), description `body/sm`, buttons Icon Button Subtle Neutral Medium (40), gap 12.
  - Small (bottom sheets, narrow panels, phones): 16 left, 12 right, 12 above and below (`space/inset/md`); title `title/md` (16/24), description `body/xs`, buttons Small (32), gap 8.
  - The text block is pushed down 6 / 4 so the title line is centred on the buttons; with a description, the buttons stay on the title line.
- Close and actions sit 8 closer to the edge than the text (the button's own padding lines the icon up with the content).
- **Divider:** 1 px `border/subtle` under the header only while the content scrolls under it.
- Title = the panel's accessible name (`aria-labelledby`). Close button `aria-label` "Close".
- Public component (people use it in custom panels).

## Why
- Titles, close and back buttons look and work the same in every panel. Others have the same parts (Atlassian modal header + close button, Fluent drawer header with an action slot, Meta Astryx's drawer header shares its dialog header's API).

## Rejected
- N2 Overlay Header (a side panel can sit beside the page), N3 Container Header (Card doesn't use it).

## Known
- Back sits at the 24 left padding (its icon is 12 further in than the title would be). Figma can't drop padding only when Back is shown; code can pull it 8 to the left. To revisit if it looks off in real panels.
