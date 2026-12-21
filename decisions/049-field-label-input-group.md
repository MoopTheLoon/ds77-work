# 049 — Field Label + Input Group

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 087: L1b "text with dot"; add-ons G1 inside + G4 joined). **Built 20 Dec** (Shared › Field Label `443:319`; Inputs and Selection › Input Group `443:1287` + private `.Add-on` `443:860`), contracts `field-label`, `input-group`, `add-on` (PR #66). Amends 017.
**Amended 20 Dec 2026 (afternoon, Augustin: "do the field label"):** every field now uses Field Label — Text Field, Text Area, Select, Code Field (so Password Field and Phone Field too), and Checkbox Group / Radio Group as their legend. Nested and exposed; the fields' own label props moved onto it. Field Label gets `State` Default / Disabled. Large fields use Field Label Large (16, the same-size rule; was 14). PR #68.

## Field Label (L1b)
- Label (body/sm strong; Large body/md strong) + requirement **in words with a dot: "• Optional" / "• Required"** (`text/subtle`), optional info icon (opens a Rich Tooltip on click / tap, never hover only), optional description right under (0 gap, one step smaller).
- Mark the rarer one; never a lone "*". Every field's requirement text now reads "• Optional" / "• Required".
- **On every field (20 Dec):** Small / Medium fields → Field Label Medium, Large → Large; field Disabled → Field Label Disabled. Groups use it as the legend.

## Input Group (G4)
- A field with parts **joined to it, 2 apart (Button Group logic)**: add-on · field · add-on; touching corners `radius/joined`; Field Label on top, Help Text under the row; same Size for every part; one add-on per side.
- `.Add-on` Type **Text** (fixed, grey) · **Dropdown** (text + chevron, opens a Menu) · **Button** (Copy, Apply); Position Start / End; states; Disabled; Read Only (no border, no chevron).
- **Inside or joined:** what is part of the value (prefix, suffix, unit, icon, shortcut) stays inside the field (.Field Start / End, G1); a separate choice or action (protocol, currency, Copy) is a joined add-on.
- Keys: each focusable part in order; the group is labelled by the Field Label.
