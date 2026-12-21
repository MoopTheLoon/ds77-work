# Spec — Colour palette

How the DS:77 palette is built, why, and how to rebuild it.
Version 5 · 5 Dec 2026 · Status: **approved** — v5: one saturation curve for every scale (R4, R7), greys on the brand hue + brand grey (R7, R9), states as layers (R12). R10 removed.

---

## 1. Goals

1. **Any colour works.** Any brand colour (like picking an accent on Android) gets a full scale with the same contrast as every other scale. Nothing breaks.
2. **Charts fit in.** Data-viz colours come from the same palette, so they match the UI.
3. **Every rule has a reason** and, where possible, a source. Maths first; optical adjustments allowed, always written down (R11).
4. **Rebuildable.** Change the parameters, keep the rules, get a new palette. Example: a calmer palette in 10 years = one number changed.

---

## 2. How to rebuild

1. Edit `tools/palette/config.json` (all parameters are there, nothing else).
2. Run `python3 tools/palette/build.py`.
3. Read `tools/palette/report.md`. These must still pass:
   - grade gap 40 → ≥ 3:1, 50 → ≥ 4.5:1, 70 → ≥ 7:1, for any two scales;
   - random brand colours: same results;
   - chart colours: ≥ 3:1 against the page, in light and dark.
4. Output: `tools/palette/palette.json`.

---

## 3. Rules

Each rule: **what**, **why**, **source**, **parameter** (in `config.json`).

### R1 — A grade is a lightness
- **What:** grade = 100 − CIE L\*. Grade 0 = white, 100 = black. Every colour at the same grade has the same luminance.
- **Why:** WCAG contrast depends only on luminance. Same grade → same contrast, whatever the hue. That gives the "magic numbers": gap 40 → 3:1, 50 → 4.5:1, 70 → 7:1.
- **Source:** USWDS grades and magic numbers. Material's HCT "tone" is the same L\*; their docs state that a tone gap of 40 guarantees 3:1 and 50 guarantees 4.5:1.
- **Grades:** 5, 10, 20, 30, 40, 50, 60, 70, 80, 90, plus half steps 85, 94, 95, 96 for elevation surfaces only (decision 004: dark page 94, recessed 96, raised 90, overlay 85).
- **Parameter:** `grades` (which grades exist).

### R2 — Hue is measured in OKLCH
- **What:** hue angles use OKLCH, not HSL or CIE LCh.
- **Why:** OKLCH keeps hue steadier when lightness changes, especially in blue. In CIE Lab, a blue-to-white gradient turns purple. Its zero is exactly screen grey, so tinted greys are measured fairly. It is a web standard (CSS `oklch()`).
- **One model only:** hue and saturation are both OKLCH. Lightness is the grade (CIE L\*, R1), which is how WCAG contrast is measured. HCT (Material's model) was tried and dropped: it reads pure screen grey as slightly cyan (#777777 = chroma 1.8 at hue 210), which tints warm greys pink.
- **Source:** Björn Ottosson, Oklab (2020), now in CSS Color 4.
- **Parameter:** none (method).

### R3 — 12 hues, evenly spaced, anchored on red
- **What:** 12 hues every 30°, starting at 29° (the hue of screen red #FF0000).
- **Why:** even spacing = no gaps on the wheel (Augustin's choice). Anchoring on screen red makes red read as red; blue (269°, screen blue is 264°) and magenta (329°, screen magenta is 328°) also land on the screen primaries.
- **Parameter:** `hue_grid.count`, `hue_grid.anchor`, `hue_names`.

### R4 — One saturation curve for every scale
- **What:** saturation (OKLCH chroma) = peak × curve(grade). Peak = 0.15. The curve fades toward white and stays full toward black: curve = √sin(π × L\*/100) when L\* > 50 (grades 0–50), 1 when L\* ≤ 50 (grades 50–100). Lightness comes from the grade (R1); where the screen can't show the result, R5 applies.
- **Why:** light steps become large fills (banners, selected rows). At full saturation they looked loud (green 10 was #91F9A5). Fading only toward white calms them without a second palette, and dark steps keep their colour, so dark-mode red stays clearly apart from orange. The same curve drives the greys (R7): one rule for every scale, only the peak differs.
- **Values:** grade 5 = 40% of peak, 10 = 56%, 20 = 77%, 30 = 90%, 40 = 98%, 50 and darker = 100%.
- **Source:** Tailwind v4 and Radix scales: saturation is lowest at the light end (Tailwind red-50 ≈ 0.013, red-500 ≈ 0.24). Material keeps chroma flat (v4.3 followed it); we differ at the light end, by choice.
- **Contrast:** unchanged. Grades fix luminance, so every check in §5 gives the same numbers.
- **Tested and rejected (5 Dec):** fading toward both ends (dark red too close to orange), exponent 1 and 1.25 (light end too grey), a second low-saturation palette ("calm" E), see-through fills.
- **Parameter:** `chroma.oklch` (0.15), `chroma.fade` (0.5).

### R5 — Lightness first, saturation gives way
- **What:** if a colour can't be shown on screen, keep its lightness and lower its saturation until it fits.
- **Why:** lightness carries contrast. Saturation is the only thing we can give up without breaking R1.
- **Source:** Material HCT does the same: it keeps tone and reduces chroma until the colour is displayable.
- **Parameter:** none (method). Effect: dark cyan and light blue are slightly less saturated than other hues at the same grade.

### R6 — Warm hues turn toward orange as they darken
- **What:** hues between 50° and 125° (orange → lime) rotate up to −12° as they get darker than grade 30.
- **Why:** dark yellows and yellow-greens look olive or "dirty". Material's colour library flags dark yellow-greens as universally disliked and fixes them by changing lightness. We can't change lightness (R1), so we change hue a little instead.
- **Source:** Material Color Utilities, DislikeAnalyzer.
- **Parameter:** `warm_band.from`, `.to`, `.max_shift`, `.start_grade`.

### R7 — Greys: same curve, 8% of the colour peak, on the brand hue
- **What:** a pure grey, plus 6 tinted greys every 60°. Their saturation follows the R4 curve with peak = colour peak × 0.08 (= 0.012): faint near white, full tint from mid grey to black.
- **Hues:** slate sits on the default brand hue (violet, 299°); the others follow the wheel: clay 59° (orange), sand 119° (lime), sage 179° (teal), mist 239° (sky), slate 299° (violet), mauve 359° (pink). Every grey sits on one of the 12 colour hues.
- **Brand grey:** any brand gets a grey from its own hue with the same rule (R9). The 6 named greys stay available.
- **Why:** one curve and one ratio for every scale: change the colour peak, greys follow. Light greys stay almost neutral (large surfaces). Full tint near black gives dark pages a hint of the brand, as Material does: violet at grades 94 / 96 gives exactly Material's dark surfaces (#141218 / #0F0D13).
- **Source:** Material builds its neutral palettes from the brand colour, with flat chroma. Radix light greys ≈ 0.006 (ours ≈ 0.005 at grade 5).
- **Tested and rejected:** fading toward black too (v4.3: dark pages lose the tint), HCT chroma 6 (clay and mauve pink, R2), greys offset between colour hues (v4.3: none matched violet).
- **Parameter:** `neutrals.ratio` (0.08), `neutrals.base_name` + `neutrals.base_hue` (slate, 299).

### R8 — Dark mode: same rules, a bit less saturation
- **What:** dark mode uses exactly the same rules and grades. Only saturation changes: colours × 0.81, the same factor at every grade. Greys don't change.
- **Why:** saturated colours vibrate on dark backgrounds. One factor keeps R4's single rule. Same grades = same contrast rules in both modes.
- **Source:** Material 3 (Material Color Utilities, 2025 spec, phone, Tonal Spot): primary palette chroma 32 in light, 26 in dark (= × 0.8125). Its neutral palettes keep the same chroma in both modes. Which grade each role uses in dark mode is decided in the semantic layer, not here.
- **Parameter:** `dark.colour_factor` (0.8125), `dark.neutral_factor` (1).

### R9 — Any brand colour
- **What:** a brand colour only gives its **hue** (OKLCH angle). Lightness comes from R1, saturation from R4–R5. It also gets its own grey: same hue, R7 rule (`scale_from_seed` returns both).
- **Why:** this is the Material dynamic-colour idea: a tonal palette keeps hue and varies tone. Taking only the hue means no brand can break contrast or be louder than the rest.
- **Tested:** 48 brand colours (8 chosen, including yellow, olive, hot pink, + 40 random). Contrast per grade matches the pure grey within 8-bit rounding. Magic numbers still hold when brand scales are mixed with the palette.
- **Note:** the brand's exact hex is usually not a step. It sits close to one (your violet #8A5CB3 ≈ violet 50).

### R10 — Removed (5 Dec 2026)
- Vivid steps (grades 30–70 at saturation × 1.27) were removed: the palette gets **no additions**. If one scale needs extra steps, the palette rule is wrong and should be fixed instead (Augustin). They were not used anywhere.

### R11 — Optical adjustments
- **What:** maths sets every value. When a result **looks** wrong, we may adjust it by eye, but only through `config.json → optical`, one entry per hue or grey, each with its **reason**.
- **Allowed:** small hue shifts (`hue_shift`, degrees) and saturation factors (`chroma_factor`). **Never lightness:** that would break contrast (R1).
- **Rule:** every adjustment must still pass all checks in `report.md`.
- **Current adjustments:** none. (The ×0.7 on clay, sand, sage was removed: it named scales by hand and couldn't extend to new hues.)

### R12 — Alpha twins and states
- **Alpha twins:** every step of every scale has an alpha twin, per mode: the see-through colour that looks exactly like that step on the page background (light: white; dark: the dark page, grade 94). For see-through fills only (dividers, overlays on images, scrims).
- **States (v5):** hover and pressed = the element's own text or icon colour laid on top, at **8%** (hover) and **10%** (pressed). One rule for every element: solid, tonal, ghost, list row, card; on any background.
- **Why changed:** "next step" failed in dark mode on coloured fills (70 → 50 pressed: 3.5:1), and its steps were uneven (5 then 10). Layers move every fill the same visible amount and keep text contrast: every state of every role passes AA (worst 5.2:1 light, 5.7:1 dark).
- **Figma:** a hovered or pressed variant has two fills: its colour + its text colour at 8% / 10% (`opacity/8`, `opacity/10`).
- **Source:** Material 3 state layers (hover 0.08, pressed 0.10; md.sys.state tokens). eBay Playbook and MUI use the same technique. Radix: alpha step per scale.
- **Check:** alpha twins, worst difference after blending: 0.48 / 255 (identical hex). States: `roles-report.md`.
- **Parameter:** `alpha.light_bg`, `alpha.dark_bg_grade`; state opacities in `roles.py` (`MAP.states`).

---

## 4. Data visualisation

### D1 — Chart colours come from the palette
- **What:** no separate chart palette. Chart colours are steps of the 12 hues.
- **Why:** they match the UI by construction and follow the same contrast rules.
- **Source:** Carbon's chart palettes are a subset of the IBM palette.

### D2 — Categorical: no status hues, vary hue and lightness, ordered for every eye
- **What:** chart categories use the 8 hues that are **not** status hues (status = red, orange, green, blue by default; warning = orange since 5 Dec 2026). Each takes one grade among 40, 50, 60, 70. Picked one by one: each next colour is the one farthest from all colours already picked, for normal vision and three simulated colour-vision deficiencies. Starts with the brand hue.
- **Order today:** violet 50 · pink 70 · teal 40 · amber 40 · lime 60 · magenta 60 · cyan 70 · sky 60.
- **How many:** up to **6** — safe for every type of vision (worst distance ≥ 8). **7–8** allowed only with direct labels. More than 8: group into "Other" or split the chart.
- **Why:** a red or green bar reads as "error" or "success", so status hues stay out. Colours of equal lightness collapse for colour-blind readers; lightness differences fix it.
- **Contrast:** grades 40–70 give ≥ 3:1 against white (WCAG 1.4.11 for chart marks). Dark mode uses the mirrored grade around the dark page (94 − grade).
- **Tested (v3):** a 5th lightness level (80) barely helps (8 colours: 4.6 → 4.9), so we keep 4.
- **Source:** Petroff 2021 (min perceptual distance incl. colour-vision deficiency, and min lightness distance); Machado et al. 2009 (simulation model); Carbon (order maximises contrast between neighbours; alert colours kept apart); EU data-viz guide (colour-blind-safe categorical sets are rare above a few colours).
- **Parameter:** `dataviz.categorical_grades`, `dataviz.first`, `dataviz.exclude_hues`, `dataviz.max_categories`.

### D3 — Sequential: one hue, steadily darker
- **What:** one hue, grades 10 → 90.
- **Why:** people read lightness changes as data changes far better than hue changes. Lightness must change steadily.
- **Source:** Matplotlib colormap guidance (perceptually uniform, monotonic lightness).
- **Parameter:** `dataviz.sequential_grades`.

### D4 — Diverging: two hues, same lightness at both ends, grey middle
- **What:** hue A 70 → 50 → 30 · grey 10 · hue B 30 → 50 → 70.
- **Why:** both extremes must look equally strong; the middle must look neutral.
- **Source:** ColorSchemes.jl guidance (extremes of equal lightness); Carbon (red–cyan for hot/cold, purple–teal otherwise).
- **Parameter:** `dataviz.diverging_pairs`.

### D5 — Status colours stay separate
- **What:** danger, warning, success, info hues are never used as chart categories (enforced by D2).
- **Why:** a red bar would read as "error".
- **Source:** Carbon keeps its alert palette separate from chart palettes.

### D6 — Never colour alone
- **What:** charts always add labels, patterns or direct labels; lines get markers.
- **Why:** WCAG 1.4.1 (use of colour), and no palette is safe for every eye at every size.

---

## 5. Current results (from `report.md`)

| Check | Result | Target |
|---|---|---|
| Gap 40, any two scales | 3.45:1 | ≥ 3:1 |
| Gap 50 | 4.96:1 | ≥ 4.5:1 |
| Gap 70 | 9.98:1 | ≥ 7:1 |
| 48 brand colours mixed in | 3.44 / 4.95 / 9.98 | same |
| Chart colours vs page | 3.17:1 light · 3.57:1 dark (page grey-94) | ≥ 3:1 |
| Chart colours, worst distance, 6 colours (normal / protan / deutan / tritan) | 11.2 / 11.9 / 9.6 / 10.6 | ≥ 8 |
| Same, 8 colours | 10.7 / 5.0 / 4.6 / 9.6 | labels required |

Distance = ΔE in OKLab × 100.

## 6. Known limits
- Contrast is WCAG 2.2 (the gate). APCA is not used yet.
- sRGB only. Wide-gamut (P3) could add saturation later without changing grades.
- Chart distances shrink as categories grow: 6 is the safe maximum, 8 the hard maximum.
- A brand's exact hex is not preserved, only its hue.

## 7. Sources
- USWDS colour tokens, magic numbers, vivid grades — designsystem.digital.gov/design-tokens/color/overview
- Material Color Utilities (HCT, tonal palettes, contrast, DislikeAnalyzer) — github.com/material-foundation/material-color-utilities
- Björn Ottosson, Oklab — bottosson.github.io/posts/oklab
- Tailwind CSS v4 colour scale (OKLCH) — tailwindcss.com/docs/colors
- Material 3 state layers — m3.material.io/foundations/interaction/states
- Stripe, Designing accessible color systems — stripe.com/blog/accessible-color-systems
- Evil Martians, Harmony — evilmartians.com/opensource/harmony
- Radix Colors, composing a palette — radix-ui.com/colors/docs/palette-composition/composing-a-palette
- Material 2 dark theme — m2.material.io/design/color/dark-theme · GitLab UI "Reduce saturation" · Atlassian tokens changelog
- Carbon data-viz colour palettes — carbondesignsystem.com/data-visualization/color-palettes
- Petroff, Accessible Color Sequences for Data Visualization (2021) — arxiv.org/abs/2107.02270
- Machado, Oliveira, Fernandes, A Physiologically-based Model for Simulation of Color Vision Deficiency (2009)
- Matplotlib colormap guidance — matplotlib.org
- ColorSchemes.jl good practice — juliagraphics.github.io/ColorSchemes.jl
- EU Data Visualisation Guide, accessible colour palettes — data.europa.eu/apps/data-visualisation-guide
- WCAG 2.2 Understanding 1.4.11 Non-text Contrast — w3.org/WAI/WCAG22/Understanding/non-text-contrast
