# 002 — Foundations skeleton

**Status: APPROVED 4 Dec 2026 → see `docs/decisions/003-foundations-structure.md`.** Kept as history.

---

## 1. What Foundations contains

| # | Foundation | What it holds | Tokens? |
|---|---|---|---|
| 1 | **Colour** | Palette, brand mapping, semantic roles | Yes |
| 2 | **Typography** | Families, weights, sizes, line heights, roles | Yes + text styles |
| 3 | **Space & size** | Spacing, control sizes, icon sizes, border widths | Yes |
| 4 | **Shape** | Corner radius scale, nested-radius rule, roundness per brand | Yes |
| 5 | **Elevation** | Surface levels, shadows, scrim | Yes + effect styles |
| 6 | **Motion** | Springs, durations, easings, reduce-motion | Yes |
| 7 | **Layout** | Breakpoints, grid, margins, max width, section spacing | Yes + grid styles |
| 8 | **Opacity** | Scale for scrims, overlays, disabled | Yes |
| 9 | **Layers** | Stacking order: sticky, dropdown, modal, toast | Yes (code only) |
| 10 | **Focus** | Focus ring: width, offset, colour | Yes |
| 11 | **Iconography** | Material Symbols: sizes, weight, fill, grade, optical size | Yes |
| 12 | **Accessibility** | Contrast rules, targets, motion, how we test | Docs |
| 13 | **Writing** | Voice, tone, labels, errors (Vibe treats it as a foundation) | Docs |

---

## 2. Collections (Figma) — 3 tiers + context

```
PRIMITIVES (hidden)          BRAND (hidden)           SEMANTIC (published)
.Palette  ──────────────►  .Brand  ──────────────►  Color      (Light, Dark)
.Scale    ──────────────►  (modes = brands)  ───►  Breakpoint (S, M, L, XL)
                                                    Density    (Comfortable, Compact)
                                                    Base       (1 mode)
```

| Collection | Tier | Modes | Holds |
|---|---|---|---|
| `.Palette` | Primitive | 1 | `light/<hue>/<step>`, `dark/<hue>/<step>`, `alpha/*`, `white`, `black` |
| `.Scale` | Primitive | 1 | `size/<n>`, `opacity/<n>`, `duration/<n>`, `font-family/*`, `font-weight/*` |
| `.Brand` | Brand | One per brand | `palette/brand/*`, `palette/neutral/*` → a hue; `font-family/display|text|mono`; `radius/*` |
| `Color` | Semantic | Light, Dark | All colour roles |
| `Breakpoint` | Semantic | S, M, L, XL (+ TV later) | Grid, margins, section spacing, display and heading sizes |
| `Density` | Semantic | Comfortable, Compact | Control heights, inset, gap |
| `Base` | Semantic | 1 | Radius, border width, icon size, body type, opacity, motion, focus, elevation |

Dot = hidden from the library. Designers only see semantic collections.

**Why a Brand tier** (Fluid's "Reference Colors"): semantic tokens never name a hue. They say `brand` or `neutral`. The Brand tier says which hue that is for each brand. Material does the same: its palettes are named by role (`primary`, `neutral`), not by hue. Without this tier, adding a brand means editing every semantic token.

**Styles** (bound to variables): text styles, effect styles (shadows), grid styles.

---

## 3. Naming

### Grammar
```
category / property / role / emphasis / prop / state
color    / background / brand / solid / selected / hovered
```
- Each part is optional except category and property.
- Lowercase, `-` between words. Figma `/`, code `.` or `-`.
- Same name in Figma and code.

### Primitives — named by value or step
- Colours: `<hue>/<step>` → `blue/600`
- Sizes: `size/<px>` → `size/16`. A 16 is always 16.
- Opacity: `opacity/<percent>` → `opacity/40`
- Durations: `duration/<ms>` → `duration/200`

### Semantic — named by use
- Scales: `xs`, `sm`, `md`, `lg`, `xl`, `2xl`… Never a number.
  Fluid used `spacing/16`: a value in a semantic name. If 16 becomes 20, the name lies.
- Spacing by role: `space/inset/*` (inside), `space/gap/*` (between items), `space/section/*` (between blocks).
- States: `default`, `hovered`, `pressed`, `focused`. Props on top: `selected`, `disabled`.

### Open
- **Code prefix**: `--ds77-color-…`, or none?
- **Rest state word**: `default` (Fluid, Atlassian) or `rest`?

---

## 4. Each foundation's skeleton

### Colour
- **Palette**: N hues × 11 steps (50 → 950), light and dark sets. Neutrals: at least one grey.
- **Brand**: `brand`, `neutral` → hues. Status fixed: `danger`, `warning`, `success`, `info`. Extra: `accent/<hue>` for tags, charts, avatars.
- **Semantic**:
  - `color/background/<role>/<emphasis>/<state>`
  - `color/text/<role>/<emphasis>`
  - `color/icon/<role>/<emphasis>`
  - `color/border/<role>/<emphasis>`
  - `color/surface/<level>` (see Elevation), `color/scrim`, `color/focus`, `color/shadow/*`
- Emphasis words (to choose): e.g. `subtle`, `default`, `strong`, `solid`, `inverse`.
- Translucent variants for overlays on images (Fluid had them).

### Typography
- **Families** (per brand): `display`, `text`, `mono`. Material does the same: a "brand" face for big type, a "plain" face for reading.
- **Weights**: `regular`, `medium`, `semibold`, `bold` (only those we use). Italic is a style, not a weight.
- **Roles**: `display`, `heading`, `title`, `body`, `label`, `caption`, `code` — each `sm`, `md`, `lg` where needed.
- **Per breakpoint**: display and heading sizes change. Body stays.
- **Each role** = font-size + line-height + weight + letter-spacing tokens → one text style.
- Option (Material): an **emphasized** set (same sizes, heavier) for selected and important text.

### Space & size
- **Scale**: 4 px base, with 2 for fine steps.
- `space/inset/*`, `space/gap/*` (Density), `space/section/*` (Breakpoint).
- `size/control/sm|md|lg` (Density), `size/icon/*`, `size/target/min` (44 touch).
- `border-width/thin|thick|focus`.

### Shape
- `radius/none|xs|sm|md|lg|xl|2xl|full` — values come from Brand (Sharp / Soft / Round).
- Nested rule: inner = outer − padding (Material calls it "optical roundness").

### Elevation
- Levels (Fluid): `recessed` (−1), `default` (0), `raised` (1), `overlay` (2).
- Each level = surface colour + border + shadow.
- Light: shadows. Dark: lighter surface + hairline border, shadow nearly off.
- `color/scrim` + `opacity/scrim`.
- Material limits itself to a few levels on purpose: fewer levels, more meaning.

### Motion
- **Springs** for things that move (position, size, radius): `spatial/fast|default|slow`. Material moved to springs in 2025; iOS and Android use springs natively.
- **Effects** for colour and opacity: `effects/fast|default|slow`. No bounce.
- **Durations + easings** for web and simple fades: `duration/*`, `easing/enter|exit|standard`.
- `prefers-reduced-motion`: always respected.
- Doc table per component: what animates, which token (Fluid had this — keep).

### Layout
- **Breakpoints**: 4 now, by window width, not device name (Material: a tablet in landscape is a "desktop" width).
- Per breakpoint: `layout/columns`, `layout/gutter`, `layout/margin`, `layout/max-width`, `space/section/*`.
- Doc: layout types (full width, fixed width, sidebar) — Fluid had them.

### Opacity, Layers, Focus, Icons
- `opacity/scrim`, `opacity/overlay`, `opacity/disabled` (if we use opacity for disabled — to decide).
- `layer/base|sticky|dropdown|modal|toast|tooltip` (code only; Figma has no z-index).
- `focus/width`, `focus/offset`, `color/focus`.
- `icon/size/*`, `icon/weight`, `icon/fill`, `icon/grade`, `icon/optical-size` (Material Symbols axes).

---

## 5. Fluid — what to keep

| Keep | Why |
|---|---|
| Hidden primitive collections (dot prefix) | Designers only see what they should use |
| **Global sizes** under spacing, radius, icons, type | One scale for everything. Common practice: Material's "reference" tier, and most big systems have a raw size scale |
| **Reference colours** layer | Needed for brands. Becomes `.Brand` with one mode per brand |
| Light and dark scales kept separate | Dark needs its own values, not inverted light ones |
| Colour grammar: background / text / icon / border × neutral / brand / status / accent | Clear and complete |
| Descriptions on variables | Helps designers and AI |
| Type sizes per device mode | Same idea as our Breakpoint |
| Elevation levels + scrim | Simple and enough |
| Motion: tokens, patterns, component table, reduce-motion | Good docs model |
| Grid table: range, columns, gutter, margin | Clear |
| Page order: Cover, Getting started, Changelog, ---, foundations, Playground | Matches 001 |

| Fix | Why |
|---|---|
| Some semantic tokens skip the brand layer (`brand/solid/hovered` → `blue/700`) | Changing brand would leave hover blue |
| `spacing/16` | Value in a semantic name |
| `font-weight/italic` | Italic is a style |
| Global Colors published (labelled "illustrative only") | Hide primitives instead |
| Motion and elevation are docs, not tokens | Make them tokens |
| Grid styles not bound to variables | Bind them so breakpoints update them |
| Typography only Desktop / Mobile | We need 4 breakpoints |

---

## 6. Decisions needed now (in order)

1. **Collection architecture** — section 2. Five choices:
   - a. **Three tiers** (Primitives → Brand → Semantic), with a Brand tier. Recommended: yes.
   - b. **Primitives in two collections** (`.Palette` for colours, `.Scale` for numbers and fonts), or one `.Primitives`. Recommended: two, colours are big and change on their own.
   - c. **Four semantic collections**, one per thing that switches: `Color` (mode), `Breakpoint` (width), `Density` (input), `Base` (nothing switches). Recommended: yes. Cost: a frame can need up to 4 mode choices.
   - d. **What lives in Brand**: brand and neutral hues, font families, radius scale. Anything else that differs between brands?
   - e. **Is Brand hidden or published?** To switch brands in a product file, the designer must reach the Brand modes. A hidden collection may not allow that. Option: publish it, but give its variables no scopes so they never show in pickers. **I test this in Figma before we decide.**
2. **Naming grammar** — section 3, plus code prefix and rest-state word.
3. **Breakpoints** — how many and their names (S / M / L / XL, or Material's compact / medium / expanded / large / extra-large).
4. **Primitive naming** — `size/16` by value (recommended) or by index (`size/100`).
5. **Colour step scale** — 11 steps, 50 → 950.
6. **Motion model** — springs + durations (recommended), or durations only.
7. **Type roles** — the list in Typography above.

After that: values, one foundation at a time, starting with colour.

---

## Answers (4 Dec, Augustin)
- Primitives: two collections (`.Palette`, `.Scale`). Three tiers and four semantic collections: OK.
- Brand holds, per brand: which hue each colour role uses (brand, neutral, danger, warning, success, info, discovery), font families, radius scale. Status hues keep their meaning; discovery's hue is picked per brand so it never clashes with the brand hue. Nothing else for now; can grow if needed.
- Brand collection: hidden for now.
- Code prefix: `ds77`. Rest state: `default`.
- Emphasis ladder: `subtlest · subtle · default · strong · solid` (+ `on-solid`). Background: subtle/default/strong/solid. Text & icon: default/subtle/subtlest. Border: subtle/default/strong. Extra roles: `focus`, `input`, `link`, `interaction`. Status roles: `danger`, `warning`, `success`, `info`, `discovery`. `on-` tokens for content on fills (Material way): yes. `fixed` colours (same in light and dark): yes. Inverted areas: nested mode (container set to the other mode). Documented by Bootstrap, Primer, Figma.
- Breakpoints: follow the most used web framework → Tailwind (640 / 768 / 1024 / 1280 / 1536). Names: Tailwind's (`base`, `sm`, `md`, `lg`, `xl`, `2xl`).
- Primitive names: by value.
- Colour scale: **decided** → lightness grades (`docs/decisions/001-colour-scale.md`); research in `docs/research/colour-scales.md`. AAA options (AA labels, dark text on bright fills, large text) to be drawn when building tokens.
- Motion: springs + durations.
- Type roles and slots: OK. No emphasized set: `strong` variants of body and label only.
- Disabled: own colours. Weights: only those we use. Italic: own text styles where needed (decide when fonts are picked).
- Optical roundness: keep the rule (inner = outer − padding), decide the Figma mechanics later.
- Elevation: recessed (−1), default (0), raised (+1), lifted (drag), overlay, + scrim. Each level = surface + shadow (2 layers) + border. Dark mode has its own elevation values. Blur tokens yes, no glass. One overlay level for menus and dialogs (dialog adds scrim + higher layer). Surface states: colour change on hover/press (model A), lifted only for drag. 3:1 edges: border token per level + build check.

## 7. Open topics
- **Inverse, on-colour, fixed colours** — how content on solid fills, inverted areas and mode-independent colours are named.
- **Colour scale** — 50–950, Radix 1–12, or lightness-named tones.
- **Emphasized type** — keep a full heavier set or only a few `strong` styles.
- **Italic** — how it fits with text styles.
- **Optical roundness** — how nested radius works in Figma and code.
- **Elevation** — overlay split (menus vs dialogs), surface states, shadow recipe, dark mode, borders for 3:1, sticky, blur.
