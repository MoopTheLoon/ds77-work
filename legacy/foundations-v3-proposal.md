# Foundations v3 — proposal (for approval)

_4 Dec 2026, 11:00. New goal (Augustin, 4 Dec 10:49): **one DS for everything he designs or builds in his career** — websites, mobile, tablet, desktop, TV; themes and modes; customisable per brand; foundations "best of the best". Material 3 stays a reference, not the model: simpler, closer to Radix / Apple HIG / Geist / shadcn / Primer / Atlassian. Everything decided yesterday can be questioned. **Figma first**: nothing changes in code until Figma is final. Visual proposal in Figma: page "Foundations v3 — proposal"._

## Constraints checked
- **Figma plan: Professional.** Tested in the file: **10 modes per collection max**; **extended collections refused** ("outside of enterprise plan"). So "extended collections" for brands and fonts are built as a **Brand collection with one mode per brand** (up to 10). Same structure as Fluid; if you ever move to Enterprise, each mode becomes an extended collection without renaming anything.
- **Contrast standard:** WCAG 2.2 AA stays the gate. WCAG 3 / APCA is still a draft (APCA was removed from the working draft); I can add APCA as an extra report, not as the rule.

## 1. Colour — one logic for every hue, every brand, both modes

**Idea in one line: a step number means a contrast, not a colour.** Every step of every hue is placed by its contrast against the page (Leonardo / Evil Martians "Harmony" approach), in OKLCH. So `600` is "carries white text at 4.5:1" in red, orange, violet, blue… and in dark mode too. Swapping a brand hue can never break accessibility.

| Step | Contrast vs page | Role (same in light and dark) |
|---|---|---|
| 50 | 1.04 | page tint, subtle section background |
| 100 | 1.10 | tinted surface (badge, banner, selected row) |
| 200 | 1.22 | tinted surface hovered |
| 300 | 1.45 | tinted surface pressed, decorative border |
| 400 | 2.0 | border (non-essential), disabled text on tint |
| 500 | **3.0** | **icons, input borders, focus ring, charts** (WCAG non-text 3:1) |
| 600 | **4.6** | **solid fill with white text** (buttons, badges); placeholder text |
| 700 | 6.4 | **coloured text and links** (passes on every tinted surface up to 200) |
| 800 | 9 | text hovered / pressed |
| 900 | 12.5 | high-contrast coloured text |
| 950 | 15.5 | darkest (neutral: primary text) |

- **Dark mode = the same table against the dark page** (mirrored). Semantic tokens use the **same step in both modes** (text = 700 in light and in dark). Only the palette swaps.
- **Dark mode is calmer:** tints and surfaces lose 45–65 % of their chroma, fills 10–15 %, so nothing vibrates on dark (Material, Apple, GitLab guidance). The dark page is a near-black grey, never #000; primary text is off-white (~#E8E9EB), never #FFF.
- **Hue wheel:** 13 hues around the OKLCH wheel (red 25°, orange 55°, amber 85°, yellow 105°, lime 130°, green 150°, teal 180°, cyan 210°, blue 250°, indigo 275°, violet 300°, magenta 330°, pink 355°) + 3 neutrals (grey 0 chroma, **slate** cool, **stone** warm). Every hue has the same peak chroma, so none shouts louder than another. Small hue corrections where the eye needs them: yellows and oranges turn slightly redder as they darken (no mustard-green), blues slightly cyan as they lighten (Bezold–Brücke / Abney effects).
- **Brand = any hue**, not only wheel hues: a brand gives its key colour, the generator builds its 11 steps with the same contrast table. Violet #8A5CB3 → its 600 is #945CC3 (white text 4.6:1). Orange #F76B15 → 500 #F96800 (≈ your orange), 600 #C84E00.
- **Neutral tinted by the brand** (Radix practice): each brand picks its neutral (grey, slate, stone, or a brand-tinted grey at very low chroma).
- **Status colours:** danger red, warning amber, success green, information blue — fixed meanings, never from the brand. If a brand hue is within 30° of a status hue (e.g. orange vs red), the status always carries an icon + label (WCAG 1.4.1) and we can nudge the status hue by up to 15°.
- **Extended palette for content:** the 13 wheel hues are available as "accent" colours for tags, avatars, categories and charts (categorical data-viz uses steps 500 light / 500 dark).
- **Alpha:** black and white alpha scales for overlays and scrims.
- **Output:** sRGB hex in Figma (Figma is sRGB); OKLCH kept as source; P3 later for the web if wanted.

### Semantic colours (names kept, logic simplified)
- `background/neutral/primary` = page (white / dark 50) · `secondary` = 50 · `tertiary/default|hovered|pressed` = 100 / 200 / 300.
- `background/<brand|status>/secondary` = 50 · `tertiary/*` = 100 / 200 / 300 · `solid/default|hovered|pressed` = 600 / 700 / 800 · on-solid text = white (all hues, both modes).
- `background/neutral/solid/*` = 950 / 900 / 800 (near-black in light, near-white in dark — mirrored automatically) · on it: neutral 50.
- `text/neutral/primary|secondary|tertiary|disabled` = 950 / 700 / 600 / 400 → **tertiary text passes AA again** (it was removed yesterday).
- `text/<brand|status>/primary` = 700 · `contrast` = 900. `icon/*` = text step, or 500 for decorative icons. `border/*/minimal|subtle|moderate|strong` = 200 / 300 / 400 / 500. `border/focus` = brand 500.
- Removed: per-theme exceptions (black text on orange, near-black "action" buttons): one rule for all. The action colour becomes simply `brand/solid` again.

### Your choice needed
**A. Orange brand fill:** the rule gives deep orange #C84E00 with white text (your feedback: black on orange "is not nice"). The bright #F96800 stays for icons, borders, illustrations, the FAB background with a white mark at 3:1 (icon rule, not text). Alternative: allow "vivid" brands to use 500 + black text.

## 2. Type — roles that scale per device
- **Families live in the Brand collection** (per brand: display, text, mono). Default: GT Flexa (display), Geist (text), GT Flexa Mono (code). Reading serif (Piazzolla) removed as you marked; a brand can add one later.
- **Roles (like Primer / Geist / Apple):** Display L / M / S · Heading L / M / S · Body L / M / S (+ Strong) · Label L / M / S · Caption · Overline · Code. Replaces hero, display, title, subtitle, bodyStrong, body, label, labelCompact, small, caption, overline, code, tag (mapping table in Figma).
- **Sizes change per device** (Layout modes): body stays 16 everywhere (readability), headings shrink on mobile. Desktop ratio 1.25 (major third), mobile 1.2 (minor third). Line heights on a 4 px grid: headings ~1.15–1.25, body 1.5. Letter spacing 0 (your rule; most systems tighten display sizes slightly — say if you want −1 % on Display only).
- Weights: regular / medium / semibold only (semibold kept for Body Strong — or you prefer medium: your ❌).

## 3. Space, size, radius
- **Spacing:** 4 px base: 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128. Semantic: `spacing/inset/*` (inside components), `gap/*` (between items), `section/*` (between blocks, changes per device).
- **Radius scale:** none 0 · xs 4 · sm 8 · md 12 · lg 16 · xl 24 · 2xl 32 · full.
- **Nested radius rule (concentric):** inner radius = outer radius − padding, never below xs (Apple's concentric corners, WWDC 2025). Tokens are paired so it is automatic: e.g. Card lg 16 with padding 8 → its image gets sm 8; Sheet xl 24 with padding 16 → its inner card gets sm 8. Every container component documents its inner radius.
- **Roundness per brand** (customisation): the Brand collection holds the radius scale; a brand can be **Sharp** (0/2/4/6/8…), **Soft** (default) or **Round** (larger). Pill buttons stay `full` in every brand.
- **Controls:** heights 24 / 32 / 40 / 48 / 56 (xs → xl). Hit area ≥ 44 on touch devices, components grow their tappable area without growing visually.

## 4. Devices — one Layout collection
Modes: **Mobile** (< 600) · **Tablet** (600–1023) · **Desktop** (≥ 1024) · **Wide** (≥ 1440) · **TV** (960 × 540 dp, 10-foot).
- Grid: 4 / 8 / 12 / 12 / 12 columns; margins 16 / 32 / 48 / auto (max 1280 content) / 48 (TV safe area 48 × 27).
- Default control size: 48 mobile/tablet (touch), 40 desktop (pointer), 56 TV (remote focus).
- Type: heading sizes per mode (see §2); TV gets everything ×1.5.
- Section spacing: 48 / 64 / 96 / 128 / 64.
A frame set to "Mobile" resizes type and spacing by itself; components don't change.

## 5. Collections in Figma (Fluid-style tiers, Professional plan)
1. `.Palette` (hidden) — light and dark scales, alpha, white/black. Generated, never edited by hand.
2. `.Brand` (hidden) — **modes = brands** (Default, Flick, Ritual, + up to 7 more): brand hue scale, neutral choice, font families, radius scale. This is the "extended collection".
3. `Colors` — semantic colours · Light / Dark (room for Light HC / Dark HC later).
4. `Layout` — spacing semantics, grid, control defaults, heading sizes · Mobile / Tablet / Desktop / Wide / TV.
5. `Sizes` (primitives, hidden: `size-N`) · `Typography` (families via Brand, weights, sizes) · `Effects` (shadows, blur) · `Motion`.

## 6. Elevation and motion
- Light: 3 shadows (raised, floating, overlay). Dark: no visible shadows; elevation = one step lighter surface + `border/neutral/minimal` hairline (Apple, Material, Atlassian).
- Motion: durations 100 / 200 / 300 / 500 + 2 easings (standard, emphasised); springs for things that move (sheets, FAB), durations for fades. Respect "reduce motion".

## 7. Components to move away from M3 (after foundations)
Closest to M3 today, with the proposed simpler model:
- **Button** variants filled / tonal / outlined / text / elevated → **primary · secondary (tinted) · outline · ghost** + `tone=danger`, sizes sm/md/lg, shape pill/rounded. Elevated (BackPill) → "floating" style only where needed.
- **IconButton** same variants as Button.
- **FAB / Extended FAB** → a Button in "floating" style (same component, no separate M3 FAB).
- **Text field** M3 floating label → **label above the field** + helper text (Apple, Primer, shadcn, Atlassian).
- **Switch** M3 (thumb grows, icon) → iOS-like fixed thumb.
- **Tabs** M3 → **Segmented control** + underline Tabs.
- **Chip** (assist / filter / input) → **Tag** (read-only) and **Toggle pill** (selectable), nothing else.
- **Navigation bar** M3 pill indicator → keep your floating NavBar, already custom.
- **Progress, Slider, Sheet handle, ListItem 3-line** → simplify to plain versions.

## Order of work
1. You validate this page (+ the Figma proposal page). 2. I rebuild variables and styles in Figma (logged in `figma-changelog.md`), check every binding and contrast. 3. Components one by one in Figma. 4. Only then: code in one pass.

## Sources
radix-ui.com/colors (scale roles) · Adobe Leonardo / Spectrum (contrast-based generation, hue shifts) · Evil Martians Harmony & Harmonizer (equal contrast per step, OKLCH) · Tailwind v4 (OKLCH palette, 50–950) · Apple HIG Dark Mode + WWDC25 "Meet Liquid Glass" (concentric radius) · Material dark theme (desaturation) · Atlassian & GitLab colour refreshes · Figma help (extended collections = Enterprise; Pro = 10 modes since Oct 2025) · W3C WCAG 3 draft status.
