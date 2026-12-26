# 046 — Status Dot (+ Avatar presence)

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 084: one size only; presence P1). **Built 20 Dec** (Components › Feedback and Status › Status Dot, set `441:14`; Avatar `Show Presence`), contract `components/status-dot/` (PR #66).

## What
- A small dot in a status colour that says a state (online, away, running, failed). **One size: 8**, everywhere — the same dot as the Tag dot (028) and the Badge dot.
- Colour from the **Tone mode** (`tone/background/solid`), like every status component (029).
- **Always with words:** a label (body/sm, 8 after the dot) or, when the column already says it, a Tooltip + hidden text. Never colour alone (WCAG 1.4.1).
- **Pulse** (live states only, e.g. recording): a 16 halo in the dot's colour at 24 % (`opacity/halo`, amended 26 Dec, 090) that breathes (`duration/loop/md`); static with reduced motion.
- **Show Cut:** 2 px ring in `surface/background/default` when it sits on an Avatar or icon (030).

## Avatar presence (P1)
- Avatar `Show Presence` = a Status Dot (8, cut), bottom-right, centre on the picture edge at 45° (same anchor rule as the Badge, 028). The same 8 at every Avatar size. The Badge stays top-right.

## Why
- One dot size keeps every status mark the same (a dot that scales with text reads as a different thing).
- Rejected: a dot that grows with text size (D2) — more sizes, no gain.
