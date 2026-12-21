# 010 — Motion

**Approved:** 6 Dec 2026 by Augustin. Draft: `docs/drafts/011-motion.md`. Page: "DS:77 motion".

## What
- **Durations:** primitives `duration/<ms>` = 0, then 50 → 1000 in 50 ms steps. Semantic `duration/*`: xs 100 · sm 150 · md 250 · lg 400 · xl 700. The bigger the change or distance, the longer. Shared by both styles.
- **Two styles:** **productive** (default: everyday UI, tasks) and **expressive** (important moments only: alerts, notifications, onboarding, success). Chosen per moment, not per brand.
- **Easings (`easing/<style>/*`):**

  | | Productive | Expressive |
  |---|---|---|
  | standard | cubic-bezier(0.2, 0, 0.38, 0.9) | cubic-bezier(0.4, 0.14, 0.3, 1) |
  | enter | cubic-bezier(0, 0, 0.38, 0.9) | cubic-bezier(0, 0, 0.3, 1) |
  | exit | cubic-bezier(0.2, 0, 1, 0.9) | cubic-bezier(0.4, 0.14, 1, 1) |

  Plus `easing/linear` for progress and loops only.
- **Springs (`spring/<style>/*`, damping / stiffness, mass 1):**

  | | Productive | Expressive |
  |---|---|---|
  | spatial/fast | 0.9 / 1400 | 0.6 / 800 |
  | spatial/default | 0.9 / 700 | 0.8 / 380 |
  | spatial/slow | 0.9 / 300 | 0.8 / 200 |
  | effects/fast | 1 / 3800 | 1 / 3800 |
  | effects/default | 1 / 1600 | 1 / 1600 |
  | effects/slow | 1 / 800 | 1 / 800 |

  Spatial = position, size, shape. Effects = colour, opacity. Springs for movement; durations + easings where springs aren't available (web fallback, simple fades). Figma: prototype custom spring. Web: CSS `linear()` approximation.
- **Reduced motion:** with `prefers-reduced-motion`, no movement (no slide, scale, parallax); changes are instant or a short fade (xs). WCAG 2.3.3 (AAA) checked on every build.

## Why
- 50 ms steps and the five durations: Material duration tokens (50 → 1000) and Polaris; they cover Carbon's range (70 → 700).
- Productive / expressive: Carbon's two styles; expressive reserved for important moments. Expressive springs: Material 3 Expressive.
- Springs: Material's standard motion scheme (spatial and effects, fast / default / slow by size of the change).

## Rejected
- Motion per brand (overkill for now).
- Carbon's exact durations (70, 110, 240): not on the 50 ms grid.

## Consequences
- 003 amended: motion tokens are durations + easings + springs, each in productive and expressive.
