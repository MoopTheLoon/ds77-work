# 011 — Motion

**Status: APPROVED 6 Dec 2026 → `decisions/010-motion.md`.** Augustin (6 Dec): keep it simple; durations, easings and springs (Material standard). Two styles: productive (default) and expressive. Durations on 50 ms steps. No motion per brand for now.

## Proposal
### Durations
Primitives `duration/<ms>`: 0, then 50 to 1000 in 50 ms steps (Material and Polaris use 50 ms steps). Semantic `duration/*`:
| Token | ms | Used for |
|---|---|---|
| xs | 100 | hover, press, colour changes, toggles |
| sm | 150 | small things appearing: tooltip, checkbox tick |
| md | 250 | menus, dropdowns, expand / collapse, toasts |
| lg | 400 | dialogs, sheets, side panels |
| xl | 700 | scrim / background dimming, rare large moves |

Values = five of Material's official duration tokens (50 ms steps: short 50–200, medium 250–400, long 450–600, extra-long 700–1000); Polaris also uses 50 ms steps. They cover Carbon's range (70 / 110 / 150 / 240 / 400 / 700). Rule: the bigger the change or distance, the longer.

### Easings (`easing/*`)
| Token | Curve | Used for |
|---|---|---|
| standard | cubic-bezier(0.2, 0, 0.38, 0.9) | things that move or change and stay on screen |
| enter | cubic-bezier(0, 0, 0.38, 0.9) | things appearing (fast start, soft stop) |
| exit | cubic-bezier(0.2, 0, 1, 0.9) | things leaving (soft start, fast end) |
| linear | linear | opacity loops, progress only |

Productive = Carbon's productive curves. **Expressive** (Carbon's expressive curves):

| Token | Expressive curve |
|---|---|
| standard | cubic-bezier(0.4, 0.14, 0.3, 1) |
| enter | cubic-bezier(0, 0, 0.3, 1) |
| exit | cubic-bezier(0.4, 0.14, 1, 1) |

**Two styles:** productive is the default (tasks, everyday UI). Expressive is for important moments only: alerts, notifications, onboarding, success, hero moments (Carbon). Chosen per moment, not per brand. Durations are shared.

### Reduced motion
- When the user asks for reduced motion (`prefers-reduced-motion`, OS setting): movement is removed (no slide, scale, parallax); state changes are instant or a short fade (xs).
- WCAG 2.3.3 (AAA): motion from interactions can be turned off unless essential. Checked on every build.

### Springs (`spring/*`)
A spring moves like an object on a spring instead of following a fixed time curve. It is set by stiffness (how fast) and damping (how much bounce: 1 = none, below 1 = some). It can be interrupted mid-way and stays smooth. Material standard scheme:

| Token | Damping | Stiffness | Used for |
|---|---|---|---|
| spatial/fast | 0.9 | 1400 | small moves: switch thumb, button, chip |
| spatial/default | 0.9 | 700 | drawers, sheets, menus moving |
| spatial/slow | 0.9 | 300 | full-screen moves, page transitions |
| effects/fast | 1 | 3800 | colour, opacity on small things |
| effects/default | 1 | 1600 | standard fades |
| effects/slow | 1 | 800 | big fades, scrim |

- Spatial = position, size, shape (a tiny bounce). Effects = colour, opacity (no bounce).
- Figma: prototype "Custom spring" (stiffness, damping, mass 1). Code: native springs on iOS / Android; web uses CSS `linear()` approximations, falling back to duration + easing.
- Rule: springs for movement, durations + easings where springs aren't available.
- **Expressive springs** (Material Expressive): spatial fast 0.6 / 800, default 0.8 / 380, slow 0.8 / 200 (more bounce); effects unchanged.

## Later
- Motion per brand: dropped for now (overkill).

## Questions
1. Five durations OK?
2. Three easings + linear OK?
3. Six springs (Material standard) OK?
4. Expressive style (easings + springs) for important moments only OK?
