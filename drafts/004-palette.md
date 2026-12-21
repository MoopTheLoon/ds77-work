# 004 — Palette (values)

**Status: DRAFT v3 — waiting for Augustin.** Full rules: `docs/specs/colour-palette.md`.

## Decided
- Default brand: violet (#8A5CB3).
- 12 hues, evenly spaced every 30° (Augustin's choice of 12 → 360 / 12). Small adjustments allowed, always by a written rule.
- Neutrals: pure grey + 6 tinted greys, one per 60° slice (each matches 2 hues).
- Grades: lightness, higher = darker (decision 001).

## v1 proposal
- Grades: 5, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95.
- Hues (OKLCH angle): violet 307 · magenta 337 · pink 7 · red 37 · orange 67 · amber 97 · lime 127 · green 157 · teal 187 · cyan 217 · blue 247 · indigo 277.
- Neutrals: grey (pure) · mauve 322 · clay 22 · sand 82 · sage 142 · mist 202 · slate 262.
- Dark palette: same grades, less saturation (×0.85 on light grades, ×0.6 on dark grades).
- Generator: `tools/palette/gen.py` → `tools/palette/palette-v1.json`.

## Checked (all 19 scales, any two colours, light palette)
- Grade gap ≥ 40 → ≥ 3.44:1 (target 3:1)
- Grade gap ≥ 50 → ≥ 4.96:1 (target 4.5:1)
- Grade gap ≥ 70 → ≥ 9.99:1 (target 7:1)

## Known issues in v1
- Even spacing puts red at 37°, slightly orange ("tomato"). A classic red sits near 29°.
- Amber 30–60 looks olive/mustard (yellow problem).
- Brand violet #8A5CB3 is not an exact step: generated violet 50 is more saturated (#9D53D9).
- Names are placeholders.

## v2 (4 Dec) — answers to v1
- Red not red enough → grid re-anchored on pure red. Brand violet only needs to be close, not exact.
- Rules (in `tools/palette/gen.py`):
  1. 12 hues every 30°, anchored on pure sRGB red (OKLCH 29°): red 29 · orange 59 · amber 89 · lime 119 · green 149 · teal 179 · cyan 209 · sky 239 · blue 269 · violet 299 · magenta 329 · pink 359. Red, blue and magenta land on the screen primaries.
  2. Same grade = same lightness for every hue → identical contrast against white, black and each other.
  3. Same target saturation curve for every hue (peak 0.15). A hue only goes below it where screens can't show more (mainly dark cyan and light blue).
  4. Warm-yellow band (50–125°): darker grades turn up to 12° toward orange, so they stay golden instead of olive.
  5. Neutrals: pure grey + 6 tinted greys centred between each pair of hues.
  6. Dark palette: same grades, less saturation.
- Brand violet #8A5CB3 ≈ violet 50 #8963C7 (8° hue gap, close).
- Contrast check unchanged: gap 40 → ≥ 3.44:1, 50 → ≥ 4.96:1, 70 → ≥ 9.98:1, across all scales.
- Output: `tools/palette/palette-v2.json`.

## v3 (4 Dec) — rules written as a spec
- Goals added: any brand colour must work (Material-style), charts must fit, every rule justified, palette rebuildable from parameters.
- All parameters now in `tools/palette/config.json`; `build.py` makes `palette.json` + `report.md`.
- Tested 48 brand colours: same contrast per grade.
- Data viz added: categorical (hue + lightness, ordered for colour-blind readers), sequential, diverging.
- Neutrals: tint follows the hue curve at 10% (was a flat 0.02, too strong). Warm greys × 0.7 (optical adjustment).
- Vivid steps (grades 30–70) for personality, same contrast.
- Optical adjustments allowed, listed in config with reasons.

## Feedback on v3 (4 Dec)
- Greys v3 (10% of hue curve, warm × 0.7): approved.
- Vivid too vivid. Measured vs Material 3 baseline purple (OKLCH chroma): Material ~0.13 flat from tone 70 to 10; ours normal 0.13–0.15 mid but drops in darks (0.07 at grade 90); ours vivid 0.20–0.24.
- Proposed: (a) richer darks — hold normal saturation at ≥ 90% of peak for grades above 50, like Material; (b) softer vivid — peak 0.19 instead of 0.24 (≈ +27% over normal). Waiting for Augustin.

## v3.2 (4 Dec)
- Vivid: softer level chosen (peak 0.19, ≈ +27%).
- Richer darks: `dark_hold` 0.9 (Material-style). Waiting for Augustin's eye on the result.
- Charts: status hues excluded; 6 categories safe, 8 maximum with labels. Default status hues: danger red, warning amber, success green, info blue.
- Status hues approved: danger red, warning amber, success green, info blue.
- Richer darks (hold 0.9) not convincing. Compared with real Material 3 palettes (generated with Google's Material Color Utilities, chroma 48, same lightness as our grades): options A (old), C (hold 0.6), B (hold 0.9) vs Material. Waiting for Augustin's pick.
- Option D added: our lights and mids + Material's method for darks (constant HCT chroma, from our grade 50). Same lightness as every other option.
- Comparison page (all options, switch or compare two): https://claude.ai/artifact/H3ikRgUBjZn8zUFnjQbUzv · source in `tools/palette/compare/`.
- Chart count (6 vs 8) does not change the palette: it only sets how many chart colour tokens exist and the label rule.
- Augustin likes D but wants no darks-only rule. B removed from the page. Option E added: one rule for every grade, constant HCT saturation (54, the median of our grade-50 colours), screen limits the rest. Side effect: light yellows/limes become very bright (lime 5 = #D5FF8C).

## Option F: E + evenness cap (4 Dec 2026)

Problem with E: at light grades, sRGB lets yellow-greens hold far more colour than other hues. Lime-5 reached HCT chroma 52 when the typical hue at grade 5 reached 13, so it looked neon.

Rule: at each grade, no hue may be more than 1.5× as saturated as the median hue at that grade. Lightness is untouched, so contrast is unchanged (max luminance difference vs E: 0.003).

- Measured, not hand-picked per hue. It applies to every hue and every grade.
- What it changes: lime, green, teal and cyan at grades 5–10 (lime-5 #D5FF8C → #E9F6CC). Darks barely move.
- Amber was not an outlier once measured; green and teal were.
- 1.5 is the only tuned number (chosen by eye, like the 0.7 for warm greys).

Script: tools/palette/compare/f-evenness-cap.mjs.

## Decision (4 Dec 2026): E
- Augustin chose E: Material's rule as it is. Every hue, every grade: constant HCT saturation (54), only lightness changes, the screen limits the rest. No cap.
- F rejected: it is computed, but it adds a second limit and depends on the set of hues.
- Bright light limes/greens are accepted. Large surfaces will be handled in the semantic layer (e.g. tinted greys), not in the palette.
- Next: greys under the same logic, then update build.py, config, spec, checks.

## v4 built (4 Dec 2026)
- Greys: option 1 chosen (Material's way): same rule, constant HCT chroma 6, no correction. ×0.7 on clay/sand/sage removed.
- Generator now uses HCT: `tools/palette/hct.py` (Python port, matches Google's library within 1/255).
- Spec updated to v4 (R4, R7, R9, R10, R11). All checks still pass (report.md).
- Page shows greys v3 vs new. Side effect to judge: clay and mauve light grades are visibly warmer/pinker (clay-5 #F3F0EF → #FFEDE6).
- Open: R8 dark mode still uses two factors (light/dark grades). Propose one factor.

## v4.1 (4 Dec 2026)
- Dark mode follows Material: same rules and grades, colours × 0.81 at every grade (Material Tonal Spot: 32 → 26), greys unchanged. Two-factor split removed.
- One axis, one model: hue held in OKLCH (R2), saturation in HCT (R4), lightness L* (R1). Matches option E as shown, except blue 80–95: deeper, more ultramarine (hue now held exactly at blue's angle).
- Page simplified: colours (v4 only), greys before/now toggle, light/dark mode palette toggle.

## Greys v4 rejected, proposal (4 Dec 2026)
- Augustin: v4 greys not good. Clay and mauve don't look grey. Light grades must be almost imperceptible.
- Cause found: HCT's zero is not screen grey. It reads pure grey #777777 as chroma 1.8 at hue 210 (cyan-blue). So "chroma 6" is weak toward cyan/blue and strong toward red/pink (clay, mauve). Fine for colours (2 on 54), wrong for greys (2 on 6).
- Material does tint its greys (hue of the source colour, small constant chroma) and accepts visible tints: baseline surface #FEF7FF.
- Proposal (differs from Material, Augustin to decide): grey tint in OKLCH (zero = screen grey exactly), chroma = 0.012 × sin(π·L*/100): strongest at mid, zero at white and black. Same for every grey, no names. Radix and Tailwind greys also fade toward white. Page: v3 / v4 / Proposal.

## v4.2 — one colour model (4 Dec 2026)
- Augustin: no mix of two models. Chosen: OKLCH only (hue and saturation); lightness = grade (L*, the WCAG ruler).
- E in OKLCH = constant chroma 0.15 (the old v3 peak, without the curve). Reproduces E (median difference 0/255). Vivid = 0.19, as approved.
- HCT code removed (in git history).
- Greys pending: A constant 0.006, or B fades (0.012 × sin). Page: v3 / A / B.

## Greys decided (4 Dec 2026): B
- Tint fades toward white and black (0.012 × sin). Same shape the colours get from the screen limit; greys are too faint to hit it, so the curve does it on purpose.
- Colour foundations decided: next is mapping semantic roles to grades.

- Option C (greys follow the screen limit, peak at grade 30) tested and dropped: more complex to rebuild, no visible difference (≤ 0.002). B stays.

## Greys final (4 Dec 2026): medium fade
- Augustin chose medium fade: 0.012 × √sin(π·L*/100). Grade 5 ≈ 0.005 (Radix ≈ 0.006), mid 0.012, grade 95 ≈ 0.004. Compared on the page with Material (flat), light fade (0.25) and full fade (1).
