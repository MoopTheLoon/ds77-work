# Figma → code changelog

_Since 4 Dec 2026, 02:21 (Augustin): changes are made in Figma first. Every change is logged here, then ported to code in one big update. Baselines in Figma: pages "_Snapshot 2026-12-04" (before any Figma-first change) and "_Snapshot 2026-12-04 (after slots)". Code side already prepared: branch `wip/size-primitives-typography-roles` (size.N primitives, semantic sizes and comp referencing them, typography by role)._

_**4 Dec 10:49 — scope change:** the DS becomes Augustin's career-wide system (web, mobile, tablet, desktop, TV; brands; modes). Foundations are being reworked: proposal in `foundations-v3-proposal.md` + Figma page "Foundations v3 — proposal". Entries 1–6 below may be superseded once v3 is approved._

## To port to code

### 1. Sizes in two layers (Fluid structure) — Claude, 4 Dec 02:25
- New hidden collection **.Global Sizes**: `size-N` primitives (0, 1, 2, 3, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 28, 32, 36, 40, 44, 48, 52, 56, 64, 68, 72, 76, 80, 88, 96, 9999).
- Collection **Size → Sizes** (semantic), every value aliases a `size-N`:
  - `space/*` → **`spacing/*`**, `radius/*` → **`border-radius/*`** (full = size-9999, was 999), `border/*` → **`border-width/*`**, `icon/*`, `control/*`, `layout/*` unchanged.
- **`comp/*` removed** (88 variables). Every component layer that used one is now bound to the `size-N` of the same value (661 bindings). Code: component specs reference `size.N` and are not exported as variables.
- `motion/*` moved to a new collection **Motion** as `duration/*` (fast 120, base 220, slow 400, loop 1800).

### 2. Typography variables (Fluid structure) — Claude, 4 Dec 02:25
- `font/family/*` → **`font-family/*`** (display GT Flexa, text Geist, mono GT Flexa Mono, reading Piazzolla).
- `font/style/*` → **`font-weight/*`** (regular, medium, semibold, italic — values are Figma style names).
- **`font-size/*`** and **`line-height/*`** by role, aliasing `size-N`: text-xs 12/16 · text-sm 14/20 · text-md 16/24 · text-lg 18/28 · text-xl 20/28 · heading-sm 24/32 · heading-md 32/40 · heading-lg 36/44 · heading-xl 72/76.
- **`letter-spacing/none`** = size-0; letter-spacing 0 everywhere.
- All 16 text styles bound to these (size, line height, letter spacing, and family + weight where the font can be loaded by the plugin API).

### 3. Shadow styles use variables — Claude, 4 Dec 02:27
- Semantic colours **`elevation/shadow/raised|floating|overlay`** (alpha black 8 / 12 / 16).
- Shadow/raised, floating, overlay: colour, offset x / y, blur, spread all bound (offsets and blur → size-N).

### 4. Colours: 50–950 scales and three layers (Fluid structure) — Claude, 4 Dec 02:35 (plan: `colour-plan.md`, approved: status solids stay 500 with dark text)
- **Scales regenerated** in OKLCH, 11 shades 50 → 950, from the same seeds; **500 = the seed** in light and dark; dark scales run the other way (50 darkest). Families: violet, grey, orange, red, amber, green, blue (teal, pink dropped). Generator: `packages/ds/scripts/scratch/gen11.mjs` (to commit with the update).
- **.Global Colors** (hidden): `light|dark/<family>/<family>-<shade>`, `white`, `black`, `alpha/black-8|12|16|40|60`, `alpha/white-16|75`.
- **.Reference Colors** (hidden, modes Default / Flick / Ritual): `light|dark/neutral/neutral-*` (grey), `brand/brand-*` (violet / orange / orange), `status/danger|warning|success|information/*-*` (red, amber, green, blue); derived per theme: `brand/{text, strong, on-solid, solid-hovered, solid-pressed, action, action-hovered, action-pressed, on-action}` and the same (minus action) for each status.
- **Contrast rules** (now for brand and status): text 700 if 4.5:1 else 800 · strong (borders, focus, icons) lightest of 500/600/700 at 3:1 · on-solid white if 4.5:1 on the solid and its states, else **black** (near-black grey failed on red) · hovered / pressed go darker under white text, lighter under black text · action = brand fill if white passes, else neutral 950. Result: violet → white text, violet buttons; orange, red, amber, green, blue → black text on 500.
- **Old "Primitives" collection deleted**; screen frames' theme modes moved to .Reference Colors.
- **Color → Colors** (semantic, Light / Dark), 114 variables:
  - Renamed (bindings kept): `background|text|icon/{danger,warning,success,info}/…` → `…/status/{danger,warning,success,information}/…`; `background/*/solid` → `…/solid/default`; `border/{status}/default` → `border/status/*/strong`; `background/overlay/scrim` → `elevation/scrim`.
  - New: `…/tertiary/hovered`, `…/solid/hovered` (neutral, brand, status, action), `background/neutral/elevated/hovered`, `background/status/*/tertiary/*`, `text/brand/contrast`, `text/status/*/contrast`, `icon/status/*/on-solid`, `border/neutral/moderate`, `border/brand/subtle`, `border/status/*/{subtle, moderate}`.
  - Shade per role: see `colour-plan.md` §3 (e.g. secondary 50, tertiary 100/200/300, solid 500, neutral text 950/700/600/400, borders 100/200/300/500).

### 5. Augustin's marks on typography variables — seen 4 Dec 02:36
- `font-weight/semibold` renamed **`font-weight/❌ semibold`** and `font-family/reading` renamed **`font-family/❌ reading`** — read as "to remove". Still used by: semibold → Text/bodyStrong, Text/overline; reading → Reading/readTitle, readBody, readLead. Decision needed before deleting (what replaces them).

### 6. Text style font bindings — Claude, 4 Dec 02:37
- Bound `font-weight` on Text/hero, display, subtitle (medium) and Text/code, tag (regular).
- Found: Text/hero, display, subtitle are set to **Geist Medium** (not GT Flexa); Text/code and Text/tag are **Roboto Mono** (not GT Flexa Mono). Their `font-family` stays unbound: the plugin API can't load GT Flexa / GT Flexa Mono (not available to Figma's servers), and binding them to Geist would be wrong. Text/title is GT Flexa with family bound, weight unbound for the same reason.
- To do by Augustin in the desktop app: hero, display, subtitle → font-family/display (+ weight medium); title → font-weight/medium; code, tag → font-family/mono.

### 7. Proposal page — Claude, 4 Dec 11:05
- New page **"Foundations v3 — proposal"** (plain frames, no variables): light and dark palettes (13 wheel hues, 3 neutrals, brand violet and orange, contrast-anchored 50–950), the same semantic demo for both brands in both modes, nested radius example. Nothing else changed. To delete or replace once v3 is built.

## Already in code (not to port)
- Slots, hug sizing, FAB shape, Divider orientation, Text/tag, BackPill = elevated Button (4 Dec 02:30, commit 07f7f91).
- font.size / font.lineHeight tokens and letter-spacing 0 (commit 8d4d950) — superseded by the role names above (branch wip).

## Notes for the code update
- Rename colour token names in components (`danger/…` → `status/danger/…`, `/solid` → `/solid/default`, overlay scrim → elevation/scrim).
- Replace Radix scales + `scales.cjs` with the 50–950 generator; `theme-rules.mjs` gets the new rules (states, black on-solid, status families).
- Hovered states are new: wire them to web hover / TV focus in Pressable.
- Phone preview bugs found 4 Dec: ArticleRow wider than a narrow phone (text column needs to shrink); NavBar covers the end of lists (add bottom inset to scroll content).
