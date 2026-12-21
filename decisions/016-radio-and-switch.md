# 016 — Radio + Radio Group, Switch

**Approved:** 6 Dec 2026 by Augustin. Tests: Figma "DS:77 Work", page "✅ 016 · Radio + Switch" (options, round 2, round 3).
**Amended:** 7 Dec 2026 — new Foundations token `background/neutral/bold` (50 / 40, 3:1) for the switch track when off (was `border/input` used as a fill). Approved by Augustin.
**Amended:** 13 Dec 2026 — **same size name = same text size** (rule in the index, same change as 015). Medium is now 14 text, Large 16 text (the old Small becomes Medium, the old Medium becomes Large). Approved by Augustin after the side-by-side test (test pages, tab "Text sizes", option A). **Done in Figma 13 Dec** (Components: Radio, Radio Group, Switch + Examples; versions saved before / after), contracts re-extracted (PR #27), changelog in PR #26.
**Figma:** "DS:77 Components" › pages Radio (`Radio` 85:611, `Radio Group` 85:792, Examples) and Switch (`Switch` 86:692, Examples).

## Amended 13 Dec — sizes
| Size | Text | Radio circle / dot | Switch track / thumb off → on |
|---|---|---|---|
| **Medium** (default) | body/sm 14/20 (description body/xs 12/16) | 16 / 6 | 32 × 20 / 10 → 16 |
| **Large** | body/md 16/24 (description body/sm 14/20) | 20 / 8 | 40 × 24 / 12 → 18 |

- Rows stay ≥ 44. No Small for now. Why and rejected option: see 015.

## What (6 Dec, sizes replaced by the table above)
### Radio (same family as Checkbox, 015)
- Circle = text line height − 4: Medium 20 (body/md 16/24), Small 16 (body/sm 14/20). Border 2, `border/input`; radius `radius/full`.
- **Selected = ring + dot:** the ring takes the tone colour, dot **8** (Medium) / **6** (Small).
- Tone Brand / Neutral; Error (danger ring `border/danger/default` + danger dot, always with a message); hover / press on the circle (border darker when off, tone-colour layer when on); focus ring round; one disabled look.
- Properties: Label, Show Label, Description, Show Description · Size · Tone · `Checked` (False / True) · `Error` · State · Disabled. 80 variants.
- **Radio Group:** legend, help text, error message, Vertical / Horizontal, up to 5 items. No Select All (exactly one choice).

### Switch
- **Material proportions, scaled to our text lines** (track height = text line height): Medium **40 × 24**, thumb 12 → 18 (body/md) · Small **32 × 20**, thumb 10 → 16 (body/sm).
- **Off (option C, like Carbon):** grey track at 3:1 (`background/neutral/bold`) + light thumb (`background/surface/raised`). **On:** tone solid track + on-solid thumb.
- **Check icon in the thumb when on:** `Show Icon`, on by default (Carbon and Material add it so the state doesn't rely on colour).
- **Label Position:** End (default, switch first, forms) / Start (label first, switch at the end of the row when the instance is set to Fill — settings lists).
- Tone Brand / Neutral; hover / press layer on the track; focus ring round the track; no error state (a switch acts immediately).
- Properties: Label, Show Label, Description, Show Description, Show Icon · Size · Tone · `Checked` · Label Position · State · Disabled. 80 variants.

### Foundations added
- `background/neutral/bold` = grey 50 / 40 (3:1 on every surface). Fills the gap in the neutral fill ladder (subtle 5 · default 10 · strong 20 · **bold 50** · solid 90). Also for slider / progress tracks, scrollbar thumbs, placeholders.

## Why
- Radio ring + dot: Material, Carbon, Fluent; Augustin's pick. Dot 8 keeps it light.
- Switch size: Material's character without its 32 px height; fits 16/24 and 14/20 text like the checkbox.
- Off = strong grey track: Carbon does this; the whole switch reaches 3:1, which matters on tonal surfaces (frame grey 5, panels). Light track (iOS) fades there; border-only (Material, Fluent) rejected by Augustin (not both border and fill).
- New fill token instead of a border token as a fill (not offered in Figma's fill picker), an icon token (wrong meaning) or a switch-only component token (more components will need it).

## Rejected
- Radio filled + white dot; dot 12; switch 52 × 32; switch border + fill together; border-only and light-fill tracks.
- Track fill from `border/input`, `icon/subtlest` or a component token `switch/track/off`.
