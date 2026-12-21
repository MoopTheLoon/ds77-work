# 003 — Foundations: structure and naming

**Decided:** 4 Dec 2026, Augustin. From draft 002. Structure and names only; values come next.
**Amended:** 6 Dec 2026 by 011 — icons outlined, weight 300 (brand), grade 0 / −25; focus 2 / 2; opacity semantic tokens; layer values.
**Amended:** 6 Dec 2026 by 010 — motion: durations (50 ms steps), easings and springs, each in two styles (productive, expressive).
**Amended:** 6 Dec 2026 by 009 — Density also holds container padding; `frame` surface role (004); surface style (tonal / flat) per brand.
**Amended:** 6 Dec 2026 by 008 — Brand picks a roundness preset (sharp / default / rounded); nested radius only for children in a container's corner, floor = the child's own radius; container tokens (radius, padding, inner-radius).
**Amended:** 6 Dec 2026 by 007 — inset is fixed (Base), Density holds control height and gap; density values decided with Layout.
**Amended:** 6 Dec 2026 by 006 — headings are fixed; only display (and numeral) change per breakpoint. Weights are brand values.

## What Foundations contains
Colour · Typography · Space & size · Shape · Elevation · Motion · Layout · Opacity · Layers · Focus · Iconography · Accessibility (docs) · Writing (docs).

## Collections (Figma)

| Collection | Tier | Modes | Holds |
|---|---|---|---|
| `.Palette` | Primitive, hidden | 1 | Colour scales (light and dark sets), alpha, white, black |
| `.Scale` | Primitive, hidden | 1 | `size/<px>`, `opacity/<%>`, `duration/<ms>`, font families, weights |
| `.Brand` | Brand, hidden | One per brand | Hue per colour role, font families, roundness preset (008) |
| `Color` | Semantic | Light, Dark | All colour roles, incl. elevation surfaces |
| `Breakpoint` | Semantic | base, sm, md, lg, xl, 2xl | Grid, margins, display sizes (section spacing dropped by 007) |
| `Density` | Semantic | Comfortable, Compact (009) | Control heights, gap, container padding (009; control inset in Base, 007) |
| `Base` | Semantic | 1 | Radius, border width, icon sizes, inset, body type, opacity, motion, focus |

Styles bound to variables: text styles, effect styles, grid styles.

## Brand layer
Per brand, it says which hue each colour role uses:
- `brand`, `neutral`
- `danger`, `warning`, `success`, `info` (meaning never changes)
- `discovery` (hue picked per brand, never clashing with the brand hue)

Plus font families (`display`, `text`, `mono`) and the roundness preset (008). Can grow if needed.

## Naming
```
category / property / role / emphasis / prop / state
color    / background / brand / solid / selected / hovered
```
- Lowercase, `-` between words. Figma `/`, code `.` or `-`. Same names in both. Code prefix `ds77`.
- **Primitives** by value: `size/16`, `opacity/40`, `duration/200`. Colours by lightness grade (decision 001).
- **Semantic** by use: `xs`, `sm`, `md`, `lg`, `xl`, `2xl`. Never a value in a semantic name.
- **Spacing** by role: `space/inset/*`, `space/gap/*` (`space/section/*` dropped by 007).

## Colour roles
- **Properties:** `background`, `text`, `icon`, `border`.
- **Roles:** `neutral`, `brand`, `danger`, `warning`, `success`, `info`, `discovery`, `accent/<hue>`, plus `focus`, `input`, `link`, `interaction`.
- **Emphasis ladder:** `subtlest · subtle · default · strong · solid`. Each property uses what it needs:
  - background: subtle, default, strong, solid
  - text and icon: default, subtle, subtlest
  - border: subtle, default, strong
- **`on-solid`:** content on filled backgrounds.
- **`fixed`:** colours that stay the same in light and dark (e.g. text on photos).
- **Inverted areas:** no inverse tokens. Set the container to the other mode (Figma per frame, code with an attribute).
- **Disabled:** its own colours, not opacity.

## Typography
- Families per brand: `display`, `text`, `mono`.
- Weights: only those we use. Italic is a style: own text styles where needed.
- Roles: `display`, `heading`, `title`, `body`, `label`, `caption`, `code`, in `sm` / `md` / `lg` where needed.
- `strong` variants for body and label only. No full emphasized set.
- Display and heading sizes change per breakpoint. Body stays.

## Shape
- `radius/none · xs · sm · md · lg · xl · 2xl · full`. Values from the Brand's roundness preset.
- Nested radius: inner = outer − padding, only for children in a container's corner; below `xs` the child keeps its own radius (amended by 008). Container tokens hold the computed values.

## Elevation
- Levels: `recessed` (−1), `default` (0), `raised` (+1), `lifted` (drag), `overlay`. Plus `scrim`.
- Each level = surface colour + 2-layer shadow + border. Dark mode has its own values (lighter = higher).
- Menus and dialogs share `overlay`. A dialog adds the scrim and a higher layer.
- Hover and press on surfaces = colour change. `lifted` only while dragging.
- Interactive edges need 3:1: border token per level + build check.
- Blur tokens yes. No glass.

## Motion
- Springs for movement: `spring/<style>/spatial/fast · default · slow`; colour and opacity: `spring/<style>/effects/*` (010).
- Durations `duration/*` (50 ms steps) + easings `easing/<style>/standard · enter · exit` for web and simple fades. Styles: productive, expressive.
- Reduce-motion always respected.

## Other
- Layers (code only): `layer/base 0 · sticky 100 · dropdown 200 · scrim 300 · modal 400 · toast 500 · tooltip 600` (011).
- Focus: `focus/width`, `focus/offset`, `color/border/focus`.
- Icons: `icon/size/*` + Material Symbols axes (weight, fill, grade, optical size).

## Still open (decided when setting values)
- Which colour grades exist.
- AAA catch on bright fills: AA labels, dark text on bright fills, or large text. Drawn and compared.
- Opacity for disabled: not used (own colours). `opacity/state/hovered|pressed`, `opacity/scrim` (011).
- Brand collection hidden vs published: hidden for now.
