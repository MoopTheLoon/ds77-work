# 007 — Space and size

**Amended:** 25 Dec 2026 by 082 — control heights are now xs 24 · sm 32 · md 40 · lg 48 · xl 56 · 2xl 64 · 3xl 80 · 4xl 96; base size 56 added.
**Amended:** 17 Dec 2026 (Work ✅ 055, Augustin: "go for 2 px, add the 3xs token") — new gap step `space/gap/3xs` = **2** (`size/2`, same in both densities). First use: the gap between menu items.
**Amended:** 6 Dec 2026 by 009 — container padding (cards, panels, dialogs) changes with density; control padding stays fixed.
**Amended:** 6 Dec 2026 by 012 / 013 — `space/inset/2xl` 32; `size/control/2xs` 24 and `2xl` 80; hidden scale 6 / 28 / 36 for radii.
**Amended:** 6 Dec 2026 (evening) — `size/control/default` = **40 comfortable / 32 compact** (was 48 / 40). Approved by Augustin. The look and the touch area are now separate: `size/target/min` (44 / 24) handles fingers, so the default control no longer needs to be 48. Matches the default button (Medium, like Material's default 40 with a 48 touch target).
**Approved:** 6 Dec 2026 by Augustin. Draft: `docs/drafts/008-space-and-size.md`. Page: "DS:77 space and size".

## What
- **Unit:** px. 1 px = 1 dp (Android) = 1 pt (iOS). Code exports rem (web), dp, pt.
- **Grid:** 4 px, plus 2 px for fine details.
- **Scale (primitives `size/<px>`):** 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128 (+ hidden 6, 28, 36 for radii).
- **Gap** (space between things, small or large), `space/gap/*`:
  3xs 2 · 2xs 4 · xs 8 · sm 12 · md 16 · lg 24 · xl 32 · 2xl 48 · 3xl 64. No 20 or 40: from 8 up, each step is about ×1.5. 3xs is for touching items that must stay one block but never touch (menu items).
- **Inset** (padding inside a component), `space/inset/*`: xs 4 · sm 8 · md 12 · lg 16 · xl 24 · 2xl 32. Never changes with density.
- **Control heights**, `size/control/*`: 2xs 24 · sm 32 · md 40 · lg 48 · xl 64 · 2xl 80. **Default (`size/control/default`, Density): 40 comfortable, 32 compact (mouse-only).**
- **Touch area minimum**, `size/target/min`: 44 (WCAG 2.5.5 AAA, Apple). A smaller control gets invisible padding. Mouse-only screens may go to 24 (2.5.8 AA only): reported as AA.
- **Icons** (Material Symbols), `size/icon/*`: 12 · 16 · 20 · 24 (default) · 32 · 40 · 48. Optical size from Material Symbols (20–48; 12 and 16 use 20). 12 only for very small spots (tags, metadata).
- **Borders**, `border-width/*`: 1 (default), 2 (strong, selected). Focus ring: decided with Focus.

## Why
- 4 px grid: Material baseline, same grid as our line heights. Scale between Atlassian (0–80) and Carbon (2–160).
- One gap ladder: Salt uses one spacing scale for spacing and padding; "section" tokens were dropped as an invented extra.
- Inset fixed: Material keeps padding when density changes; only size changes.
- Default 40 / 32: Material's default button is 40 with a 48 touch target; Carbon / Polaris / Fluent default 40; Carbon's compact controls 32. The touch area does the job for fingers.
- 44: AAA, Apple, SAP cozy.
- 12 px icons: Atlassian (downscaled 16s, used sparingly), Salt (12 px floor).
- px over dp: Figma, CSS and most systems use px; Material itself says use px on the web.
- 3xs (17 Dec): a 2 px gap keeps hover, focus and selected items from touching while the list still reads as one block (Work 055 compared 0 / 2 / 4). It goes on the gap ladder rather than using the `size/2` primitive directly: components only use semantic tokens.

## Rejected
- 6 in the scale (Atlassian has it) — later added hidden, for radii only.
- dp as the unit.
- "Section" spacing tokens.
- Density as "one step down everywhere"; two switches (density + input).
- Default control 48 / 40 (visible height = touch size).
- Menu items with no gap (0) or 4 (Work 055).

## Moved to Layout
- Densities: compact (dashboards), comfortable (default), spacious (marketing sites), TV later. Tablet and wider looked right; phones did not. Lead: Salt's mobile density has its own smaller formula.
- Page margins (16 / 24 placeholder, Material) and how density and breakpoint combine.

## Later, with components
- One size name = one height across controls (Carbon, Spectrum). Small items (tags, badges) get their own shorter ladder that meets controls at the top size (Carbon tags 18 / 24 / 32).
- Wire density into components: a component's default size points to `size/control/default`, so Compact makes it shorter. Not done yet (Button sizes are fixed variants).

## Consequences
- 003 amended: `Density` holds control height and gap; inset leaves Density (fixed, in `Base`). Density values come with Layout.
