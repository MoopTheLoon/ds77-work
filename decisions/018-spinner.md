# 018 — Spinner

**Approved:** 9 Dec 2026 by Augustin. Work page: "025 · Spinner — look, sizes, colour". Components page: "Spinner".
**Amended:** 15 Dec 2026 (005 on-solid family, Work 051) — On Solid arc `text/brand/on-solid` → **`border/brand/on-solid`** (a stroke uses a border token); track "same colour at 30 %" → **`border/brand/on-solid-subtle`**, opaque. Same look, no alpha.
**Amended:** 20 Dec 2026 (052 tracks, Work ✅ 090 D) — track = a tint of the arc's tone: Brand `background/brand/default`, Neutral `background/neutral/default` (On Solid unchanged); the track stops before the arc with a gap of (4 + stroke) / r at both ends; round caps on arc and track. PR #66.

## What
- **Spinner = unknown wait only** (indeterminate). A value (determinate) goes with Progress Circle (036).
- **Look:** arc + track (A). Arc 90°, round ends. Built as a native Figma arc (Ellipse › Arc, ratio 100 %), so the sweep is editable with the handle or the panel.
- **Sizes:** Extra Small 16 · Small 20 · Medium 24 (default) · Large 32 · Extra Large 48 · 2X Large 64. 16–48 bound to `size/icon/*` (xs, sm, md, lg, 2xl), so a spinner can replace an icon (button, field). 64 has no icon token.
- **Stroke:** 2 px up to 24 (`border-width/strong`), 4 px from 32. Only 2 / 4 / 8 / 16 widths. The math puts the jump at about 34 px (ratio 1/12 like Material, 4 at 48), but 4 px looked better at 32 (Augustin).
- **Tone:** Brand (`icon/brand/default`) · Neutral (`icon/default`) · On Solid (`border/brand/on-solid`, track `border/brand/on-solid-subtle`), for Solid buttons and brand fills.
- **Track (amended 20 Dec):** tint of the tone, apart from the arc (052). It carries no meaning; the arc must reach 3:1 against the background (1.4.11).
- **In use:** in a button the spinner replaces the icon and the label says what happens ("Saving…"); in a field it sits in the status icon box; in a section or page, optional text below.
- **Accessibility:** `role="status"` with a text ("Loading"); say when it is done. Reduced motion: slow fade or slow turn, never nothing. Rotation `duration/loop/sm` (036).

## Why
- Arc + track: Carbon, Spectrum. Clearest at small sizes.
- Sizes follow icon sizes: Spectrum's small circle replaces an icon; Atlassian sizes xsmall–xlarge.
- On Solid: Spectrum `staticColor`, Atlassian `invert`.
- 2 / 4 widths: Material uses 4 at 48; Coinbase thin 2 / normal 4 / semiheavy 8.
- Tinted, separated track (20 Dec): one look for every track in DS:77 (052), gives the system its own identity.

## Rejected (for now)
- Arc only, 270° (Atlassian): lighter but less clear at 16.
- Shape loaders (Quarters, Sweep, Tick, Trio, Orbit) and shape morph: parked with the visual direction (Work "⏸ 026", `research/visual-direction.md`). The morph alone did not read as loading.
- 3 px at 32: breaks the 2 / 4 / 8 / 16 rule; neither Material nor Coinbase uses it.
- On Solid track as the arc colour at 30 % (15 Dec): an alpha layer, and a text token on a stroke.
- `border/subtle` grey track touching the arc (until 20 Dec): replaced by 052.

## Later
- Expressive loader with our shapes, after the visual direction.
- Loading state on Button / fields using this Spinner.
