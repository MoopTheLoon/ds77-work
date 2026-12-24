# 027 — Avatar, Avatar Item, Avatar Group

**Approved:** 13 Dec 2026 by Augustin (Work ✅ 034 · Avatar, sections 1–12b; Work 038 for the text rule). Components page: "Avatar".
**Amended:** 24 Dec 2026 (Augustin, 075) — **a Tooltip with the name on every avatar**, not only in a group; not when the name is written next to it. One letter at 24 only, as before.
**Amended:** 20 Dec 2026 (Augustin, Work ✅ 084 P1, decision 046) — **presence:** Avatar `Show Presence` = a Status Dot (8, Show Cut, Tone mode; Success by default) bottom-right, centre on the picture edge at 45°; the same 8 at every size. Built on all 720 variants. PR #66.
**Amended:** 19 Dec 2026 (Augustin, Work ✅ 075 B: "option B for both") — **a Badge on an avatar sits on the picture's edge at 45°**: centre on the circle, top-right for counts and dots; bottom-right for presence (built 20 Dec, 046). Same rule at every size (Badge anchor rule, 028). PR #59.
**Amended:** 18 Dec 2026 (Augustin, Work ✅ 073, 024 amended) — **accent colours only**: `Colour` = Grey (was Neutral, now on `…/accent/grey/…`), Brand (new, `…/accent/brand/…`, Initials and Icon) and the 12 hues. Photo and Counter keep Grey only. PR #58 (code value `neutral` → `grey`).
**Amended:** 17 Dec 2026 (Augustin, after looking at Meta's Astryx: "yes") — **Avatar Group: each avatar shows a Tooltip with the person's name on hover and keyboard focus**, on top of our hover / focus states (kept). The Counter's tooltip lists the hidden names (or "5 more"). Built 19 Dec.
**Amended:** 17 Dec 2026 (Work ✅ 056 C3, Augustin: "C3 is good") — hover / press = **one state layer on the whole box, tinted with the avatar's own text colour**; photos get a scrim (`opacity/state/on-image/*`, published 17 Dec); the activity ring sits above the layer. The box stays (never painted except by this layer).
**Amended:** 16 Dec 2026 (Work ✅ 053 C2 + C3, decision 030) — the cut takes the colour of the surface the avatar sits on: `surface/background/default` (Surface collection) instead of `background/surface/default` (the page). In code the cut is a real hole (mask).
**Amended:** 13 Dec 2026 (Work 034 §13–17, Augustin: "go for I") — group spacing proportional to the size on the spacing scale; the cut is a ring around the picture, not the whole band. Photo shows a generated placeholder portrait.
**Amended:** 13 Dec 2026 (Work 034 §18, Augustin: "go for that color", "keep small, medium and large") — activity ring on `border/discovery/default` (violet stays for focus); Avatar Group in Small / Medium / Large only.

## What
- **Avatar = one box.** Box = control size (Extra Small 24 · Small 32 · Medium 40 · Large 48 · Extra Large 64 · 2X Large 80, `size/control/*`). The picture sits 4 px inside (`space/inset/xs`). The box never changes: ring on or off, clickable or not, the avatar takes the same place, so names line up.
- **Content:** Photo → Initials → Icon (person). Never empty. Initials: 2 letters, 1 at Extra Small. **Counter** ("+5") for groups. Photo = image fill on the Picture layer (Figma shows a generated portrait of a fictional person).
- **Colour:** accents only (024: `background/accent/<hue>/default` + `text/accent/<hue>/strong`): Grey, Brand and 12 hues. No meaning, never status. Picking the colour from the name in code is parked.
- **Activity ring (`Show Ring`):** 2 px **`border/discovery/default`** (magenta 60 light / 40 dark) on the box edge (inside the 4 px band, 2 px from the picture) at every size. Means "something is going on / something new to look at". Also said in the accessible name. No pulse for now.
- **Badge on an avatar (19 Dec, Work 075 B):** the badge centre sits on the picture's edge at 45°, top-right for counts and dots. In code: `offset = size / 2 − (size − 8) / 2 × 0.707` from the top and right, badge centred on that point; the cut is a mask.
- **Presence (20 Dec, 046):** `Show Presence` = Status Dot 8 with a 2 px cut, bottom-right on the same 45° point; colour from its Tone mode (online Success, away Warning, busy Danger, offline Neutral); the status is also in the accessible name ("Ada Lovelace, online").
- **States (only when clickable, 17 Dec, Work 056 C3):** Hovered / Pressed = **one `.State Layer` on the whole box** (picture + band), above the picture and **below the ring**, in the avatar's own text colour: `text/accent/<hue>/strong` for initials and icons, `text/default` for counters; `opacity/state/hovered` / `pressed` (8 / 16 %). **Photos:** `background/scrim` at `opacity/state/on-image/hovered` / `pressed` (16 / 24 %). Focused = hover + focus ring (violet), 2 px, 2 px outside the box. Focused + ring = magenta line + violet line, 2 px apart (Work 034 §14, §18). Layer order: Cut, Picture, .State Layer, Ring, .Focus Ring.
- **Avatar Item:** Avatar (exposed) + Label + optional Description, Position Right / Below, Size Medium / Large. Label + description rule (038). **Avatar → text = 8 (Medium) / 12 (Large), measured from the avatar box** (option A): the ring always keeps that distance; without a ring the picture sits 12 / 16 from the text.
- **Avatar Group:** Items slot (preferred Avatar) + Size **Small / Medium / Large only** (the sizes of the controls a group sits next to). Overlap only, first avatar on top; **in code the hovered or focused avatar comes to the front**; **each avatar has a Tooltip with the name (hover and focus, 17 Dec)**. Spacing = option I:

  | | Small | Medium | Large |
  |---|---|---|---|
  | Picture | 24 | 32 | 40 |
  | Pictures overlap | 4 | 4 | 8 |
  | Cut (surface-coloured ring around the picture) | 2 | 2 | 2 |
  | Slot spacing (= −(8 + overlap)) | −12 | −12 | −16 |

  Every avatar in a group has `Show Cut` on (`surface/background/default`, 030: the colour of the surface it sits on; the Cut layer is 2 px up to Large, 4 px at Extra Large / 2X Large for single use). In code the cut is a real hole (mask). Last item = Counter.
- **Sizes for text:** Medium item → Medium avatar (40), Large item → Large avatar (48); any avatar size can be set on the exposed instance.

## Why
- One box: a clickable avatar inside a button (approach 1, like Fluent) made clickable and plain avatars sit differently; one box keeps them in the same place (Work 034 §10–11). Kept in 056 (K): it is the room for the ring; dropping it (D) would push ring and focus onto neighbours and change every size.
- Ring on the box edge: turning it on changes nothing in the layout (§8).
- Ring in discovery, not brand: the brand violet is also the focus colour, so "focused + ring" read as one thick ring at small sizes. Discovery is an existing role whose meaning fits ("new / something to look at"), so no new token. Green (success) would read as a status ("online").
- Hover C3 (17 Dec): a layer in the avatar's own colour reads as the avatar reacting; one layer keeps Figma and code simple; follows the state-layer rule, so no new token. The ring above the layer stays crisp.
- Tooltip in groups (17 Dec): a small overlapped picture doesn't say who it is; the name on hover / focus does. Hover and focus states stay: keyboard users need to see where they are.
- Distance from the box (A over B): with B the ring comes 4 px from the text at Medium, which looks cramped, most in dark (§12 / §12b).
- Accents only (18 Dec): one list of colours with no meaning; Grey and Brand on the same ladder as the hues, so every avatar colour has the same weight.
- Badge on the circle (19 Dec): on the box corner the dot floats away from the round picture, worst at big sizes (Work 075 A).
- Presence one size (20 Dec): the same dot as every other status mark (046).
- Overlap with a cut: same as most systems; keeps avatars readable on any photo (§7). The cut follows the surface (030), so it never shows as a ring on cards or menus.
- Group spacing I: cut and overlap that grow with the size, on scale values (§16–17).
- Group sizes S / M / L: above 48, one person is the subject: show Avatar Items.
- Avatar Item as its own component: keeps Avatar small (no label variants on 720 variants).

## Rejected (for now)
- Notification ring + focus ring as two rings of the same kind; focus taking the ring's place (F1); notification as a dot (F2) → Badge on Avatar.
- Avatar inside an Icon Button (approach 1).
- Solid accent fills. Spaced group (G2).
- Measuring the text distance from the picture (B).
- Group spacing A, B, C, D, E, F off the grid, G, H, J (Work 034 §15–17).
- Ring colours brand (same as focus), green (status), teal / pink (no meaning, would need a new token), grey (too quiet) (§18).
- Avatar Group at Extra Small (counter unreadable), Extra Large, 2X Large.
- Cut in the page colour on every surface (C1, 16 Dec).
- Hover (Work 056, 17 Dec): grey layer on the box (old), A lift + shadow, B scrim on the picture only, C1 picture layer + band layer (two layers), C2 picture only; dropping the box (D).
- Group avatars without hover (Astryx): keyboard focus must show (17 Dec).
- Badge on the box corner (075 A) or inside the box touching its edge (075 C: a count covers small avatars).
- Presence dot that grows with the avatar (Work 084 P2 / P3).

## Later
- Pulse on the ring (reduced motion aware). Colour from the name (hash → hue).
- Clickable Avatar Item states (whole item as one target).
- Initials at Extra Large / 2X Large use `title/lg` (20): heading styles use GT Flexa, which Claude's Figma connection can't load — revisit with the font decision.
- At Extra Small, ring (magenta) + focus (violet) are still a little close; fine since that size is mostly used alone.

**Amended 24 Dec 2026 (072):** on photos the state layer is `text/default` at 16 / 32 % (was the scrim at 16 / 24 %).
