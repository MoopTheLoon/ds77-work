# 012 — Component conventions + Button

**Approved:** 6 Dec 2026 by Augustin. Draft: `drafts/013-components-and-button.md` (amended: outline added).
**Amended:** 6 Dec 2026 (afternoon) — coloured text ladder B (`strong` / `default` / `subtle`); dark `on-solid` = same colour 90; icon size = text line height; icon font = brand setting (Rounded); focus ring radius tokens; label truncates on one line; hug-height rule; Button keeps a fixed height; Button xl = title/md + icon 24 + side padding 32 (`space/inset/2xl`); one page background in every file; Work file.
**Amended:** 6 Dec 2026 (evening) — Title Case naming in Figma; sizes in full words; goal-only descriptions; pressed state layer 16 (011); default variant Medium, like Material; `size/control/default` 40 / 32 (007).
**Amended:** 11 Dec 2026 — page names in Title Case too: `Release Notes`, `Foundations Check` (Augustin).
**Figma:** "DS:77 Components" — https://www.figma.com/design/ty3Fwi2hB6jFyPx0oZDhOK · test frames: "DS:77 Work" (https://www.figma.com/design/Owp6O1xEygX6h6znxjHyvX)

## What

### Conventions (every Figma file)
- **Pages:** Cover, (Release Notes), `---`, then content pages. Same page background everywhere: **#F5F5F5** (Figma's default canvas, so new pages already match).
- **Page names in Title Case**, like every other Figma name: `Release Notes`, `Foundations Check`. The release notes page is always `Release Notes`, in every file.
- **Work file:** test frames drawn to decide live in "DS:77 Work", one page per decision, ✅ decided / ⏳ open. They never stay in Foundations or Components.

### Conventions (every component)
- **Component file:** one page per component. Each page: the component set + an **Examples** frame (instances, Light and Dark). Docs stay outside Figma.
- **Names in Figma: Title Case** for page names, component names, properties, values and layers: `Icon Button / Solid`, `Tone=Brand`, `State=Hovered`, `Label`, `Icon Start`. Code keeps its own casing (`IconButton`, `tone="brand"`); the Figma ↔ code link maps them.
- **Stay lowercase:** token names and icon names (Material Symbols reads the icon from its lowercase name).
- **Sizes in full words:** 2X Small · Extra Small · Small · Medium · Large · Extra Large · 2X Large.
- **Private layers** start with `.` (`.State Layer`, `.Focus Ring`).
- **Descriptions:** one sentence on what the component is for (+ "use X instead when…" if needed). No list of variants or properties; details go in the docs.
- **Token = folder rule (everywhere, Figma and code):** a token that has the same name as a folder becomes `…/default` (`text/danger` → `text/danger/default`).
- **States:** `State` = Rest · Hovered · Pressed · Focused. `Disabled` and `Selected` are props on top (in Figma `Disabled` is a variant, Rest only).
- **Heights hug content** wherever the grid allows. **Exception: controls (Button, Icon Button) keep a fixed height** linked to `size/control/*`, like most systems. With icon = line height, Small and Medium could hug but Large and Extra Large can't, so all buttons stay fixed: one rule.
- **Icon next to text: icon size = the text's line height** (rounded down to the icon scale). Everywhere. Icon weight stays 300.
- **Labels follow the type roles, like Material:** label styles for small and medium controls, title styles for large ones.
- **State layer:** fills the component, colour = its text colour, opacity `opacity/state/hovered` 8 / `pressed` 16 (011).
- **Focus ring:** 4 px outside, 2 px inside stroke `border/focus` (width `focus/width`), radius `radius/focus/<step>` (= component radius + 4).
- **Touch area:** under 44 px → invisible padding in code; noted in the docs.
- **Default variant** = top-left of the set: **Medium** goes first (= `size/control/default` 40; Material's default button is 40 with a 48 touch area).
- **Decide together:** property names, size tables, colour choices are agreed with Augustin before building.

### Foundations added
| Token | Light | Dark |
|---|---|---|
| `background/neutral/solid` | grey 90 | grey 10 |
| `text/neutral/on-solid` | white | grey 90 |
| `text/<colour>/on-solid` (dark changed) | white | same colour 90 |
| `background/disabled` | grey 10 | grey 80 |
| `text/disabled`, `icon/disabled` | grey 40 | grey 50 |
| `border/disabled` | grey 20 | grey 70 |
| `text/<colour>/strong` (renamed from `on-default`) | 90 | 10 |
| `text/<colour>/default` (renamed from `text/<colour>`) | 70 | 20 |
| `text/<colour>/subtle` (new, AA) | 60 | 30 |
| `space/inset/2xl` | 32 | |
| `icon/family` (Base, from `.Brand font/family/icon`) | Material Symbols Rounded | |
| `radius/focus/none · xs · sm · md · lg · xl · 2xl` | 4 · 6 · 8 · 12 · 16 · 20 · 28 | |

- `<colour>` = brand, danger, warning, success, info, discovery.
- **Two text ladders (option B):** neutral `default` 90 · `subtle` 70 · `subtlest` 60. Colours `strong` 90 · `default` 70 · `subtle` 60. `default` = everyday text in both. `strong` works on white and on its own coloured fill. "on-" only for text that works on one background only (`on-solid`).
- Hidden scale: `size/6`, `size/28`, `size/36` (focus radii of every preset; 28 also the Rounded preset's xl radius).
- Disabled = one look for every emphasis and tone. Solid colours, no opacity (011).

### Button
- One set per emphasis (013): **Solid** (`background/<tone>/solid` + `on-solid`, the one main action) · **Default** (`background/<tone>/default` + `text/<tone>/strong`) · **Outline** (no fill, `border/default` 1 px, text `text/<tone>/default`) · **Subtle** (no fill, text `text/<tone>/default`). Neutral text = `text/default`.
- `Tone`: Brand · Neutral · Danger. Variant property (not a variable mode).
- `Shape`: Default (`radius/md`) · Round (pill, `radius/full`) (013).
- Heights (fixed, `size/control/*`): Small 32 · **Medium 40 (default variant)** · Large 48 · Extra Large 64.

| Size | label | icon | side padding | gap |
|---|---|---|---|---|
| Small | label/md 14/16 | 16 | 12 (inset md) | 4 |
| Medium | label/md 14/16 | 16 | 16 (inset lg) | 8 |
| Large | label/lg 16/20 | 20 | 24 (inset xl) | 8 |
| Extra Large | title/md 16/24 | 24 | 32 (inset 2xl) | 8 |

- Label: one line, truncates with "…".
- `Icon Start` / `Icon End` booleans with a nested `Icon`. Icon-only = Icon Button.
- Full width = instance set to Fill.

### Icon
- `Icon` component: Material Symbols glyph, `Size` 2X Small–2X Large bound to `size/icon/*`, text property `Name` (lowercase ligature, e.g. `arrow_forward`). Colour comes from the parent.
- Font = brand setting `icon/family` (default Rounded; Sharp possible). Weight `icon/weight` 300, not following the text's weight. Optical size: set by hand in Figma if the font panel shows it (the API only exposes FILL, GRAD, wght); automatic in code.

## Why
- Emphasis names follow the colour ladder (003 / 005): one model. Outline for secondary actions on busy backgrounds.
- `Rest` instead of "enabled": "enabled" clashes with `Disabled`. "Default" would clash with the Default emphasis.
- Title Case: reads better in Figma's panels; code keeps its own convention. Pages follow the same rule, so every name in a file reads the same way.
- Medium default: Material's default button is its small size (40) with a 48 touch area; our Medium gets the same invisible padding, so it stays AAA.
- `/default` rule: a name can't be both a token and a folder in the token file; in Figma it also hides the token outside its folder.
- Option B: coloured text at 90 is nearly black, so coloured everyday text can't sit at neutral's grades. Each family keeps `default` as everyday text; colours go one step up (`strong`).
- Dark `on-solid` same colour: follows "text on a coloured fill is the same colour" (005); contrast unchanged (7.4–7.5:1).
- Icon = line height: icon and text share one box, the icon never makes the row taller (Material, Fluent).
- Extra Large: Material uses a title style on its larger buttons; side padding about half the height (32 / 64), like Large (24 / 48).
- Focus radius in tokens: Figma and native apps need the values; on the web the outline follows the element's radius.

## Rejected
- Tone via a local variable mode.
- Opacity for disabled (011).
- Focus radius as plain numbers (no token).
- Min-height or hugging height for buttons; fixed-height wrapper; button-only padding token.
- Option A for coloured text (same grades as neutral: everyday coloured text would be called `subtle`).
- One shared `on-solid` for every colour.
- Text-size icon rule (Atlassian, Carbon); icon weight following the text's weight.
- Abbreviated size values (sm, md…) and lowercase names in Figma.
- Large 48 as the default variant.

## Open
- **Density in components:** Button sizes are fixed variants, so Compact doesn't change them yet. Later: the default size points to `size/control/default`.
- **Loading state** for Button and Icon Button: after the Spinner. The button keeps its width; the label is hidden but still read aloud.
