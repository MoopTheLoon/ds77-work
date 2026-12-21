# Draft 013 — Component conventions + Button

**Status:** proposal, 6 Dec 2026. Waiting for Augustin.
**Figma:** "DS:77 Components" (https://www.figma.com/design/ty3Fwi2hB6jFyPx0oZDhOK) — Cover, Release notes, `---`, Button page (empty). Uses the published Foundations library.

---

## Part 1 — Conventions for every component

### 1.1 File
- One page per component. Related small parts share it (Button page also holds its private parts).
- On each page: the component set, then an **Examples** frame of instances (all states, light + dark, comfortable + compact). Docs stay outside Figma (rule in index).
- Private building blocks start with `.` (`.state-layer`, `.focus-ring`) so they don't publish.

### 1.2 Names
- Component: `Button`. Properties lowercase, same words as code: `emphasis`, `tone`, `size`, `state`, `disabled`, `icon start`, `icon end`, `label`.
- **States** (your rule): `state` = `rest` · `hovered` · `pressed` · `focused`.
  `rest` because "enabled" clashes with `disabled`.
- **Props on top of states:** `disabled`, `selected` (booleans in code). In Figma, `disabled` is a variant value (it changes colours), shown only with `state = rest`.

### 1.3 Build patterns (same in every component)
- **State layer:** child `.state-layer`, fills the component, colour = the component's text colour, opacity bound to `opacity/state/hovered` (8) / `pressed` (10). Hidden at rest.
- **Focus ring:** child `.focus-ring`, absolute, 4 px outside the component, 2 px inside stroke `border/focus`, radius = component radius + 4 (inner edge = radius + 2 offset, as in 008). Shown only in `focused`.
- **Touch area:** controls under 44 get invisible padding in code. In Figma: a note in the component description, nothing drawn.
- Everything bound to variables. No component tokens unless a semantic token is missing (4 Dec rule).

---

## Part 2 — Button

### 2.1 Emphasis × tone
One model, names from the colour ladder (003 / 005):

| `emphasis` | Fill at rest | Text | Use |
|---|---|---|---|
| `solid` | `background/<tone>/solid` | `text/<tone>/on-solid` | The one main action |
| `default` | `background/<tone>/default` | `text/<tone>/on-default` | Secondary actions |
| `subtle` | none | `text/<tone>` (70 / 20) | Low-key actions, toolbars |

`tone` = `brand` · `neutral` · `danger`. (Other colours stay for alerts, not buttons.)
Neutral solid = grey 90 / 10 fill with white / grey-90 text (same "solid" rule, grey scale).

**No outline button** at first: three emphases cover the ladder; outline adds a fourth look for the same job. Can come later.

### 2.2 Sizes (one size name = one height across controls, 007)

| `size` | Height | Side padding | Icon | Gap icon–label | Label style |
|---|---|---|---|---|---|
| `sm` | 32 | 12 (inset md) | 16 | 4 | label/md (14) |
| `md` | 40 | 16 (inset lg) | 20 | 8 | label/md (14) |
| `lg` (default) | 48 | 24 (inset xl) | 20 | 8 | label/lg (16) |
| `xl` | 64 | 24 (inset xl) | 24 | 8 | label/lg (16) |

Radius `radius/md` (pill option comes from the brand preset, 008). Width hugs the label; full width is a layout choice (`fill`), not a variant.

### 2.3 Icons
- `icon start` / `icon end`: booleans + an `Icon` instance inside.
- Icon-only buttons = separate **Icon button** component (next).
- **Blocker:** Material Symbols **Outlined** is not in Figma's font list (only Rounded and Sharp). Options below.

### 2.4 Disabled (missing colours — foundation change, needs approval)
One look for every emphasis and tone ("you can't use this", tone doesn't matter):

| New token | Light | Dark | Why |
|---|---|---|---|
| `background/disabled` | grey 10 | grey 80 | = neutral default, no colour |
| `text/disabled`, `icon/disabled` | grey 40 | grey 50 | 30 grades from the fill: visibly dimmed, still readable |
| `border/disabled` | grey 20 | grey 70 | = border/default |

Solid colours, no opacity (011 rule). WCAG doesn't require contrast for disabled controls; we keep it legible anyway.
`subtle` disabled: no fill, `text/disabled`.

### 2.5 Variant count
Per size: 3 emphases × 3 tones × (4 states + disabled) = 45. × 4 sizes = **180 variants**. Heavy but normal for a base button; the alternative is in the questions.

---

## Questions
1. Emphasis set `solid` / `default` / `subtle`, no outline — OK?
2. Tone as a variant (180 variants), or tone via a **variable mode** (local "Tone" collection in Components: brand / neutral / danger) → 60 variants, swap tone with the mode picker?
3. Disabled tokens (2.4) — approve, or change grades?
4. Icons in Figma: (a) you install Material Symbols Outlined locally and I build `Icon` as a text glyph (ligature name = text property; I can't load local fonts, so you run "Link text styles" once), (b) use Google's Material Symbols Figma community library (one component per icon, instance swap), or (c) Rounded / Sharp (break 011).
