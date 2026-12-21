# 052 — Tracks (look D)

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 090: "go for D … give our DS some identity"; C, the plain track, parked). **Built 20 Dec** on `.Bar` (Progress Bar, Meter), `.Segment`, Spinner, Progress Circle, Slider.

## Rule
- **The empty part is a tint of the fill's tone** (`tone/background/default`; Spinner Brand `background/brand/default`, Neutral `background/neutral/default`, On Solid keeps `border/brand/on-solid-subtle`).
- **Fill and tint never touch:** 4 apart (`space/gap/2xs`), round ends on both — like the Segmented Bar.
- Arcs (Spinner, Progress Circle): the gap at both ends of the arc is (4 + stroke) / r, round caps.
- An arc's stroke is its fill, so a background token on an arc stroke is allowed (005 rule 8 note).

## Changes
- Amends 005 (slider track no longer the 3:1 `neutral/bold`; the switch keeps it), 018 (Spinner track), 036 (`.Bar` track), 044 (empty segments tinted).
- Option E (2 gap) drawn and rejected.
