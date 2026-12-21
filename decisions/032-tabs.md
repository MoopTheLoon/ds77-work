# 032 — Tabs

**Approved:** 17 Dec 2026 by Augustin (Work ✅ 059: "underline", "I1", "C2", "sizes are good", "H6b + F3 is great"). **Built 17 Dec** in Components (Tab 24 variants + Tabs), contracts `components/tab/`, `components/tabs/` (PR #52). **Keyboard activation decided 17 Dec** (Augustin: "ok for tabs activation").
**Amended 20 Dec 2026 (048, Work ✅ 086):** overflow decided — More tab (Tab `Show Chevron`) + Menu by default, swipe on phones, arrows as an option. See `048-tabs-overflow.md`. PR #66.

## What
- **Style: underline** (line tabs). A 1 px track in `border/subtle` runs under the whole row.
- **Selected (I1 + C2):** a 2 px line across the **whole tab width** in `border/selected` (60 / 40, 3:1), label `text/selected` (brand 90 / 10), icon `icon/selected` and **filled** (011: filled = selected). Others: label `text/subtle`, icon `icon/subtle`, outlined.
- **Hover (H6b):** the **whole tab area** gets the state layer (`text/default` 8 %, pressed 16 %, `opacity/state/*`) with **top corners rounded** (`radius/sm`), the grey line preview along the bottom (`border/strong`, 2 px), label and icon go to full contrast (`text/default`, `icon/default`). On the selected tab: the layer only (the brand line stays).
- **Focus (F3):** Focused = hover + ring. The ring is **on the tab's edges** (2 px, inside the tab area, same top-rounded shape), covering the whole tab, underline included. It never touches the next tab or the track.
- **Sizes:** Small 32 (label 14, side 12, gap 4, icon 16) · Medium 40 (default; label 14, side 16, gap 8, icon 16) · Large 48 (label 16, side 16, gap 8, icon 20). Labels `label/*` (600). Tabs sit side by side with no gap; the whole tab is the target.
- **Optional parts:** leading icon; count = Badge (Neutral) after the label; chevron (`Show Chevron`, the More tab, 048).
- **Overflow (048):** More tab + Menu (picking one selects it); phones below 640: the row scrolls, last tab cut at the edge; option: arrow Icon Buttons at both ends.
- **Keyboard (APG tabs):** one Tab stop for the tab list (the selected tab), ← → between tabs (wraps), Home / End. **Manual activation by default:** arrows move focus, **Enter / Space selects**. Tabs has `activation="automatic"` as an option (select on focus), only when every panel is already loaded.

## Why
- Full-width line: one simple rule, the same width as the hover area and the focus ring.
- Brand label + filled icon: three cues for "selected" (line, label colour, filled icon); not colour alone (1.4.1), line at 3:1 (1.4.11). No bolder label: the row would jump.
- Whole-tab hover with a line preview: the tab reacts as one target; the grey line says "this is where the selection would go". Rounded top corners make it read as a tab.
- Ring on the edges: shows the whole tab, never overlaps neighbours.
- Manual activation: works for every panel (fast or slow), nothing changes until the user asks. Automatic is the APG default for instant panels, so it stays available as an option.

## Rejected
- I2 / I3 label-width lines (I3 needs a 3 px token). C1 neutral selected label.
- Hover H1 (whole tab, no line preview), H2 / H4 (inset rounded shape), H3 (line only, no fill), H5 (label only). H6a square area. F1 / F4 rings outside the tab.
- Bolder selected label (layout jump).
- Automatic activation as the default.

## Still to decide
- Vertical tabs: later, with Side Navigation.
- Skeleton version (031 rule): not needed — tabs are known before data.
