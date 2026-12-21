# 030 — Surface collection

**Approved:** 16 Dec 2026 by Augustin (Work "✅ 053", "C2 for Figma and C3 in code"). Built and published the same night.

## What
- **One collection `Surface` in Foundations, 5 modes:** Default (the page) · Raised · Overlay · Recessed · Frame.
- **One token `surface/background/default`** = the colour of the surface something sits on:

| Mode | Points to |
|---|---|
| Default | `background/surface/default` |
| Raised | `background/surface/raised` |
| Overlay | `background/surface/overlay` |
| Recessed | `background/surface/recessed` |
| Frame | `background/frame` |

- **Containers set the mode; what's inside reads the token.** Menu and Rich Tooltip set Overlay (16 Dec). Card, Dialog, panes will set theirs when built.
- **First users: the cuts.** Badge and Avatar `Show Cut` (the 2 px ring that separates a badge from an icon, or avatars in a group) use `surface/background/default`, so the ring matches the card, menu or frame instead of showing as a page-coloured ring.
- **Code (C3):** the cut is a real hole — the host (icon, avatar) is masked with a 2 px gap — so it is exact on any surface, photo or gradient. `data-surface="raised"` etc. sets `--ds77-surface-background-default` for anything that still needs the colour. The Default set is redeclared on every `[data-theme]`, so it follows light / dark (same limit as Tone: a `data-theme` inside a `data-surface` element goes back to Default).

## Why
- Figma can't cut a hole in a parent, and a fixed page colour is wrong on every other surface (visible ring in dark mode, Work 053).
- Same pattern as Tone (029): a mode on the container, one token in the child. No variant per surface on every component.
- In code a mask is exact everywhere; the colour token is the fallback and the Figma truth.

## Rejected
- C1: cut = page colour (today). Wrong on cards, menus, recessed panels, the frame.
- A `Surface` variant on Badge and Avatar (×5 variants, and people must pick it by hand).
- Badge S2 (20 / 10 from Large controls): kept one size (S1, 16 / 8) for now, parked.

## Consequences
- 027 and 028 amended (cut colour). 004 unchanged (the surfaces themselves don't change).
- Every new container component sets its Surface mode (Card = Raised, Dialog = Overlay…), written in its contract.
