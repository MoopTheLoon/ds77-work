# 019 — Menu

**Approved:** 9 Dec 2026 by Augustin. Work page: "✅ 027 · Menu". Components page: "Menu".
**Amended:** 14 Dec 2026 (Work ✅ 046 C, Augustin) — **icon boxes are squares; the End Box is one box built like the dropdown button.** Start Box: at least 24 / 32 / 40, no padding, content centred. End Box: at least square, hugs, padding 4 / 8 / 8 (icon inset rounded down to a token), gap 4; the check keeps its space when not selected, so shortcuts line up. Shortcuts stay plain text. No raw number left in Menu Item (Large padding was 10).
**Amended:** 13 Dec 2026 (Select, Work 033) — **a surface attached to a control takes the control's radius:** Menu `lg` → **`md`**, Menu Item `md` → **`sm`** (nested: md − 4). All menus use md. Menu Item gets **Start Box / End Box** so a Select's check sits under its chevron. A select's menu is at least as wide as its field (288 max does not apply).
**Amended:** 13 Dec 2026 (Work 033 §6 / §6b, Augustin: "keep A") — **section heading stays at the text inset (8 / 12 / 12), whatever the items hold.**
**Amended:** 13 Dec 2026 (Work 033 §6c) — **one End Box holds the shortcut and the check**, right-aligned; `Show End` removed.

## What
- **Structure:** `Menu` › `Menu Section` › `Menu Item`, built with slots (Menu `Sections` slot, preferred Menu Section; Section `Items` slot, preferred Menu Item). No "Show Item 4" booleans.
- **Look A (classic):** one surface (`background/surface/overlay`, radius `md`, padding 4, shadow `elevation/overlay`), width 240 by default (160–288; a select's menu = at least the field width).
- **Sizes = controls:** Small 32 · Medium 40 (default) · Large 48. **A menu takes the size of what opens it.** Touch: Large (≥ 44).

  | | Small | Medium | Large |
  |---|---|---|---|
  | Text | body/sm 14/20 | body/sm 14/20 | body/md 16/24 |
  | Icon | 16 | 16 | 20 |
  | Text inset (no start icon) | 8 | 12 | 12 |
  | Start Box (square, icon centred) | 24 | 32 | 40 |
  | End Box minimum (square) | 24 | 32 | 40 |
  | End Box padding (icon inset rounded down) | 4 | 8 | 8 |
  | Shortcut ↔ check | 4 | 4 | 4 |
  | Check → item end | 4 | 8 | 8 |
  | Heading row (item − 8) | 24 (`control/2xs`) | 32 (`control/sm`) | 40 (`control/md`) |
  | Heading inset (= text inset, always) | 8 | 12 | 12 |
  | Heading text | 12/16 | 12/16 | 14/20 |

- **Menu Item:** `Start Box` (`Start` slot inside: icon by default; hidden with `Show Start`) · Label (one line, truncated) · optional Description (body/xs) · `End Box` (always there: `End` slot for the shortcut — plain text `text/subtle` — then the check). States Rest / Hovered / Pressed / Focused; `Selected`, `Danger`, `Disabled`. Radius **sm**, state layer and focus ring too. Focus ring inside the item. Height = control size minimum, grows with a description.
- **Icon boxes (14 Dec, option C):** every icon sits in a square box the size of the in-field button (24 / 32 / 40), centred, no padding. A box that holds more than an icon (End Box: shortcut + check) follows the dropdown button rule: at least square, hugs, padding = icon inset rounded down to a token. **Text never borrows its edge space from a box that can disappear**: the End Box never disappears and the check keeps its space.
- **Menu Section:** `Show Heading` + `Heading` (row = one control size down, `text/subtle`, inset = item text inset, never changes), `Show Divider` (above the section), `Items` slot. One single choice per section; for screen readers the section is a group named by its heading.
- **Names:** Menu Item and Menu Section have no leading dot: people put them in slots, so they must be published.

## Why
- Classic look: what web and desktop users meet every day (macOS, Windows, Figma, Notion, Atlassian, Carbon).
- Sizes like controls and menu = trigger size: Carbon.
- Same radius for field and menu: Material uses one shape for text fields and menus.
- Square boxes: no number to set, the icon lands where the field's and the inset button's icons land.
- End Box like the dropdown button: one rule for every box that holds more than an icon; nothing disappears, shortcuts line up (Work 046).
- Shortcuts as plain text: macOS, Material and most menus; the Keyboard Key part is for fields and tooltips.
- Fixed heading inset: a menu can mix sections with and without icons.
- Heading row one control size down: same logic as Icon Button Narrow.
- Slots: Atlassian menus are sections with optional headings.

## Rejected (for now)
- **B · groups** (each section its own surface, 4 px gap): kept as a future `Style` option.
- **Submenus:** hidden options, fragile with a mouse, no hover on touch, hard for keyboard and motor impairments.
- Heading styles B, D. Heading row item − 4. Heading inset that follows the items.
- Fields at `lg`. Box as slot content. `Start Icon` variant on Menu Item.
- Fixed End Box for the check only + `Show End`. End container that shrinks to nothing.
- End Box padding 4 / 8 / 10 (raw 10); check in its own square box (shortcut ↔ check 12 / 16 / 18); check box only when selected (shortcut touched the item edge) — Work 046 A / B.

## Later
- Select ✅. Combobox, multiple choice (checkbox in the Start slot) built on Menu.
- Menu Item Start: a part with a Type like the fields (no free slot)? When Menu is next touched.
- Heading text should be `label/sm` (12 semibold); it is `body/xs` for now (check `label/sm` is published).
