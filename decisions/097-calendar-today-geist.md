# 097 — Today in Calendar History, Geist stays

**26 Dec 2026, decided by Augustin** (17:24): "i dont like the dot for today, its not the behaviour on the other calendars" · "keep geist" · "i think what i dont like is where we have 16px icons (…) the other sizes are ok i think".

## What it is
- **Calendar History:** today looks like in every calendar: a line of 1 (`border/brand/default`) and a strong number in `text/brand/default`. No dot. Amends 096.
- **Font of the text:** Geist stays. Open Sauce One was tried on every test page and is dropped. Point 4 closed.

## Claude's call, to check
- **Partly done = a half-filled tile.** The line Augustin had picked for "partly" (096) now means today, so it can't mean both.

## Still open: icons without 16 (point 1)
Only the 16 px icons bother Augustin. Large (20) and Extra Large (24) stay.
- **What Material does:** never 16 in a control. Buttons 32 and 40: 20 (the kit; 18 in the older specs). Icon buttons: 20 at 32, 24 at 40. Chips and segments: 18. Fields, lists, tabs: 24.
- **Where DS:77 uses 16:** buttons, icon buttons, fields, menus, tabs, segments and chips in Small and Medium; and next to small text (12): tags, status, help text, Breadcrumbs, steps, Stat.
- **A (Claude's pick): 20 next to 14 px text or more and in icon-only buttons, 16 only next to 12 px text.** This is our own rule (icon = line height of the text) without the exception for controls.
- **B: 20 everywhere.** Tags of 24 get tight, five small rows in the Data Table grow by 4.
- The old A / B / C (icon size in Icon Buttons only, Work 100) are replaced by these two.

## Checks
- `npm run check` passes. Today's number: AA in every state (4.5 or more), AAA at rest except on a done day in dark (5.4). The line: 5.8 or more against the page.
- With A no control changes height on the test page (1280 and 390, light and dark), no overflow.

## In Figma (Components)
Calendar History Day `697:8955` (partly = two-colour fill), legend in Calendar History `697:8959`.
