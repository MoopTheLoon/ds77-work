# 029 — Tone collection

**Approved:** 15 Dec 2026 by Augustin. Work page: "✅ 040 · Tone collection — 7 status modes, accents stay tokens" (option A). Built in Foundations the same night.
**Amended:** 15 Dec 2026 (Work "✅ 052", option G1) — new string token **`tone/icon/name`**: the Material Symbols name of the fixed status icon per tone. A glyph bound to it changes with the mode, so one drawing gives the right colour and the right icon. First user: Status Tag.

## What
- **One collection `Tone` in Foundations, 7 modes:** Neutral (default) · Brand · Info · Success · Warning · Danger · Discovery.
- **9 tokens.** The 8 colours are aliases of the Color collection (so light / dark still work):

| Token | Neutral | Other modes | Use |
|---|---|---|---|
| `tone/background/default` | `background/neutral/default` | `background/<tone>/default` | soft fill (status tag Subtle, banner) |
| `tone/background/solid` | `background/neutral/solid` | `background/<tone>/solid` | solid fill (status tag Bold) |
| `tone/text/strong` | `text/default` | `text/<tone>/strong` | text on the soft fill |
| `tone/text/default` | `text/default` | `text/<tone>/default` | coloured text on the page |
| `tone/text/on-solid` | `text/neutral/on-solid` | `text/<tone>/on-solid` | text on the solid fill |
| `tone/icon/default` | `icon/default` | `icon/<tone>/default` | status icon on the page or soft fill |
| `tone/icon/on-solid` | `icon/neutral/on-solid` | `icon/<tone>/on-solid` | status icon on the solid fill |
| `tone/border/default` | `border/default` | `border/<tone>/default` | border (3:1) |
| `tone/icon/name` (string) | `circle` | Brand `progress_activity` · Info `info` · Success `check_circle` · Warning `warning` · Danger `error` · Discovery `star` | the status icon's glyph |

- `tone/icon/on-solid` was added to the 7 tokens of the test: the on-solid rule (005, 15 Dec) says an icon uses an icon token, and Bold status tags put an icon on the solid fill.
- **Who uses it:** status components only (Status Tag, later Banner, Toast, Inline Message…). They are drawn once with `tone/…` tokens; the mode on the component (or a frame) picks the colour and the icon.
- **Who doesn't:** the Button family keeps `Tone` as a variant (012). Accent colours (024) are not modes: 12 hues don't fit the 10-mode plan limit; they stay plain tokens. Badge (028) is counts and dots only.
- **Code:** `data-tone="danger"` on the element. Tokens `--ds77-tone-…` point to the colour tokens with `var()`. The neutral set is declared on `:root` and on every `[data-theme]`, so tones follow the colour mode. Limit: an element with `data-theme` inside a `data-tone` element goes back to Neutral; put `data-tone` on or inside the themed element. `--ds77-tone-icon-name` exists; components also read the same table from their contract.
- Contrast: nothing new to check. Every tone pair is a role pair already in the check.

## Why
- Material, Atlassian and Spectrum all have "status" variants that repeat the same anatomy per colour. A mode keeps one drawing per component instead of 7 variants, and a new status component costs nothing per tone.
- Figma variable modes are how Figma itself recommends theming a component by context. Text can be bound to a string variable too, so the icon follows the same switch (G1).

## Rejected
- Option B: 7 status + 12 accent modes in one collection (plan limit: 10 modes).
- A `Tone` variant on every status component (7× the variants).
- G2 (Work 052): a `Tone` variant for the icon and the mode for colours — two places to set one thing, a red tag with a check becomes possible.
- G3: a free icon — breaks "fixed icon per tone" (028).

## Consequences
- Status Tag built 15 Dec (Work 052).
- The Work file's local collection "Tone (test 040)" is test only; Work mockups use the published `Tone` collection.
