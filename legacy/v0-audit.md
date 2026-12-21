# DS:77 — Legacy v0 ("Augustin DS" artifact) — recovered reference

Source: https://claude.ai/artifact/HdbWta8WeN6aXgSvRX2VjJ (Expo / React Native Web build). Recovered 2026-12-04.
Status: **reference only**. Nothing here is approved for the new DS — every foundation must be re-proposed and approved.

## What existed
- **Brands/themes:** `default` (violet), `flick` (orange), `ritual` (orange, same as flick) × light/dark
- **Primitives:** Radix Colors scales, copied as-is: violet, grey (slate-ish), red, amber, grass, blue, teal, pink, orange + dark variants, base, alpha
- **Semantic colours:** `background/ text/ icon/ border` × `neutral / brand / danger / warning / success / info / media / action`, plus `on-solid`, `on-action`, `focus`, `overlay/scrim`
- **Type:** GT Flexa Medium (display: hero 72/76, display 32/40, title 24/32, subtitle 20/28) · Geist (body 16/24, label 16 & 14, small 14/20, caption & overline 12/16) · GT Flexa Mono (code 14/20, tag 12/16) · Piazzolla for reading (title 36/44, body 18/28, lead italic)
- **Space:** hair 2, xxs 4, xs 8, sm 12, s 16, ml 20, m 24, l 32, xl 40, xxl 48, xxxl 64
- **Radius:** sm 8, smd 12, md 16, lg 24, xl 32, full 999
- **Control heights:** xs 32, s 40, m 48, l 56 (target 48) · **Icons:** 16/18/20/24/32/40
- **Border:** hairline 1, bar 3, focus 3 + offset 2
- **Motion:** fast 120, base 220, slow 400, loop 1800 (no easing tokens)
- **Shadow:** raised (y2 b8 8%), floating (y4 b16 12%), overlay (y8 b24 16%)
- **Components (33 specs):** AppMark, ArticleRow, BackPill, Badge, Button, Card, Checkbox, Chip, Divider, EmptyState, Fab/ExtendedFab, IconButton, IconTile, ListItem, Loader, MenuItem, NavBar, NavItem, PageHeader, ProgressRing, Linear/CircularProgress, Radio, SearchField, SectionHeader, Sheet, Slider, Snackbar, Switch, Tab/TabRow, Tag, TextField, Tooltip, TopBar

## What to keep (ideas, not values)
- Three-layer model: primitives → semantic → component
- Semantic naming by role/intent/emphasis/state; dedicated `media` and `action` roles
- Brand = theme swap on the same semantics (default / flick / ritual)
- Separate reading typography (long-form)
- Font trio direction: expressive display + neutral UI sans + mono

## Issues found
- **Contrast:** disabled text on white 1.9:1; violet focus ring / brand icon on dark 3.75:1 (fails AAA, borderline); white on orange/9 2.97:1 (the reason flick used dark-on-orange); white on violet/9 4.93:1 (AA only, not AAA); border/strong 3.79:1
- **Clone risk:** colours are Radix verbatim; component metrics (switch 52×32, FAB 56/80/96, nav indicator 56×32, state layer 40, tabs 48/64) are Material 3 verbatim
- **Naming:** space scale is inconsistent (sm 12 < s 16, ml, smd); typography roles mix UI and app-specific names
- **Gaps:** no breakpoints / density / platform (TV, desktop) axis; no easing curves; no z-index; no type scale for TV/desktop; ritual duplicates flick; shadows only expressed as opacity (no dark-mode strategy); single brand colour hard-coded in focus
- **Licensing:** GT Flexa is a paid licence — to confirm before reusing in a public, "take it and use it" DS

Full raw values: `legacy/v0-tokens.json`
