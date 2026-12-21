# Research — colour scales in design systems

4 Dec 2026. Question: how should DS:77 name and build its colour steps?

## The 5 approaches in use

| # | Approach | What a step number means | Used by | Contrast known in advance? |
|---|---|---|---|---|
| 1 | **Position** | Just "lighter / darker" (50 → 950) | Tailwind (v3 hand-picked by eye, v4 in OKLCH) | No |
| 2 | **Role** | A job: 1–2 backgrounds, 3–5 component fills, 6–8 borders, 9–10 solid, 11–12 text | Radix | For the designed pairs only |
| 3 | **Lightness grade** ("magic number") | How light the colour is. Grade gap = contrast | USWDS (0 white → 100 black), Material tones (HCT), Salesforce, IBM (count of steps) | **Yes, for any pair** |
| 4 | **Contrast target** | Contrast against one background | Adobe Spectrum (Leonardo) | Only against that background |
| 5 | **Equal perceived contrast** (APCA) | Same perceived contrast at a level across hues; light and dark mirrored | Evil Martians Harmony | Yes, but APCA, not WCAG |

### Magic numbers (approach 3)
- USWDS: grade gap 40+ → 3:1 (large text, UI), 50+ → 4.5:1 (AA text), 70+ → 7:1 (AAA text).
- Material: tone gap 40 → ≥ 3:1, 50 → ≥ 4.5:1.
- Salesforce uses the same 40 / 50 rule, credited to USWDS.
- It works because every grade sits in a fixed luminance range, whatever the hue.

## Dark mode
- Everyone lowers saturation on dark: Material (vibration), GitLab (reduced 600–950), Atlassian (subtle dark backgrounds).
- Atlassian keeps a light ramp and a matching dark ramp, mapped step to step.
- In approach 3, saturation can drop **without changing the grade**, so dark mode keeps the same contrast rules.

## Known limit (all approaches)
- Yellow and orange turn brown when darkened to pass contrast. Atlassian advises avoiding yellow text and accents for this reason.
- No scale removes this. The fix is usage: dark text on bright fills, or yellow only for fills and icons.

## Recommendation for DS:77
A mix of 3 + 5, checked with WCAG:
1. **Names = lightness grade**, higher = darker (USWDS direction, closest to the 50 → 950 habit). Magic numbers: 40 / 50 / 70.
2. **Generated in a perceptual space** (OKLCH or HCT) so every hue at the same grade has the same weight (Stripe, Harmony).
3. **Same grades in dark mode, lower saturation.** One set of names, two palettes, same contrast.
4. **Only the grades our roles need**, decided when we map semantic tokens. Not a fixed 11 or 13.
5. **WCAG 2.2 stays the gate.** APCA reported as a second opinion.

## Sources
Tailwind colors docs · Radix "Understanding the scale" · USWDS colour tokens · Material Color Utilities (HCT) · Salesforce SLDS colour · IBM Design Language colour · Adobe Leonardo · Evil Martians Harmony · Stripe "Designing accessible color systems" · Material 2 dark theme · GitLab UI commit "Reduce saturation" · Atlassian colour palette, accents, tokens changelog.
