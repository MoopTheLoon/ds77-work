# 011 — Icons, focus, opacity, layers

**Approved:** 6 Dec 2026 by Augustin. Draft: `docs/drafts/012-icons-focus-opacity-layers.md`.
**Amended:** 17 Dec 2026 by Augustin — **Focused = hover + ring** in most components (the hover state layer, 8 %, shows under the focus ring); **ring only** where a hover layer doesn't fit (fields: their 2 px focus border is the indicator). **The focus ring is always painted above neighbouring elements** (joined parts, groups, lists); code raises `:focus-visible` with a z-index, Figma can't restack joined parts by state.
**Amended:** 6 Dec 2026 by 012 — icon style is a brand setting (`icon/family`), default **Rounded** (Outlined isn't offered in Figma). Focus ring radius tokens `radius/focus/*`.
**Amended:** 6 Dec 2026 (evening) — `opacity/state/pressed` 10 → **16** (twice hovered). Approved by Augustin (option A, no shrink on press).

## What
- **Icons (Material Symbols, sizes 12–48 from 007):**
  - ~~Outlined~~ Brand setting `icon/family`: Rounded by default, Sharp possible. Filled only for a selected or active state.
  - Weight 300 by default; a brand value (200–400). 200 only for large or decorative icons.
  - Grade 0 in light mode, −25 in dark mode.
  - Optical size follows the icon size (20–48; 12 and 16 use 20).
- **Focus:** `focus/width` 2 px, `focus/offset` 2 px, colour 60 (light) / 40 (dark) (005). Ring radius = element radius + offset (008); in Figma `radius/focus/*` (radius + 4, the ring's outer edge). Meets WCAG 2.4.13 (AAA).
  - **Focused look (17 Dec):** hover layer + ring (buttons, toggles, icon buttons, button parts, in-field buttons, checkbox, radio, switch, chip, menu item, avatar). Fields: ring only.
  - **Stacking (17 Dec):** the ring is never hidden by a neighbour.
- **Opacity:** primitives `opacity/<%>`. Semantic: `opacity/state/hovered` 8, `opacity/state/pressed` **16**, `opacity/scrim` 40 (light) / 60 (dark). Never for disabled.
- **Layers (code only):** base 0 · sticky 100 · dropdown 200 · scrim 300 · modal 400 · toast 500 · tooltip 600.
- **Accessibility page (docs):** contrast rules, touch area, focus, reduced motion, colour never alone, checks on every build.

## Why
- Weight 300: thinner than the 400 default, as wanted, while staying readable at 16–20 px (icons that carry meaning need 3:1).
- Grade −25 in dark: light icons on dark backgrounds look heavier; a lower grade compensates without changing size.
- Focus 2 / 2: the simplest way to meet the AAA focus area (a 2 px perimeter, 3:1 change).
- Focused = hover + ring: the focused item reads as "the one you're on" by its fill too, not only by a thin line (Material does the same; Atlassian and Apple use the ring alone). Fields keep their own focus border: a tint inside a field looks like read-only.
- Pressed 16: Material's 8 / 10 relies on the ripple to show a press. Without a ripple, 10 can't be told from 8 on solid fills (colour difference 1.8). Pressed = twice hovered, like eBay Playbook (same one-layer model, no ripple): hovered → pressed becomes as visible as rest → hovered (about 7). All states still pass AA (lowest: brand solid pressed 4.50).
- Layers in steps of 100: common practice, room to insert later.
- Rounded as default (6 Dec): available in Figma, Augustin's choice; style per brand.

## Rejected
- Weight 200 as the default (too thin at small sizes).
- Writing / tone-of-voice page (not needed for DS:77).
- Outlined as the only style (not available in Figma).
- Pressed 10 without a ripple (invisible); a shrink on press (not wanted for now).
- A separate colour per state (Atlassian, Carbon): many more tokens, a second model.
- Focused = ring only everywhere (17 Dec): fine, but Augustin prefers the fill as a second cue.

## Documentation plan (agreed 6 Dec)
- Docs follow the rule in the index: final rules, complete, with visuals, short "why", no other systems named, no process.
- Free stack: Figma variables → free plugin (DTCG JSON) → Style Dictionary (code) → Storybook docs site (foundations + components), published for free. Docs written in the repo first.
- Supernova (free Starter, then $399 / month) and zeroheight stay optional.

## Consequences
- 003 amended: icon axes fixed (weight 300, grade 0 / −25); layer values; opacity semantic tokens.
- 17 Dec: 1,776 Focused variants updated in Components; the buttons recipe's Focused state carries the hover layer; every focusable contract has the Focused and stacking rules.

**Amended 24 Dec 2026 (072):** on photos the state layer is `text/default` at 16 / 32 % (was the scrim at 16 / 24 %).
**Amended 24 Dec 2026 (072):** `opacity/scrim` removed; `background/scrim` already holds its 40 / 60 %.
