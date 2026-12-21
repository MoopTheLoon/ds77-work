# 001 — Scope and architecture

**Status: APPROVED 4 Dec 2026 → see `docs/decisions/002-scope-and-system.md`.** Kept as history.

---

## 1. Scope

**v1 covers**
- Web: responsive sites and web apps (mobile → wide screens).
- Native apps: phone and tablet (iOS, Android).

**Later** (names and structure leave room for them): desktop apps, TV.
**Not planned:** watch, car, print, email templates.

**Axes** — what can change, and what it changes:

| Axis | Values | Changes |
|---|---|---|
| Brand | Default + one per product (≤ 10) | Brand colour, neutral tint, fonts, roundness |
| Mode | Light, Dark (+ High contrast later) | Colours only |
| Device | Mobile, Tablet, Desktop, Wide (TV later) | Grid, margins, section spacing, heading sizes |
| Density | Comfortable, Compact | Control heights, inner spacing, gaps |

Components never know which brand, mode or device they're in. They only use semantic tokens.

---

## 2. Token layers

Three layers. Each layer only points to the one below.

1. **Primitives** — raw values with no meaning. Colour scales, the size scale, font families, durations. Hidden from designers.
2. **Semantic** — values by intent: "text primary", "space between items", "radius of a container". This is what designers and components use. This is where brand, mode and device switch.
3. **Component** — **only to fill a gap.** Components use semantic tokens. A component token is added only when no semantic token fits, or when a brand must change one component and nothing else. Each one is logged with the reason.

Why: this is what most current systems do (semantic first). Full component token sets (one token per property of every component) multiply names and are hard to maintain.

**Figma** (Professional plan: 10 modes per collection, no extended collections). _Superseded by draft 002, section 2._

| Collection | Modes | Visible |
|---|---|---|
| `.Primitives` | 1 | Hidden |
| `.Brand` | One per brand | Hidden |
| `Color` | Light, Dark | Yes |
| `Device` | Mobile, Tablet, Desktop, Wide (+ TV later) | Yes |
| `Density` | Comfortable, Compact | Yes |
| `Type`, `Effects`, `Motion` | 1 (type sizes come from Device) | Yes |

### Density — how real systems do it

| System | Density modes | Set by | Changes | Text |
|---|---|---|---|---|
| SAP Fiori | Cozy, Compact | Input: touch → cozy, mouse → compact. User can switch on hybrid devices | Control size, spacing | Same size |
| Cloudscape (AWS) | Comfortable, Compact | User setting. Comfortable is default | Spacing tokens (`space-scaled-*`) | Same size |
| Material | 0, −1, −2, −3 (−4 px each) | Per component or screen | Component height | Same; touch target stays 48 |
| Carbon | Normal, Condensed (experimental) | Layout context | Inner padding | Same |
| Adobe Spectrum | No density. "Platform scale": Medium, Large | Platform: desktop → medium, mobile → large | Everything ×1.25, text included | Changes |

**What they agree on**
- Density is **separate from screen size**. It follows the input (touch or mouse) or the user's choice.
- Density never changes text size.
- Touch targets stay large, even when controls look smaller.
- One density per screen. Never mixed (SAP).

**So for DS:77**
- **Two collections**: `Device` (layout) and `Density` (controls). This matches SAP and Cloudscape.
- `Device` changes grid, margins, section spacing, heading sizes. **Not** control sizes.
- `Density` changes control heights, inner padding, gaps. **Not** text.
- Comfortable is the default. Compact is for mouse and keyboard. On touch, the hit area stays ≥ 44 px (AAA 2.5.5) even in compact.
- Products may let users switch (Cloudscape pattern).

Bonus: it fits the Figma Pro limit (5 + 2 modes instead of 10 in one collection).

**Code:** DTCG JSON (the W3C token format) → Style Dictionary builds CSS, JS/TS, iOS, Android.

---

## 3. Naming

- One pattern: **category / property / role / emphasis / state**.
  Example: `color/background/brand/solid/pressed`.
- Lowercase, words joined with `-`. Figma uses `/`, code uses `.`.
- Primitives use numbers (`blue/600`, `size/16`). Semantics use words (`sm`, `md`, `lg`).
- Same name in Figma and code. Always.

**States vs props**
- **States** (what the user is doing): `rest`, `hovered`, `pressed`, `focused`. They change on their own.
- **Props** (what the component is): `selected`, `disabled`, `error`, … Set by the code, and they sit on top of states.
- A disabled component has no hovered or pressed. A selected one can be hovered or pressed.
- Token example: `color/background/brand/selected/hovered`.

---

## 4. Figma files

**Libraries** (in the team folder):
1. **Foundations** — variables, styles, foundation docs.
2. **Components** — uses Foundations.
3. Later: **Patterns / Layouts**.

**Icons:** Material Symbols, used as a font in Figma and code. No icon library. One small `Icon` component (name + size) so components can swap icons.

**Same page order in every file:**
1. Cover
2. Release notes
3. `---`
4. Content pages (one per foundation or component)
5. `---`
6. `_Playground` (tests, never published) · `_Archive`

**Utility components** (shared by all files): Cover, Release note entry, Page header, Section header, Spec annotation, Do / Don't, Status badge.

**Versioning**
- Version numbers follow semver: `major.minor.patch`. Major = breaking.
- Breaking change → Figma branch → review → merge → publish.
- Each publish = one release note in Figma + one entry in `CHANGELOG.md`.
- Each component has a status: Draft · Review · Stable · Deprecated.

---

## 5. Accessibility gate

Checked on every build, results shown as AA / AAA per pair:
- Text: 4.5:1 (AA), 7:1 (AAA). Large text: 3:1 / 4.5:1.
- Icons, borders, focus: 3:1 (no AAA level for non-text, except focus appearance, 2.4.13).
- Targets: 24×24 minimum (AA), 44×44 (AAA, 2.5.5).

**Must pass:** primary and body text at **AAA (7:1)**. Everything else at **AA** minimum.
**Reported:** every pair's AA / AAA result, so we see what reaches AAA beyond text.

---

## Decided (4 Dec)
- v1 platforms: web (responsive) + native phone & tablet.
- Density axis from day one.
- Component tokens only to fill a gap.
- AAA for text, AA floor.

- Icons: Material Symbols font, no library.
- States `hovered`, `pressed`, `focused`; `selected` and `disabled` are props.

- Density: own collection, follows input and user choice, never changes text.
- References: see `docs/references.md`.

## Still open
_Nothing. Ready for approval._
