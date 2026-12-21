# 033 — Card (+ Image, Selectable Card)

**Approved:** 17 Dec 2026 by Augustin (Work ✅ 064: "cards are perfect"; Selectable Card indicator **A**, 064 §9b). **Built 17 Dec**: Components › Image (Data and Identity), Card (Containers and Overlays, Examples = the recipes), Selectable Card + Selectable Card Group (Inputs and Selection). Contracts `components/image`, `card`, `selectable-card`, `selectable-card-group`.

## What
- **Card = a shell** (Sh2): surface + radius `lg` + padding + **Surface = Raised** (030). Parts: optional **Media** (`Show Media`, edge to edge on top, top corners = card radius) + one free **Content** slot (gap 12, `space/gap/sm`). No size variant: width comes from the grid.
- **Surface (S1):** `background/surface/raised` + `elevation/raised`, no border (004).
- **Padding:** 16 (`space/container/padding`, density: 16 comfortable / 12 compact, 009). Inner radius = lg − padding, rounded up to xs.
- **What goes inside:** only existing components and text styles — Image, Icon Tile, Avatar / Avatar Item / Avatar Group, meta (body/xs subtle), title (body/md strong), description (body/sm subtle, max lines), Tag / Status Tag / Badge, Button / Icon Button ("more" top right), Link, Divider, Switch / Checkbox / Radio. Missing, to build: **Stat** (label + number + trend), **Progress Bar**, **List**.
- **Image:** `Ratio` 16:9 (default) · 3:2 · 4:3 · 1:1 · 4:5 · Auto; picture cropped to fill (cover, centred); alt text required or marked decorative; loading look = `background/neutral/subtle` + image icon. In a card: Edge (top), Inset (inside the padding) or Side (1:1, row card).
- **Clickable Card** (064 §3): goes somewhere or opens something (link or button). Whole card is the target. Hover = state layer 8 % on the whole card, Focused = hover + ring 4 px outside (radius lg + 4). No selected state. Nothing else clickable inside.
- **Selectable Card** (064 §9 / §9b): a choice in a form, always inside a **Selectable Card Group** (legend, help / error text, Options slot).
  - Single (default): round indicator (radio), radio group keyboard (one Tab stop, arrows move and select, Space selects). Multiple: square indicator (checkbox), each card a Tab stop, Space toggles.
  - **Indicator always visible (A)**, top right, empty when not selected.
  - Selected = `background/selected` tint + 2 px `border/selected` + title `text/selected` + indicator on (014).
  - States: Rest · Hovered · Pressed (state layer 8 / 16 %, in `text/selected` when selected) · Focused (hover + ring) · Disabled (disabled look, selected or not).
  - Whole card is the target; nothing else clickable inside.
- **How it ships:** Figma = Card, Image, Selectable Card (+ Group) components; the examples (project, article, stat, setting, person, pricing, call to action) = an Examples frame on the Card page built from instances, copied and edited, never components. Repeated ones may become Patterns later. Code = `<Card media={<Image/>}>…</Card>`; the examples become docs recipes; the contract lists them for agents.
- **Skeleton (031 rule):** Skeleton blocks in the Content slot; Image has its loading look. No Card skeleton component.

## Why
- One shell + free content: cards differ in every product; fixed Header / Body / Footer parts (Sh3) break on most real cards.
- Media as its own slot: the only part that must ignore the padding and follow the card's corners.
- Examples as frames, not components: components would need a prop per block and drift from the shell.
- Clickable and Selectable apart (like Meta's Astryx): one opens, the other is a form choice with group keyboard rules.
- Indicator always (A): says "pick one / pick several" before anything is chosen, and that the cards are choosable at all.

## Rejected
- Sh1 (media only inside the padding), Sh3 (fixed parts). Example cards as components.
- Selectable: B (check only once selected, Astryx-like), L3 (no tint).

## Found while building (17 Dec)
- **Dark mode: raised = frame (both grey 90).** A raised card placed on the app frame only shows by its shadow, which is weak in dark (Selectable Card examples on the frame). On the page surface (94) it reads fine. Options to decide: cards only on page surfaces (rule), or a lighter raised in dark (foundation, 004).
