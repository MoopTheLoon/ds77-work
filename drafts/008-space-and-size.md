# 008 — Space and size

**Status: APPROVED 6 Dec 2026 → `decisions/007-space-and-size.md`** (review 6 list). Earlier sections kept as history. Structure from 003 (`.Scale` size primitives; `space/inset|gap|section`; `Density` collection: Comfortable / Compact; `Breakpoint` holds section spacing). Scope from 002 (density axis from the start; AAA for text, AA minimum for the rest). Page: "DS:77 space and size".

## Proposal
1. **Grid:** 4 px, plus 2 px for fine details (borders, icon nudges). Same grid as type line heights.
2. **Scale (primitives):** 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128 (`size/<px>`, rem in code).
3. **Semantic spacing:**
   - `space/inset` xs / sm / md / lg / xl = 4 / 8 / 12 / 16 / 24 (padding inside a component).
   - `space/gap` xs / sm / md / lg / xl = 4 / 8 / 12 / 16 / 24 (space between items).
   - `space/section` sm / md / lg = 32 / 48 / 64 (space between blocks of a page).
4. **One rule for every context: move one step along the scale.**
   - Compact density: inset, gap and control heights one step down.
   - Phones: sections one step down (same idea as display type: one step per breakpoint group).
5. **Control heights:** sm / md / lg / xl = 32 / 40 / 48 / 64. Default: 48 in Comfortable (touch), 40 in Compact (pointer).
6. **Targets:** Comfortable (touch) ≥ 48 × 48 (Material, Android); Compact (pointer) ≥ 24 × 24 (WCAG 2.5.8 AA), visual controls 40 by default. Small icons keep their visual size; the hit area grows with padding.
7. **Icon sizes:** 16 / 20 / 24 (default) / 32 / 40 / 48 — Material Symbols optical sizes 20–48.
8. **Border widths:** 1 (default), 2 (strong, selected). Focus ring handled in Focus.

## Benchmarks
| System | Base | Scale |
|---|---|---|
| Atlassian | 8 px | 0, 2, 4, 6, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80 |
| Carbon | 2 / 4 / 8 | 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160 |
| USWDS | 8 px | 1, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 120, 160 |
| Material | 4 dp baseline, 8 dp layout | density: −4 dp per step |

- Controls: Carbon xs / sm / md / lg = 24 / 32 / 40 / 48 (+ 64, 80); 40 is the common default (Carbon, Polaris, Fluent). Material 3 buttons 40, touch target 48.
- Targets: WCAG 2.5.8 AA 24 × 24; 2.5.5 AAA 44 × 44; Apple 44 pt; Material 48 dp (≈ 9 mm), 8 dp apart.

## Review 1 (6 Dec, Augustin)
- Scale: no 6; keep 96 and 128. **Agreed.**
- Default control 48 (touch) / 40 (pointer). **Agreed.**
- Units: values written in px; note once that 1 px = 1 dp (Android) = 1 pt (iOS). Code exports rem (web), dp, pt. Proposed.
- Touch target: 44 (AAA 2.5.5, Apple, SAP cozy) as the minimum touch area, not a height. Compact (pointer) passes AA only (24). Proposed.
- Icons below 16: Atlassian has 12 (downscaled, sparingly, tags and bylines). Carbon starts at 16; Material Symbols optical sizes start at 20. To decide with Iconography (depends on the icon set).
- Inset and gap: same values, two names. Atlassian and Carbon have one scale and no inset/gap split. Open.
- Density: "one step down" is too simple. Models: mode per app, same font (SAP cozy/compact: 44 to 32; Material: -4 per step, 3 steps); platform scale (Spectrum: mobile 1.25x desktop, text included); no mode, size per component (Carbon, Atlassian). A bigger density (TV) may come later. Open; test with real components.
- **To keep in mind for components:** one size name = one height across controls (Carbon, Spectrum: button, input, tabs sm/md/lg = 32/40/48). Small items (tag, badge) have their own shorter ladder that lines up with controls at the top size (Carbon tags 18/24/32; large tag sits next to 32 px controls). Decide when we do component variants.

## Review 2 (6 Dec, Augustin)
- Units: **px. Agreed.**
- Small items (tag, badge): own shorter ladder. **Agreed in principle**; values with component variants.
- Icons: Material Symbols (already decided in 001/003). Add **12** for very small icons. **Agreed.** Optical size from Material Symbols (opsz 20–48; 12 and 16 use opsz 20).
- Inset / gap: Claude's advice changed: keep the split, because density moves layout spacing but not component padding. Open.
- Density: Augustin sees it as layout spacing more than component size. Benchmarks: Google Sites (spacing between content only), Cloudscape (padding and margins, 4 px steps, text fixed), Salt (4 densities, everything scales, incl. a larger one), Radix (scaling 90–110 %, text too), Ant (compact algorithm), Material (component height only). Proposal: density = layout spacing (gap, section), 3 levels; control heights follow input (touch / pointer). Open.

## Review 3 (6 Dec)
- Augustin: unsure about density + breakpoint both moving spacing; does not like 20 and 40 gaps.
- Benchmarks: Material changes only page margins with window size (16 compact, 24 medium and wider); Carbon keeps spacing fixed, the grid has a fixed margin per breakpoint and a 32 px gutter; Salt and Cloudscape: density moves spacing, breakpoints only the layout.
- New proposal (page updated): breakpoint never touches spacing tokens, only Layout (page margin 16 / 24 for now). Density alone moves gap and section, one step on the spacing steps 0, 2, 4, 8, 12, 16, 24, 32, 48, 64, 96, 128 (size scale keeps 20, 40, 80 for heights and icons). Gap 12 / 16 / 24, section 32 / 48 / 64 (compact / default / spacious). Open.

## Review 4 (6 Dec)
- Augustin likes Material and Carbon; wants customisable but simple; two switches (input + density) were confusing.
- Simplified proposal (page updated): one Density switch, Comfortable (default, touch) / Compact (mouse only), as in SAP and Cloudscape. It changes control height (48 / 40), touch area (44 / 24), gaps (16 / 12) and sections (48 / 32). Padding inside components and text stay. Breakpoint changes only page margins (Layout). This matches 002/003 (Density collection, Comfortable / Compact); only change: inset stays fixed. A third level (spacious) can be added later without changing the model. Open.

## Review 5 (6 Dec)
- Augustin: system must be ready for more densities (dashboard condensed, commercial site spacious, maybe TV). Asked if "sections" exists elsewhere; a phone layout with 24 px padding feels like density; breakpoint switch on the page should keep the arrangement.
- New proposal (page updated):
  - Three densities from the start: compact (dashboards, mouse), comfortable (default), spacious (marketing sites). More can be added (TV).
  - No "section" tokens: one gap ladder 2xs–3xl = 4, 8, 12, 16, 24, 32, 48, 64 for all space between things. Density moves the whole ladder one step on the spacing steps.
  - Padding inside components (inset) and text: fixed.
  - Control height 40 / 48 / 48; touch area 24 / 44 / 44.
  - Page margin = one table, breakpoint × density: phones 16 / 16 / 24, tablet and wider 16 / 24 / 32.
- Open.

## Review 6 (6 Dec) — split
- Augustin: tablet+ densities look right; phones don't. Density and breakpoint are either one parameter or two bound ones. "Marketing sites", not "websites".
- Lead: Salt's mobile density uses its own spacing formula (smaller steps); on phones density should move less.
- **Moved to Layout (009):** densities, page margins, how density and breakpoint combine, tested on real phone / tablet / desktop frames with the grid.
- **To approve now (008):** px; 4 px grid; scale 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128; gap ladder 2xs–3xl = 4–64 (no 20/40); inset fixed 4/8/12/16/24; control heights 32/40/48/64 (default 48, 40 on mouse-only); touch area ≥ 44 (AAA); small items' shorter ladder decided with components; icons 12/16/20/24/32/40/48 with Material Symbols optical size; borders 1/2.
