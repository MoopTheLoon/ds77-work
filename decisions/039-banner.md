# 039 — Banner

**Approved:** 18 Dec 2026 by Augustin (Work ✅ 070: "no line on the left", "looks good", "R1"). **Built 18 Dec** (Components › Feedback and Status › Banner), contract `components/banner` (PR #54).
**Amended 19 Dec 2026 (Work ✅ 077, G0):** Inline title, message and links with **no gap** (was 4 + 4): the 20 line heights give the space, like the label + description rule. PR #61.
**Amended 19 Dec 2026 (Work ✅ 078, T2):** Page Banner **on one line**: the message is cut with "…"; below 640 it may take two lines, then "…". Title and message are one text (title in bold), so both share the line(s); the Link and close never shrink; screen readers get the full text. PR #61; phone example on the Banner page (#62).
**Amended 18 Dec 2026 (Work ✅ 071, option B):** the Subtle message uses `tone/text/strong`, like the title (was `tone/text/default`, only AA in dark). PR #55.
**Amended 18 Dec 2026 (013 amended):** the Bold close is Icon Button / Subtle **On Solid** Small (was a plain icon with no states). PR #55.
**Amended 18 Dec 2026 (Work ✅ 072):** Inline padding 16 all round (P3, PR #56); Page padding 12 all round with the close hanging like Toast (PR #57).
**Confirmed 18 Dec 2026 (Work ✅ 074):** Toast and Inline Banner keep radius md 8 (the "concentric" 18 → xl 16 looked too round).

## What
- A message that stays in the page while it is true (unlike a Toast).
- One set: **Placement** Inline / Page × **Emphasis** Subtle / Bold (Bold = Page only). The **Tone mode** (029) picks colours and icon: Neutral, Info, Success, Warning, Danger, Discovery.
- **Subtle (B1):** `tone/background/default`, title and message `tone/text/strong` (title semi-bold, message regular), icon `tone/icon/default`. **Bold (B4):** `tone/background/solid`, everything on-solid; for one critical page-wide message.
- **Inline:** in a form, card or panel. Radius md (8, **R1**), **padding 16 all round**, icon 20, items 12 apart; title, message (`body/sm`) and up to two Links (Neutral Inline, 16 apart, `Actions` slot) **stacked with no gap**; close optional, on the first line.
- **Page:** across the top of the page or app. No radius, full width, **one line (two below 640), message cut with "…"**, **padding 12 all round**, centred vertically; title and message one text; one Link (On Solid on Bold); close = Icon Button Subtle Small (Neutral on Subtle, On Solid on Bold) in a 20 box, hanging 6 outside (44 tall). Pushes the page down, never covers it. One at a time; the most important wins. Title + Link must make sense on their own.
- **Close button on a text line (Toast, Banner):** the 32 button sits in a 20 box and hangs 6 outside it (negative margin in code), so one-line messages stay compact.
- Close only when the message can go away for good. Form errors: Inline Danger above the form, Link to the first error.
- Not focusable itself. `role="alert"` / `role="status"` only when it appears after an action; no role when it is there on load.
- **Skeleton:** none.

## Contrast
- Subtle title and message AAA (13.3 light, 7.2 dark). Bold AA in light (6.4), AAA in dark (7.4). Icons ≥ 3:1.
- Options seen (Work 071): A `tone/text/default` (5.5 dark, AA), C neutral `text/default` (7.3 dark, grey text on the tint). B kept: AAA, keeps the tint, same as Status Tag.

## Rejected
- B2 (4 px bar on the start edge), B3 (outline), R2 (radius 12). Message A and C (Work 071). Page padding 4 · 16 · 4 · 8 and 16 all round (Work 072). Radius lg 12, xl 16 (Work 074). Gaps G4 (4 / 4) and G2 (2 / 2) (Work 077). Page T1 (always one line: nothing of the message left on phones) and T3 (wraps: 5 lines on a phone) (Work 078).
