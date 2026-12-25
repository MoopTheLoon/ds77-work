# 034 — Dialog

**Approved:** 17 Dec 2026 by Augustin (Work ✅ 065: "W2", "small screens are nice", "ok for sizes", "LC2 looks good"; padding rule 065 §3c confirmed: "yes"). **Built 17 Dec** (Components › Containers and Overlays › Dialog: Size Small / Medium / Large × Scrolling), contract `components/dialog/`. Foundations `size/dialog/*` added and published 17 Dec.
**Amended 18 Dec 2026 (Augustin, test pages):** (1) no description under the title in a dialog: the first sentence goes at the top of the content; (2) **click outside closes** (prop `dismissible`, default on, code only), never on danger dialogs or when closing would lose what was typed. PR #56.

**Amended 26 Dec 2026 (087):** 24 on every side, header and footer included (bars were 16 / 16).

## What
- **Shell (D1):** Panel Header (035) + **Content** slot + **Footer** (Actions slot, `Show Footer`). Surface = Overlay (030) + `elevation/overlay`, radius `xl`, scrim `background/scrim` × `opacity/scrim` behind.
- **Header:** title (+ close). No description in dialogs (18 Dec): the content starts with it. Panel Header's `Show Description` stays for side panels.
- **Padding (LC2, 065 §3c):** sides 24; every bar 16 above and 16 below its content (header around the title row, footer around the buttons); content 16 from each line when it scrolls. Same in short and long dialogs; title 20 in both.
- **Short and long = one component:** when the content is taller than the space (max height 85 % of the screen), the content scrolls and a 1 px `border/subtle` line shows under the header and above the footer. Automatic in code; a `Scrolling` variant in Figma.
- **Content text:** one text block, paragraphs 8 apart (paragraph spacing).
- **Actions:** right-aligned, main action last; Cancel = Button Default (neutral) or Subtle; danger dialogs: main = Danger button, focus on Cancel when opening, no Close.
- **Widths (W2): grid columns** — Small 4 · Medium 6 · Large 8 columns on the 8- and 12-column grids (009), Small never under 320. Phones (4 columns): full width minus margins. Foundation tokens **`size/dialog/sm · md · lg`** in the Breakpoint collection, one value per breakpoint: base 328 / 328 / 328 · 640 → 320 / 440 / 592 · 768 → 348 / 534 / 720 · 1024 → 320 / 468 / 632 · 1280 → 389 / 596 / 803 · 1536 (content max 1440) → 464 / 708 / 952.
- **Small screens:** M1 centred (16 from the edges), M2 bottom sheet, M3 full screen (forms). Actions stacked full width, main on top, **the other action = Button Outline (Neutral)**.
- **Keys and focus (APG dialog modal):** open → focus on the first field, or Cancel in a danger dialog, or the dialog; Tab trapped inside; Escape closes; **click outside closes (dismissible)**; close → focus back to the trigger. `role="dialog"` (`alertdialog` for danger), `aria-modal`, `aria-labelledby` = the header title.
- **Skeleton (031 rule):** no; Skeleton or Spinner inside the content.

## Why
- Columns: a dialog lines up with the page behind it and grows with the screen (Carbon sizes its modals the same way).
- One padding rule for short and long: the dialog doesn't change shape when content grows; only the lines appear. Bars symmetric (16 / 16) so buttons and title sit in the middle of their bar.
- Click outside = a quick way out of a dialog that asks nothing important; danger dialogs and filled forms keep their explicit buttons so nothing is lost by a stray click.

## Rejected
- W1 fixed widths, W3 one width. LC1 (24 everywhere), LC3 (16 everywhere), first LC2 drawing (12 / 16 footer, smaller title). D2 one slot for everything.
