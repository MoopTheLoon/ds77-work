# 002 — Scope and system

**Decided:** 4 Dec 2026, Augustin. From draft 001.
**Amended:** 26 Dec 2026, Augustin — TV and mobile are taken into account in the Layouts step (TV was "later").

## Scope
- **v1:** web (responsive sites and apps), native phone and tablet (iOS, Android).
- **Later:** desktop apps. Names and structure leave room for them.
- **TV:** designed with Layouts (26 Dec).
- **Not planned:** watch, car, print, email templates.

## What can change

| Axis | Values | Changes |
|---|---|---|
| Brand | Default + one per product (≤ 10) | Hue per colour role, fonts, roundness |
| Mode | Light, Dark (+ high contrast later) | Colours only |
| Breakpoint | `base`, `sm`, `md`, `lg`, `xl`, `2xl` (TV later) | Grid, margins, section spacing, display and heading sizes |
| Density | Comfortable, Compact | Control heights, inner spacing, gaps. Never text |

- Components never know their brand, mode, breakpoint or density. They only use semantic tokens.
- Breakpoints (Tailwind values): `base` < 640 · `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536.
- Density follows the input (touch → comfortable, mouse → compact) or the user's choice. Hit area stays ≥ 44 px on touch. One density per screen. Backed by SAP Fiori and Cloudscape.

## Token layers
1. **Primitives:** raw values, no meaning. Hidden.
2. **Brand:** which primitive each role uses, per brand. Hidden.
3. **Semantic:** values by intent. What designers and components use.
4. **Component tokens:** only to fill a gap, each logged with its reason.

## States and props
- **States** (from the user): `default`, `hovered`, `pressed`, `focused`.
- **Props** (set by code, on top of states): `selected`, `disabled`, `error`…
- Disabled has no hovered or pressed. Selected can be hovered or pressed.

## Figma files
- **Libraries:** Foundations, Components. Later: Patterns / Layouts.
- **Icons:** Material Symbols font. No icon library. One `Icon` component (name + size).
- **Page order in every file:** Cover · Release notes · `---` · content pages · `---` · `_Playground` · `_Archive`.
- **Utility components:** Cover, Release note entry, Page header, Section header, Spec annotation, Do / Don't, Status badge.
- **Versioning:** semver. Breaking change → branch → review → merge → publish. Each publish = a release note in Figma + an entry in `CHANGELOG.md`.
- **Component status:** Draft · Review · Stable · Deprecated.

## Accessibility gate
- **Must pass:** primary and body text at AAA (7:1). Everything else at AA minimum.
- **Reported:** AA / AAA result for every pair.
- Targets: 24 × 24 minimum (AA), 44 × 44 on touch (AAA).

## Code
DTCG JSON → Style Dictionary → CSS, JS/TS, iOS, Android. Prefix `ds77`.
