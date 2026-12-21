# 038 — Toast

**Approved:** 18 Dec 2026 by Augustin (Work ✅ 069: "A1", "ok for T2"; T1 / T3 parked). **Built 18 Dec** (Components › Feedback and Status › Toast), contract `components/toast` (PR #54).
**Amended 18 Dec 2026 (Work 072, P3):** padding 16 all round (was 12 · 16). PR #56.

## What
- Short feedback after an action, shown over the page for a few seconds.
- **Look T2:** `background/surface/overlay` + `elevation/overlay`, radius md (8), **padding 16 all round**, items 12 apart. **The Tone mode (029) only colours the icon** (`tone/icon/default`, glyph `tone/icon/name`). Neutral: no icon unless it helps (Undo).
- **Content:** C1 one sentence (default); C2 title + message when a reason is needed. More than 2 lines → Banner or Dialog.
- **Action:** at most one, always a Link (Brand Standalone Small). Whatever it does must also be possible elsewhere.
- **A1:** icon, action and close sit on the first line. Close = Icon Button Subtle Small (32) hanging 6 outside a 20 box, so a one-line toast is 52 high (16 + 20 + 16).
- **Size:** 400 wide, 320 to 480. Phones: full width minus 16.
- **Placement P2:** bottom left on desktop, bottom on phones; up to 3 stacked, newest nearest the edge, 8 apart. Layer `toast` 500.
- **Timing:** info and success leave after 6 s; the timer pauses on hover and focus. Danger and toasts with an action stay until closed.
- **Screen readers:** a live region on the page from load (`role="status"`, `role="alert"` for danger). Focus never moves to a toast; F6 jumps to the toasts and back; Escape closes the focused one.
- **Skeleton:** none (not a content container).

## Why
- T2: calm, readable on any page; colour as a hint only. Coloured toasts exist elsewhere but mostly as an option or for errors only.
- One look instead of two variants: adding T1 later is easy, removing a used variant is not.
- Links, not buttons: a toast is not the place for a main action.
- Equal padding (P3): one number all round, same as the Inline Banner.

## Rejected
- Action centred between two lines (Work 069 C2 draft), A2 (action under the text). Padding P2 (12 all round: the close sits 6 from the edge).

## Parked
- T1 (dark, inverse), T3 (tinted per tone). A tinted Danger toast as a later idea.
