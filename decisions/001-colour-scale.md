# 001 — Colour scale: lightness grades

**Decided:** 4 Dec 2026, Augustin.

## What
- Colour steps are named by **lightness grade**: higher = darker.
- Contrast follows the grade gap ("magic number"): 40+ → 3:1, 50+ → 4.5:1 (AA), 70+ → 7:1 (AAA).
- Same grades in light and dark mode. Dark palette has lower saturation, same contrast.
- Only the grades the semantic roles need are kept (chosen when mapping roles).
- WCAG 2.2 is the pass/fail check. APCA is reported, not used as the gate.

## Why
- Contrast is known for **any** pair, just from the names. Fits our AAA text rule.
- Proven in USWDS, Material (tones), Salesforce, IBM.
- Any brand hue can be generated with the same rules.

## Alternatives considered
- Position names, 50 → 950 (Tailwind): familiar, but the number means nothing.
- Role steps, 1 → 12 (Radix): contrast guaranteed only for planned pairs.
- Contrast to one background (Leonardo / Spectrum): guaranteed only against that background.
- Equal APCA contrast (Harmony): not the WCAG test we use.

## Still to decide (when building tokens)
- Generation method details (perceptual space, saturation per grade).
- How to handle the AAA catch on bright fills: AA labels, dark text on bright fills, or large text. To be drawn and compared.

Research: `research/colour-scales.md`.
