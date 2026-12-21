# 005 — Colour roles

**Decided:** 5 Dec 2026, Augustin. From draft 005. Palette v5 (spec `specs/colour-palette.md`).
**Amended:** 20 Dec 2026 (052 tracks, Work ✅ 090 D, Augustin) — **tracks are tints:** the empty part of a track (Progress Bar, Meter, Segmented Bar, Spinner, Progress Circle, Slider) is `tone/background/default` (or `background/<colour>/default`), 4 apart from the fill. The slider track is no longer `background/neutral/bold` (the 3:1 job moves to the thumb and the filled part); the switch track keeps `neutral/bold`. **An arc's stroke is its fill**, so a background token on an arc stroke follows rule 8.
**Amended:** 15 Dec 2026, 00:25 (Work "⏳ 051", approved by Augustin) — **on-solid family.** Things placed on a solid fill no longer borrow `text/<colour>/on-solid`. New per role (brand, neutral, danger, success, warning, info, discovery), 35 tokens, all aliases of existing palette steps: `icon/<colour>/on-solid` and `background/<colour>/on-solid` and `border/<colour>/on-solid` (= text on-solid), `background/<colour>/on-solid-subtle` (one step from the solid toward on-solid: light 50 / neutral 80, dark 40 / neutral 20) and `border/<colour>/on-solid-subtle` (two steps: light 40 / neutral 70, dark 50 / neutral 30). Opaque steps instead of white at 16 / 32 %: the palette's alpha twins match steps on the page, not white on a solid, so opaque steps keep "no new colours". Rule: **a token is used for its kind** (text, icon, background, border); state layers stay the element's text colour at 8 / 16 % (rule 5).
**Amended:** 6 Dec 2026 by 012 — coloured text ladder B (`strong` 90 / `default` 70 / `subtle` 60, `on-default` renamed `strong`); dark `on-solid` = same colour 90; neutral solid and disabled roles added.

## What a role is
A colour role = property / role / emphasis / state (decision 003). Every role is a **grade** chosen for its contrast job. Light and dark use the same grades logic; dark has its own values.

## Pages and surfaces
Decision 004 (revised 5 Dec): light page white; dark page grey-94, recessed 96, raised 90, overlay 85.

## Mapping

| Role | Light | Dark | Contrast |
|---|---|---|---|
| text / default | 90 | 10 | AAA |
| text / subtle (secondary) | 70 | 20 | AAA |
| text / subtlest (placeholder, helper) | 60 | 30 | AA |
| text / *colour* / strong (on white and on its default fill; was `on-default`) | 90, same colour | 10, same colour | AAA |
| text / *colour* / default (everyday coloured text: danger message, link…) | 70 | 20 | AAA |
| text / *colour* / subtle (012) | 60 | 30 | AA |
| icon / default · subtle · subtlest | 90 · 70 · 50 | 10 · 20 · 40 | ≥ 3:1 |
| border / subtle · default | 10 · 20 | 80 · 70 | dividers may be subtle |
| border / strong (inputs) | 50 | 40 | ≥ 3:1 (WCAG 1.4.11) |
| border / focus | 60 | 40 | ≥ 3:1 |
| background / neutral / subtle · default · strong | 5 · 10 · 20 | 85 · 80 · 70 | subtle = half step: never clickable |
| background / neutral / solid (012) | 90 | 10 | |
| background / *colour* / default | 10 | 70 | text on it AAA; also the track tint (052) |
| background / *colour* / solid | 60 | 30 | |
| text on solid (`on-solid`) | white | 90, same colour (012; neutral: grey 90) | AA light (6.4) · AAA dark (7.4–7.5) |
| icon · background · border on solid (`on-solid`, 15 Dec) | white | 90, same colour | same pairs as text on-solid |
| background on solid, soft (`on-solid-subtle`, 15 Dec) | colours 50 · neutral 80 | colours 40 · neutral 20 | on-solid text on it ≥ 4.5:1 |
| border on solid, decorative (`on-solid-subtle`, 15 Dec) | colours 40 · neutral 70 | colours 50 · neutral 30 | decorative (dividers, tracks) |
| disabled: background · text, icon · border (012) | 10 · 40 · 20 | 80 · 50 · 70 | not required |

*Colour* = brand, danger, warning, success, info, discovery. Every colour role uses the same grades, no exception. Warning = orange.

## Rules
1. **Two emphases for coloured fills:** `default` (banners, badges, tonal buttons, selected rows) and `solid`. Names from the 003 ladder. `subtle` and `strong` stay free for later.
2. **Dark coloured fills sit one step further from the page** (70, not the mirror 80). Colours look duller when dark (Hunt effect); Material does the same (containers tone 90 light / 30 dark). Greys have no colour to lose: neutral `default` keeps the mirror (10 / 80).
3. **Text on a coloured fill is the same colour** (title and message). Since 012 this also covers solid fills in dark mode; in light mode solid fills take white.
4. **Two text ladders (012):** neutral default / subtle / subtlest; colours strong / default / subtle. `default` = everyday text in both. "on-" only for text that works on one background only.
5. **States:** hover / pressed = the element's text colour on top at 8% / 16% (palette R12, Material state layers). Every state of every role passes AA.
6. **Half steps (5, 85, 95) are for elevation surfaces only.** Nothing clickable rests on them.
7. **Every pair is checked** by the contrast check on every build.
8. **A token is used for its kind (15 Dec):** text tokens for text, icon tokens for icons, background tokens for fills, border tokens for lines. Things on a solid fill use the on-solid family. State layers are the only exception (rule 5). **An arc's stroke is its fill (20 Dec, 052):** track arcs take background tokens.
9. **Tracks (20 Dec, 052):** the empty part of a track is the tint (`default`) of the fill's colour, 4 apart from the fill, round ends. It carries no meaning; the fill (or thumb) holds the contrast.

## Rejected (5 Dec)
- Fill next to the page (5 / 85) and "full" (5 / 85, title only coloured): too pale in dark.
- A second low-saturation palette ("calm"): replaced by the palette fade (R4).
- Neutral fill + coloured bar (F) as an alert variant.
- See-through fills for banners: lose vibrance.
- Tinted page in light (grade 5 = recessed level).
- (6 Dec) Coloured text at neutral's grades (option A); one shared `on-solid` for every colour.
- (15 Dec) White at 16 / 32 % for on-solid-subtle: needs new alpha colours; opaque steps do the same job.
- (20 Dec) Grey tracks touching the fill (option C, parked); 2 px gap (option E).

## Open
- None.

## Sources
- Material 3: colour roles, containers, state layers.
- Atlassian: emphasis ladder, `background.*` and `background.*.bold`; coloured text with a bolder step for text on light coloured fills.
- WCAG 2.2: 1.4.3, 1.4.6, 1.4.11.
- Adobe Spectrum / Leonardo: contrast depends on the page; dark needs more.
- Hunt effect: colourfulness drops at low luminance (Hunt 1952).
