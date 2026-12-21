# 031 — Divider, Breadcrumbs, Icon Tile, Skeleton

**Approved:** 17 Dec 2026 by Augustin (Work ✅ 060, ✅ 061, ✅ 062, ✅ 063). Built 17 Dec in Components.
**Amended 18 Dec 2026 (Augustin, Work ✅ 073, 024 amended):** Icon Tile uses **accent colours only**: Grey (default, was Neutral), Brand and the 12 hues, all from `…/accent/<hue>/…`. The colour choice lives in Icon Tile, not in the components that use it (Empty State). PR #58 (breaking for code: `neutral` → `grey`).

## Divider (Work ✅ 060, D1)
- 1 px line in `border/subtle`. Horizontal / Vertical. Optional label ("or": `body/xs`, `text/subtle`, 12 from the lines).
- **No spacing of its own:** the space around it is the container's gap or padding (like Menu). Inset = the container's padding, not a Divider option.
- Vertical: as tall as what it separates (toolbar: the icon, 20).
- Rejected: D2 `border/default` (too strong for everyday use).

## Breadcrumbs (Work ✅ 061, B2 + E2)
- Links = Link, Subtle tone (`text/subtle`, underline on hover), size = the text it sits with (`body/sm` by default).
- Separator: **"/"** in `text/subtlest` (B2).
- **Current page: `text/default`, semi-bold**, not a link (`aria-current="page"`).
- Long trails collapse the middle into a **"…" button with the `more_horiz` icon 16** (E2): Extra Small 24 × 24, radius sm, `icon/subtle` at rest, Subtle states (8 / 16 %), Focused = hover + ring, Open = pressed look while its Menu is open. The Menu lists the hidden steps.
- Rejected: B1 chevron separator; E1 the "…" character.

## Icon Tile (Work ✅ 062)
- An icon in a filled shape, not clickable (clickable = Icon Button). Sizes = Avatar boxes: Small 32 (icon 16) · Medium 40 (20) · Large 48 (24) · Extra Large 64 (32).
- **Both shapes:** `Shape` Square (radius by size: sm / md / md / lg) and Circle. Square by default (a circle can read as an Avatar).
- **Accent colours only (18 Dec):** `background/accent/<hue>/default` + `icon/accent/<hue>/default`, <hue> = **grey** (default), **brand** or one of the 12 hues. No meaning, never status.
- **Which colour:** Grey by default. Brand or a hue only to make the tile stand out or to tell items apart (one hue per item, always the same).
- No Solid for now (it would need a new `icon/accent/<hue>/on-solid` token).

## Skeleton (Work ✅ 063, K2)
- Shapes in `background/neutral/subtle` (5 / 85). Each shape copies the real part: text lines ≈ cap height, avatar = circle, tile / card = its radius.
- **No shimmer yet.** Later, as one "loading" effect that can go on text, skeletons and others (look at how other systems do it first). Motion for now: none or a pulse, decided then. Reduced motion: static.
- Screen readers: `aria-busy` on the region + one "Loading" status message; the shapes are hidden.
- **Rule (Augustin, 17 Dec): when building a new component, ask whether it needs a skeleton version**, and make that skeleton follow the component's real sizes (heights, radii, text lines).
- Rejected: K1 `background/neutral/default` (heavier).

## Why
- Divider: the quietest line works everywhere; spacing from the container keeps one rule for space.
- Breadcrumbs: a slash is lighter and familiar from paths; the bold current page says "you are here" without being a link; `more_horiz` is the system's one "more" glyph.
- Icon Tile: same sizes and colours as Avatar keep rows aligned; both shapes cover settings rows (square) and feature lists that want a round look. One list of colours with no meaning (accents), so every tile has the same weight.
- Skeleton: the lighter grey keeps loading screens calm; skeletons that match real sizes don't jump when content arrives.
