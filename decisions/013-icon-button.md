# 013 — Icon Button (+ Button shape and sets per emphasis)

**Approved:** 6 Dec 2026 by Augustin. Tests: Figma "DS:77 Work", page "✅ 013 · Icon button".
**Amended:** 18 Dec 2026 (Augustin, "go for 3") — **Icon Button / Subtle gets Tone `On Solid`**, for icon buttons on solid fills (first use: Banner Bold close). Only Width Default, no Disabled (32 variants). Icon `tone/icon/on-solid`, state layer `tone/text/on-solid` at 8 / 16 %, focus ring `border/focus/on-solid`. It follows the Tone mode of the solid it sits on; outside a tone it is the neutral on-solid (white in light). Same pattern as Link, Spinner and Keyboard Key On Solid. Other buttons don't get it until a real case needs it (text actions on solids use Link On Solid). Rejected: no close on Bold banners; the opposite theme on the button (focus ring under 3:1 on coloured fills, set by hand per page).
**Amended:** 13 Dec 2026 (Work ✅ 042, ✅ 043) — chevron name `expand_more` / `expand_less` everywhere. **Dropdown padding rule written down:** the icon's inset (height − icon) ÷ 2, rounded down to the nearest inset token. Icon Button keeps 8 / 12 / 12 / 16; `.Inset Icon Button` follows it (Large 10 → 8). Augustin: the inset button follows the Icon Button, not the other way round.
**Amended:** 6 Dec 2026 (16:35) — one set per emphasis (Button too); `Shape` Default · Round on both; widths linked to `size/control/*` (2xs 24 and 2xl 80 added).
**Amended:** 6 Dec 2026 (evening) — names in Title Case (012): `Icon Button / Solid`, `Tone=Brand`, `Size=Medium`…; default variant Medium; name "Icon Button".
**Figma:** "DS:77 Components" › Icon Button (`Icon Button / Solid · Default · Outline · Subtle`), Button (`Button / …`).

## What
- **One component set per emphasis**, for Button and Icon Button, like Material's separate button types (filled, tonal, outlined, standard). The emphasis is the set name, not a property.
  - Button: `Button / Solid · Default · Outline · Subtle`, 120 variants each.
  - Icon Button: `Icon Button / Solid · Default · Outline · Subtle`, 480 variants each (Subtle 512 with On Solid, 18 Dec).
- **Shared properties, same order:** Tone (Brand · Neutral · Danger; **+ On Solid on Icon Button / Subtle**) · Size (Small 32 · Medium 40 · Large 48 · Extra Large 64) · Shape (Default · Round) · [Width, Icon Button only] · State (Rest · Hovered · Pressed · Focused) · Disabled. Default variant: Medium.
- **Shape:** Default = the brand's radius (`radius/md`); Round = `radius/full` (pill for Button and Wide / Dropdown icon buttons, circle for square icon buttons). Variant, not a variable mode.
- **Same icon sizes as Button** (icon = label line height): Small 16 · Medium 16 · Large 20 · Extra Large 24. Material makes the icon-button icon one size bigger at 40 only; DS:77 keeps them equal so icon buttons sit next to buttons.
- **Width** (Icon Button), linked to `size/control/*`:

| Size | Narrow | Default (square) | Wide | Dropdown |
|---|---|---|---|---|
| Small 32 | 24 (`2xs`) | **32** (`sm`) | 40 (`md`) | hugs: 8 + 16 + 4 + 16 + 8 |
| Medium 40 | 32 (`sm`) | **40** (`md`) | 48 (`lg`) | hugs: 12 + 16 + 4 + 16 + 12 |
| Large 48 | 40 (`md`) | **48** (`lg`) | 64 (`xl`) | hugs: 12 + 20 + 4 + 20 + 12 |
| Extra Large 64 | 48 (`lg`) | **64** (`xl`) | 80 (`2xl`) | hugs: 16 + 24 + 4 + 24 + 16 |

  - Narrow / Wide = one control size down / up. Dropdown = icon + same-size chevron (`expand_more`, open = `expand_less`), opens a menu, gap `space/inset/xs` 4.
  - **Dropdown padding rule (13 Dec):** start from the icon's inset in the square button, (height − icon) ÷ 2, and round it down to the nearest inset token. Always a token, never a raw number.

| | Height − icon | ÷ 2 | Token |
|---|---|---|---|
| Icon Button Small | 32 − 16 | 8 | `inset/sm` 8 |
| Icon Button Medium | 40 − 16 | 12 | `inset/md` 12 |
| Icon Button Large | 48 − 20 | 14 | `inset/md` 12 |
| Icon Button Extra Large | 64 − 24 | 20 | `inset/lg` 16 |
| `.Inset Icon Button` Small | 24 − 16 | 4 | `inset/xs` 4 |
| `.Inset Icon Button` Medium | 32 − 16 | 8 | `inset/sm` 8 |
| `.Inset Icon Button` Large | 40 − 20 | 10 | `inset/sm` 8 |

- **Chevron (13 Dec):** `expand_more` / `expand_less` in every component (Icon Button, Split Button, Select, Phone Field, `.Inset Icon Button`). In Material Symbols Rounded it is the same drawing as `keyboard_arrow_down`.
- **Foundations:** `size/control/2xs` 24 (dense mouse-only controls) and `size/control/2xl` 80 (TV, large controls).
- Name: **Icon Button** (Material's name, Title Case).
- Icon exposed on the instance (`Name`). Accessible name required in code.

## Why
- Same API, sizes and icons as Button: they combine in toolbars and groups.
- Sets per emphasis: keeps each set small enough for Figma (max 480), like Material's components split by type.
- Shape as a variant: Augustin prefers variants to variable modes for this.
- Widths on the control scale: every width is a token; 24 and 80 are useful beyond icon buttons.
- Dropdown rule: one rule for every dropdown button, always on tokens (Work 043).
- On Solid on Subtle only: Subtle has no fill of its own, so it is the one that sits on top of a colour.

## Rejected
- One set with emphasis as a property (1,920 variants for Icon Button).
- Shape through a variable mode / brand-wide only.
- Separate "Icon Button / Dropdown" set; no width variants; always-hug icon button.
- Bigger icons on icon buttons than on buttons.
- Exact inset with raw numbers (14 / 20 on Icon Button, 10 on the inset button): tried 13 Dec, reverted.

## Open
- Selected (toggle) state: stays on after a press (bold in a toolbar, favourite, bookmark). Next, with Chip later.
- Loading state: after the Spinner.
- On Solid for Button / Subtle, other widths, Disabled: only when a real case needs it.
