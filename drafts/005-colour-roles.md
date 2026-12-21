# 005 — Colour roles (grades per role)

**Status: DRAFT — research, waiting for Augustin.** Builds on `specs/colour-palette.md`.

## Method
- A grade is a lightness, so every contrast rule is a gap between two grades.
- Gaps on our grades: 3:1 → 40 · 4.5:1 → 50 (grade 50 on white is 4.48, so text on white needs ≥ 60) · 7:1 → ~65 (70 on our grades).
- Measure text from the darkest surface it can sit on.
- Build checks every role on every background, reports AAA / AA.

## Decided (4 Dec 2026)
- Page background in light mode: settle with elevation.
- Dividers may be subtle. 3:1 only where WCAG 1.4.11 needs it.

## WCAG 1.4.11 — what needs 3:1 (W3C Understanding)
- Input borders, when the border is what shows it's an input.
- Checkbox / radio outline and check mark; toggle and slider track/thumb.
- Icons that carry meaning (close, dropdown arrow, status).
- Selected / checked indicators. Focus indicators.
- Not required: button boundaries (if the label identifies it), hover effects, disabled controls, decorative dividers.
- Hover: not required to reach 3:1, but nothing may lose contrast when hovered.

## Secondary text — references (measured)
| System | Token | On | Ratio | Level |
|---|---|---|---|---|
| Material 3 | on-surface-variant #49454F | surface #FEF7FF | 8.88 | AAA |
| Atlassian | text.subtle #505258 | white | 7.81 | AAA |
| Atlassian | text.subtlest #6B6E76 (placeholder, metadata) | white | 5.10 | AA |
| Radix | step 11 (slate #60646C) | white | 5.94 | AA |
| Atlassian | border.input #8590A2 | white | 3.23 | 3:1 |

Ours: grey-70 = 9.3 on white, 7.2 on grey-10 (AAA everywhere). grey-60 = 6.5 on white, 5.0 on grey-10 (AA).
Page: "Secondary text: AA or AAA?" with a toggle.

## States (hover / pressed) — options
- **Next shade (solid):** hover = next grade, pressed = the one after. Radix: steps 3/4/5 (bg normal/hover/pressed), 9/10 (solid/hover). Atlassian: dedicated hovered/pressed tokens. Predictable contrast, every value is a palette colour.
- **State layer (alpha):** Material 3 puts the content colour on top at 8% (hover), 10% (focus, pressed), 16% (dragged). One rule for all components and any surface; the result is not a palette colour, contrast must be computed after blending.
- Gap: a transparent element (ghost button, list row, icon button) has no grade to step from, and sits on different surfaces.

## Alpha colours — uses (Radix, Atlassian, Material)
- Hover/pressed for transparent elements on any surface.
- Overlays / scrims behind dialogs.
- Borders and dividers on images or mixed surfaces.
- Shadows.
- Radix: every step has an alpha twin that looks the same on the page background.
- Not for text: contrast depends on what's behind.

## Update (4 Dec 2026)
- Approved: secondary text AAA (grey-70) + a third AA level (grey-60) for placeholders, helper text, metadata.
- Approved: dividers subtle unless WCAG 1.4.11 needs 3:1.
- Augustin likes Radix's alpha twin per step (exact match on the page). Alpha can exist at primitive level without every step being mapped to a semantic token.

## States + alpha — how others do it
| System | Filled elements (solid button) | Transparent elements (ghost, list row, icon button) |
|---|---|---|
| Material 3 | state layer: content colour at 8% / 10% on top | same state layer |
| Atlassian | dedicated solid hovered/pressed tokens | transparent neutral tokens (neutral.subtle.hovered/pressed) |
| Radix Themes | next solid step (9 → 10) | alpha steps (a3, a4) |
| Primer (GitHub) | dedicated tokens | bgColor-transparent + translucent hover |
| Wikimedia Codex | solid steps | quiet button hover = alpha |
Pattern: almost everyone uses alpha for transparent elements. They differ on filled ones.

## Decision (4 Dec 2026): approved → spec R12
- One rule: hover = next step, pressed = the one after.
- Filled → solid step. Transparent → the same step's alpha twin.
- Every step gets an alpha twin (primitive layer), Radix-style.

## Alpha twins built (4 Dec 2026)
- build.py makes an alpha twin for every step, per mode (light on white, dark on grey-95, provisional). Check: worst 0.47/255 after blending = identical hex.
- Page: "States on any background" demo (page, card, grey area, image; neutral + brand ghost buttons, list rows; frozen rest/hover/pressed + live).

## Approved (4 Dec 2026)
- States rule + alpha twins approved after the demo. Now spec rule R12.
- Next: elevation (settles page backgrounds), then role → grade mapping.

## Mapping v1 (5 Dec 2026) — proposal
Generator: `tools/palette/roles.py` → `roles.json` + `roles-report.md`. Page: DS:77 colour roles.
Text checked on every surface of its mode and on the subtle/default tinted backgrounds of every role.

| Role | Light | Dark | Worst light | Worst dark |
|---|---|---|---|---|
| text/default | 90 | 10 | 13.3 AAA | 10.1 AAA |
| text/subtle | 70 | 20 | 7.2 AAA | 7.7 AAA |
| text/subtlest | 60 | 30 | 5.0 AA | 5.7 AA |
| text/<role> (link, danger…) | 70 | 20 | 7.2 AAA | 7.7 AAA |
| icon default / subtle / subtlest | 90 / 70 / 50 | 10 / 20 / 40 | ≥ 3.96 | ≥ 4.19 |
| border subtle / default (decorative) | 10 / 20 | 80 / 70 | free | free |
| border strong (inputs, 3:1) | 50 | 40 | 3.96 | 4.19 |
| border/focus (brand) | 60 | 40 | 5.7 | 4.2 |
| background subtle / default / strong | 5 / 10 / 20 | 85 / 80 / 70 | — | — |
| background/<role>/solid (+ hover, pressed) | 60 → 70 → 80 | 30 → 20 → 10 | 6.5 AA | 7.5 AAA |
| on-solid | white | grey-90 | | |

Open points: light solid 60 (AA, like Material tone 40) or 70 (AAA); dark solid light + dark text (Material) or saturated + white; bright green/lime subtle backgrounds in light; heavy tinted backgrounds in dark.

## 5 Dec 2026 — decisions on mapping v1
- D1 approved: light solid A (60 → 70 → 80, AA at rest). Same as Material default (primary #6750A4 + white = 6.44 AA; dark 7.71 AAA). Brand seed ≈ violet 50; buttons sit at 60 because white on 50 is 4.48.
- D2 question: why not 60 in dark? Logic = a role keeps its job (contrast with the page and its text), not its grade. Material: light primary tone 40 (our 60) → dark tone 80 (our 20) with dark text. Ours: 60 ↔ 30, like text 70 ↔ 20, 60 ↔ 30.
- D3: calm = tinted fills use saturation ×0.25 of the palette (0.15 → 0.0375), a second number like vivid ×1.27. Neutral + accent explained. Warning text in light looks brown: options shown (amber 70 / amber 60 AA / orange 70 / orange 60).

- D2 approved: A (dark solid 30 → 20 → 10, dark text). D1 + D2 = Material approach.
- Warning section: legend + dark-mode version added. Dark has no brown problem (light yellow reads well on dark).

- 5 Dec: no additions to the palette (Augustin): vivid removed (R10), calm subtle steps not added. Material does tinted fills at full saturation (containers from the same scale). Options left for tinted backgrounds: Full, Neutral + accent, or Mix (full for small things, neutral + accent for large areas).

- 5 Dec 18:40: page sections "Normal vs calm palette" (every hue, light/dark) and "Material 3 equivalent" (containers, badge, chip; baseline theme). Material: containers full saturation; secondary colour set is itself low-saturation; no warning/success roles.
- Layered shadow reference (Altair Studio screenshot): 1px ring 5% + 1/2 8% + 4/8 8% + 12/24 10% + 32/64 12%. Kept for later.
- 5 Dec 18:45: "Ours, same components" next to Material: Material logic reproduced with our palette, no additions: fill light 10 / dark 70, text same hue 90 / 10 (13.3 / 7.2 AAA). Material calm secondary = our tinted greys (mauve).
- 5 Dec 19:10: warning = orange (Brand layer). Charts now exclude red, orange, green, blue; amber joins the chart colours (6-colour worst distance 9.6, was 8.1).
- Calm rejected (looks good only in light tints); kept in memory in case.
- Page: "Tinted backgrounds — Material logic vs current" (error/warning/done/info, light + dark). Old decisions 3 & 4 and warning sections removed.
- Elevation page: shadow test A (decision 004) vs B trimmed layered (ring 1px 5% + 0 1px 2px 8% + far 4/8, 12/24, 32/64) + screenshot 5-layer. Not decided.
- 5 Dec 19:40: tinted-background section rebuilt as options A (Material baseline), A2 (Material colours on our page), B (ours, Material logic), C (pale fill, same-colour text), D (pale fill, coloured title, grey text). Why Material looks better (OKLCH measured): secondary 0.037 (ours mauve 0.007), dark tertiary 0.059 (ours pink 0.122); tinted page #FEF7FF (0.013). Light primary/error nearly identical to ours.
