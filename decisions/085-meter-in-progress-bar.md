# 085 — Meter is part of Progress Bar

**25 Dec 2026, decided by Augustin.** Amends 036 (M2: two components).

- One component, **Progress Bar**. The drawing was already the same.
- **Two meanings, chosen in code** (`type`):
  - **Task** (default): moves to 100 % and ends. `role="progressbar"`.
  - **Level**: storage, quota. Goes up and down, never finishes. `role="meter"`. Its tone changes at a threshold, and the help line says why. Never indeterminate.
- In Figma: nothing to choose. The examples show both.

## Why
A new need is a rule or an option before a new component (079). In Figma, two identical components only raised a question.
