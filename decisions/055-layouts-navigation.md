# 055 — Layouts navigation

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 091 N1 + groups, 092 R1, 093 B9, 094 H1 / H2 / H3, 095 D2 + D3). **Built 21 Dec** in Components, PR #78, Figma version "Layouts navigation".

## What
- **Nav Item** (Navigation › Nav Item): 40 tall (control default), padding 12, icon 20, 12 to the label, radius md (pane xl − 8). Selected = tint + selected text + semibold + filled icon. `Level` 1 / 2 (children at 44, no icon; one level of groups). Start / End slots (End = count Badge or group chevron), Show Start, Show End.
- **Nav Heading:** label/sm subtle, 16 above / 4 below.
- **Side Navigation:** 240, padding 8, Header / Items / Footer slots 16 apart, items 2 apart. `Placement` Frame (default) / Pane (only with panels, 009).
- **Rail Item + Rail:** 80 wide; pill 56 × 32 behind the icon, label 12 below; Show Badge.
- **Bottom Bar Item + Bottom Bar Action + Bottom Bar:** floating capsule (overlay surface + elevation/overlay, radius full, padding 4), max 4 items; rest = icon 24, selected = tint pill + label; one round action apart. 8 above, 24 below + safe area.
- **Page Header:** title/lg, Actions slot, Show Breadcrumbs (H3), Show Description; 24 on every side (087, was 24 start and 16).
- **Top Bar:** `Type` Global (H1: product, Search Input 360, End slot) / Page (phones: back, title, actions). 56 tall.
- **Resize Handle + Docked Panel:** pane radius xl, Panel Header Medium + Content slot; width = 4 of 12 columns (lg / xl), 5 (2xl); handle 8 wide, grip 4 × 32 → 48, keyboard arrows, min 320, max half the body.

## Open
- Overlay waits for Work 097 (edge in dark). Dark things on the frame: Work 096.
