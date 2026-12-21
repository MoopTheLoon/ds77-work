# 041 — Bottom Sheet

**Approved:** 19 Dec 2026 by Augustin (Work ✅ 076: "S1 yes, S3 maybe why not"). **Built 19 Dec** (Components › Containers and Overlays › Bottom Sheet, set `396:191`), contract `components/bottom-sheet/` (PR #59).
**Amended 19 Dec 2026 (Augustin: "ok add it as an option"):** **`Floating`** (S3) added: False / True × Scrolling = 4 variants. PR #62.

## What
- **S1:** edge to edge, top corners `radius/2xl`, square bottom (sits on the screen edge). Surface = Overlay (030), scrim behind.
- **Floating (S3):** at partial height the sheet floats 8 from the left, right and bottom screen edges (plus the bottom safe area), every corner `radius/2xl`, width = screen − 16 — like the native iOS 26 sheet. Dragged to full height it goes back to the attached look.
- **Handle** 32 × 4, `background/neutral/bold`, `radius/full`, 8 above and 4 below (`Show Handle`). Then **Panel Header Small** with Close (title 16, button 32).
- **Content slot:** sides 16, 16 below. **Footer:** sides 16, 16 below; actions stacked full width, 8 apart, main on top (Button Solid), other = Button Outline Neutral (034).
- **Heights:** fits its content (max half the screen) and can be dragged to full height (screen minus status bar); drag down or tap outside to close. Scrolling: divider under the header, line above the footer.
- **Always a Close button or a Cancel action** besides the handle: dragging needs a one-tap alternative (WCAG 2.5.7), and keyboard, switch and screen-reader users can't drag.
- **Phones only** (below 640, full width up to 640). Wider: the same content goes in a Dialog or a Side Panel.
- **Native vs web:** in iOS / Android apps use the platform sheet (UISheetPresentationController / SwiftUI `.sheet`, Compose `ModalBottomSheet`) styled with DS:77 tokens and Panel Header — gestures, heights, safe areas and VoiceOver / TalkBack come for free. On the web there is no native sheet: this component is a `<dialog>` placed at the bottom (APG dialog keys). Code adds the bottom safe area.
- **Skeleton:** none.

## Why
- One look for web sheets that matches what people know from their phones, with the accessibility gap of handles closed by a real Close button. Floating as an option, so a product can match the newer iOS look.

## Rejected
- S2 (handle only, no close).

## Open
- Standard (non-modal) sheet, e.g. a music player: later.
