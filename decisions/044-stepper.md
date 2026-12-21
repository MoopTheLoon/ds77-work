# 044 — Stepper

**Approved:** 19 Dec 2026 by Augustin (Work ✅ 082; vertical: 4 between items; compact = the shared Progress Bar). **Built 19 Dec** (Components › Navigation › Stepper: Step `415:91`, Stepper `415:177`), contracts `components/step/`, `components/stepper/` (PR #63).
**Amended 19 Dec 2026 (Augustin, Work ✅ 082 S4: "more like S4 no? if so, align and choose S4"):** Compact = label + **Segmented Bar** (one segment per step), the same private part as the password strength bar. Vertical: 4 between the line and the next step. PR #65.
**Amended 20 Dec 2026 (052 tracks):** empty segments = `tone/background/default` (the tint of the Tone), not grey. PR #66.

## What
- **Step:** marker 24 (`size/control/2xs`), label, optional description, line to the next step. Done = brand circle + check; Current = brand ring (2 px) + bold label; Upcoming = grey ring and label. Line = brand after a done step, grey otherwise.
- **Stepper Horizontal:** 3–5 short steps; lines stretch between steps.
- **Stepper Vertical:** side columns and long setups; label + description; each line starts 4 after its marker and stops 4 before the next one.
- **Stepper Compact (amended):** label `label/md` "Step 3 of 4 · Payment", 8 above a **Segmented Bar** with one segment per step; done steps filled (Tone Brand). **Segmented Bar** (private: `.Segment` Filled / Empty, 4 tall, radius full, 4 apart, Segments slot; empty = tone tint) is shared with the password **Strength Meter** (3 segments, Tone per level: Weak Danger 1 · Fair Warning 2 · Strong Success 3).
- Done steps can be links back. Current step `aria-current="step"`; each step says its status in hidden text.
- **Skeleton:** none.

## Open
- Error status (danger marker + message).
