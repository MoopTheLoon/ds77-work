# 036 — Progress Bar, Meter, Progress Circle

**Approved:** 17 Dec 2026 by Augustin (Work ✅ 067: "T2", "great" for one component with Layout, Tone mode "yes", "go with A5", "M2", circle "no % inside", Help Text line "ok all good"; loop tokens "sure"). **Built 17 Dec** (Components › Feedback and Status: Meter, Progress Bar (+ private `.Bar`), Progress Circle), contracts `components/bar`, `progress-bar`, `meter`, `progress-circle` (PR #53).
**Amended 19 Dec:** help text beside a Progress Circle has no icon.
**Amended 20 Dec 2026 (052 tracks, Work ✅ 090 D):** `.Bar` = Fill + 4 gap + Rest (`tone/background/default`, the tint of the fill's tone), round ends, auto layout; indeterminate = Rest · Fill · Rest. Progress Circle track = `tone/background/default` with a gap of (4 + stroke) / r at both ends of the arc, round caps. Password strength empty segments = the level's tint (044). PR #66.
**Amended 20 Dec 2026 (afternoon, Augustin spotted it):** in Figma the Track arc doesn't follow the Indicator. **When you change a Progress Circle's value, move the Track's start to (4 + stroke) / r after the Indicator's end; hide the Track at 100 %.** The examples were re-fitted. Code draws both arcs from the value (as SVG paths). PR #67.

**Amended 25 Dec 2026 (085):** Meter is merged into Progress Bar (`type` level).

## What
- **Shared base `.Bar`** (private): fill `tone/background/solid` + rest `tone/background/default`, 4 apart, radius full (amended 20 Dec). Value = fill width (resize the Fill in Figma; no variant per %).
- **Progress Bar:** Size **Small 4 / Medium 8** (T2) × **Layout** Top (label + value, bar, help line; default) · Below (label, bar, details) · Inline (bar + value; tables, cards) · None (bar only) × Indeterminate. Props: Label, Value, Show Value, Show Help. Label `label/md`, value `body/sm` subtle (tabular), help line = the shared **.Help Text** (type follows the status, with its icon). Value never inside the bar.
- **Status = Tone mode (029):** Brand while running (default), Success done, Danger failed, Warning at risk. Never colour alone: the help line says it.
- **Indeterminate (A5):** one segment of fixed length eases across and rests briefly, `duration/loop/md` (2000 ms), productive standard easing. Reduced motion: a still segment. For short unknown waits next to text, Spinner.
- **Meter (M2):** a level that doesn't finish (storage, quota, strength): same `.Bar` and layouts, no indeterminate, `role="meter"`, tone changes at thresholds set by the product (help line explains). Password strength = Segmented Bar (044), empty segments tinted.
- **Progress Circle:** same sizes and strokes as Spinner (018: 16–64; 2 px up to 24, 4 px from 32), arc `tone/border/default`, track tint apart from it (amended 20 Dec), starts at 12 o'clock. Value = drag the native arc (no variants per %), **then move the Track's start too** (Figma can't link them). **Nothing inside the ring.** Layout Inline (value on the right) · Side (label + help line, like a list row; no icon in the help text) · None. Unknown length → Spinner, which becomes the circle once the value is known.
- **Motion tokens (approved, Foundations, published):** `duration/loop/sm` 800 (Spinner rotation), `duration/loop/md` 2000 (Progress indeterminate); `.Scale` gets `duration/2000`.

## Why
- One component with a Layout: the three layouts are the same parts placed differently (Carbon does the same: one progress bar with default / inline / indented text alignment, small 4 / big 8).
- Help Text for the line: the same line, types and icons as under fields; status text comes with it.
- Meter apart from Progress: different meaning and ARIA role, same drawing.
- No text inside: the ring and bar stay readable at every size; text lives in the same styles everywhere.
- Tinted, separated rest (20 Dec): one track look across the system (052).

## Rejected
- T1 one size, T3 square ends. Separate components per layout. % inside the circle.
- Indeterminate A1 (too bland), A2 (too Material), A3 (odd), A4.
- M1 (one component with a Progress / Meter type).
- Grey `neutral/default` track touching the fill (until 20 Dec): replaced by 052.

## Parked
- **Bold fills (Work ⏳ 020):** a `background/<role>/bold` step (50 light / 40 dark) would give 3:1 against page and track for every role; Augustin doesn't want new tokens now. Fills stay on `solid` (60 / 30).
- Arc colour uses `tone/border/default` (60 / 40) while the bar uses `tone/background/solid` (60 / 30): same in light, a step apart in dark. Revisit with 020.
