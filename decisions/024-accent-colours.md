# 024 · Accent colours (decorative)

Date: 12 Dec 2026 · Status: decided, created in Foundations (Color collection) · Options: Work 036
**Amended:** 13 Dec 2026 (Augustin, Work 040) — icon and border tokens added for every hue (24 more, 72 in all), so a tag or a Tone test can use the same 7 slots as the role colours.
**Amended:** 18 Dec 2026 (Augustin, Work ✅ 073) — two more accents, **`grey`** and **`brand`** (12 tokens, 84 in all), on the same ladder as the hues. Components with no meaning (Icon Tile, Tag, Avatar) use **only accents**: Grey (default), Brand and the 12 hues; their old "Neutral" option becomes Grey. Role tokens (`neutral`, `brand`…) keep their own grades: they are for UI with meaning. Created in Foundations 18 Dec, **waiting for publish**.
**Amended:** 22 Dec 2026 (Augustin): `text/accent/<hue>/default` (70 / 20, AAA) and `subtle` (60 / 30, AA) added for the 14 accents (28 tokens, 112 in all). Coloured words on a surface; same three steps as every other coloured text. First use: code colours (060). Created in Foundations 22 Dec, **waiting for publish**.

## Why
Role colours (brand, danger, success, warning, info, discovery) mean something. A red avatar or tag drawn with `danger` reads as an error. Accent colours only tell things apart: people, categories, labels.
Grey and Brand join the accents so those components pick from one list of colours that mean nothing. Two logics, each one consistent: role tokens tuned for UI (e.g. neutral fill 80 in dark, icon 90 / 10), accents one identical ladder for every colour.

## Decision
- **14 accents, named by hue or source, never by meaning:** grey, brand, red, orange, amber, lime, green, teal, cyan, sky, blue, violet, magenta, pink.
- **No new colours:** aliases of the palette, at the grades our coloured fills already use. `grey` aliases the brand's neutral scale, `brand` the brand scale (so both follow each brand).
- **8 tokens per accent = 112:**

| Token | Light | Dark | Pair |
|---|---|---|---|
| `background/accent/<hue>/default` (soft) | 10 | 70 | `text/accent/<hue>/strong` |
| `text/accent/<hue>/strong` | 90 | 10 | |
| `text/accent/<hue>/default` (22 Dec) | 70 | 20 | any surface (AAA) |
| `text/accent/<hue>/subtle` (22 Dec) | 60 | 30 | any surface (AA) |
| `background/accent/<hue>/solid` | 60 | 30 | `text/accent/<hue>/on-solid` |
| `text/accent/<hue>/on-solid` | white | 90 | |
| `icon/accent/<hue>/default` (13 Dec) | 70 | 20 | same grades as `icon/<role>/default` |
| `border/accent/<hue>/default` (13 Dec) | 60 | 40 | same grades as `border/<role>/default` (3:1) |

- **Contrast:** soft ≈ 13:1 light / 7.2:1 dark (AAA). Solid ≥ 6.4:1 light (AA, like role solids) / ≥ 7.4:1 dark (AAA). Icon and border follow the grade rule (gap ≥ 40 → 3:1).
- **Used by:** Avatar, Tag (Category), Icon Tile — accents only (18 Dec). Badge uses role colours. Never for status: status uses role colours and Tone.
- Scopes and descriptions copied from the role tokens.
- **Not a Tone mode:** the Figma plan allows 10 modes per collection, and there are 14 accents (Work 040). Accents stay plain tokens; Tone modes are for the 7 roles.
- With today's brand (violet), `brand` and `violet` look the same; they differ with any other brand.

## Later
- Code can pick an avatar's colour from the name (same name → same hue). Parked.
