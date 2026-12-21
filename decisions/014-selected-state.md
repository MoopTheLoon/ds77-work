# 014 — Selected state

**Approved:** 6 Dec 2026 by Augustin. Tests: Figma "DS:77 Work", page "✅ 014 · Selected state" (frames: options, other components, decisions, Material vs option A, test Solid + Default in one group, Final — every state).
**Amended:** 6 Dec 2026 (22:10) — toggles are **separate components** (`Toggle Button`, `Icon Toggle Button`), like Material's kit; Button and Icon Button get no Selected. Checked against the Material 3 Design Kit (`research/material-kit-audit.md`).
**Figma:** "DS:77 Components" › pages Toggle Button, Icon Toggle Button.

## What
- **Toggle** = stays on after a press until pressed again. Two components:
  - `Toggle Button / Solid · Default · Outline · Subtle` — Label, Icon Start, Icon End · Size · Shape · Selected · State · Disabled. 80 variants each.
  - `Icon Toggle Button / Solid · Default · Outline · Subtle` — Size · Shape · Width (Default, Narrow, Wide) · Selected · State · Disabled. 240 variants each.
  - Neutral only (no Tone property). No Dropdown width. Default variant: Medium, Selected False, Rest.
- **Looks (option A + grey Solid off):**

| Emphasis | Off | On |
|---|---|---|
| Solid | light grey fill (`background/neutral/default`) + brand icon / label (`text/brand/default`, 7:1) | brand solid fill + `on-solid` |
| Default | grey fill + neutral text | `background/selected` + `text/selected`, `icon/selected` |
| Outline | border | dark fill (`background/neutral/solid` + `on-solid`) |
| Subtle | no fill | `background/selected` + `text/selected`, `icon/selected` |

  Icon outlined when off, filled when on (FILL axis, weight stays bound to `icon/weight`).
- **States on top:** the usual rule (state layer 8 / 16 %, focus ring, disabled keeps the filled icon).
- **Every other component uses one "on" look:** selected tint + selected text + filled icon, plus one extra cue: Segmented Button and Filter Chip a check, List / Menu Item a check at the end, Selectable Card a 2 px border + check, Navigation Item a pill, Tabs a brand indicator line (no fill). Same as Material (its secondary-container tint); DS:77 has one accent.
- **Selected tokens, built like disabled**, Color collection, aliases to the palette: `background/selected` brand 10 / 70 · `text/selected` and `icon/selected` brand 90 / 10 · `border/selected` brand 60 / 40.

## Why
- Separate components: a Solid toggle's "off" is not a normal Solid button, so one `Selected` property on Button can't describe both. Material's kit does the same (Toggle button, Icon button togglable), and code only puts "pressed" on toggles.
- Option A: Augustin's choice; close to Material, each emphasis keeps its character.
- Solid off = grey + brand icon: tested in a toolbar mixing Solid and Default toggles; a brand-tint "off" looked on. Material's current kit uses a grey icon; DS:77 keeps the brand icon so Solid off differs from Default off.
- Selected tokens: same reasoning as disabled — one look, many components.
- Never colour alone (WCAG 1.4.1): every "on" adds a shape (tint, fill, check, line, border).

## Rejected
- `Selected` on Button / Icon Button; `Toggle` = No / Off / On on every set.
- Option B (one "on" look for buttons too), option C (icon only).
- Outline on = tint; Subtle on = icon only; Solid off = brand tint; no toggle on Solid.
- Selected on Brand / Danger tones; on Dropdown.
- Using `background/brand/default` etc. directly in components.

## Later
- Shape morph on selection (Material: round ↔ square) as an extra cue — not now.
- Loading state after the Spinner.
