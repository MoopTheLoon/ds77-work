# 025 · Button family on one shared part (S2)

Date: 12 Dec 2026 · Amended 13 Dec (Type property, Split open = O2) · Status: built in Figma (Components) · Options: Work 035

## Why
The joined rule (2 px gap, `radius/joined` corners, optical offset, focus ring) was written three times: Split Button, Button Group Item, Search Field's button. Props differed between components.

## Decision
- **`Button Part / <Emphasis>`** (own page, after Button): ex Button Group Item. The only place where joined corners, optical offset and focus rings of joined buttons live. Built from the buttons recipe.
  - **Type Button / Toggle** · Tone Brand / Neutral · Content Label / Icon · Position Start / Middle / End · Size · Shape · State · Selected False / True · Disabled. 960 variants per emphasis.
  - **Type Button** = plain button look (Split Button, Search Field). **Type Toggle** = toggle looks (014), Neutral only, Selected False / True, for Button Group items. (13 Dec: replaces "Selected = None / False / True".)
- **Button Group** = Items slot of Button Parts (unchanged).
- **Split Button** = 2 nested Button Parts, exposed: Leading (Start, Label) + Trailing (End, Icon chevron). Variants Tone × Size × Shape × Disabled = 32 per emphasis (was 144). Each part's State is set on the part.
- **Split Button open = O2 (13 Dec):** only the chevron flips (`keyboard_arrow_up` on the Trailing part's icon). No extra look. Rejected: O3 selected look (invisible on Brand Solid, almost on Default), O3b held pressed look (more complex), O4 shape change.
- **Search Field** outside button = Button Part (End), exposed.
- **Button, Icon Button, Toggle Button, Icon Toggle Button** stay their own sets (fast to use), built by the script with the same props.
- **Same props everywhere, values only where they mean something:** Width only on Icon Buttons; Selected only on toggles and the Part; Position only on the Part; toggles stay Neutral (014); Part Tone Brand / Neutral (no Danger); Split's "Show Icon" is now the Part's Icon Start.

## Open
- Phone Field: decided as option A (country inside the field), so it does not use the Part.

## Backup
- Figma version "Backup before S2 button family" saved in Components on 12 Dec.
