# Visual direction — inspirations (open, not decided)

Noted 9 Dec 2026. Nothing here changes a foundation. We come back to it later.

**Goal:** give DS:77 its own look, bolder than most systems, without losing accessibility. Material does this well (M3 Expressive). We take ideas, never copy.

## Inspirations

| Source | What to take |
|---|---|
| **illo.tv** (illo.tv) | Bold shapes, flat colour + gradients, big confident type, illustration style (e.g. Foodora), playful animated cursors. Agency feel. |
| **illo × Storytel** (illo.tv/storytel-visual-identity) | Big black shapes, slightly imperfect, "cut from paper". Simple enough that anyone can draw new ones. Stop-motion feel. **Every shape has 3 motion states: reveal, loop, evolve.** |
| **Material 3** | Expressive shapes and motion that stay accessible and systematic. |
| **Bauhaus** | Basic shapes (circle, square, triangle, half circle), primary colours, grid, form follows function. Also the "less official" poster style: quarters, arches, leaves, half rings. |
| **Constructivist posters** | Diagonals, huge type, red / black / cream, strong contrast, overlapping blocks. |
| *More to come* | |

## First read: where it can live

Two registers (like Carbon "productive vs expressive"):

- **Product** — components, forms, data. Calm, readable, AAA. Personality only in small touches: shape, motion, one bold colour.
- **Expressive** — the DS identity and big moments: Figma Cover, docs site, empty states, onboarding, splash, marketing pages. Here the bold shapes, gradients, big type and playful motion can go far.

**Exception: waiting moments inside the product** (added 9 Dec). The user does nothing, so the expressive style can show up without getting in the way:

| Moment | Idea |
|---|---|
| **Loading** (spinner, skeleton, full-page loader) | Shapes that loop instead of a plain spinner. |
| **Refresh** (pull-to-refresh, reload) | A shape that grows with the pull, loops while loading, changes when done. |
| **AI motion** (thinking, generating, streaming) | Its own shape + motion signature, so AI states are recognisable everywhere. |

Storytel's 3 states fit these directly: **reveal** = start, **loop** = waiting, **evolve** = done or error. One model for all three.

## Parked work (9 Dec) — Work page "⏸ 026", live page https://claude.ai/artifact/HT2hB9RgBnrDWCkk7pn5Q2

- **Product spinner = the normal arc for now.** The expressive shape loader comes later, after the whole visual direction. Animate the spinner with the motion tokens later too.
- **Shape set:** circle, half, quarter, half ring (stroke), ring, square, triangle, arch, leaf — all cut from a circle, a square or a triangle. Corners that can round are bound to radius tokens (Sharp = `radius/none`, Rounded = a radius token, ideally the same ones the shape presets drive); full curves never change. Augustin: "super nice".
- **Loaders:** Quarters (fill clockwise then empty), Sweep (quarter round a ring), Tick (half + quarter turn 90° per beat), Trio (circle / square / triangle hop), Orbit (three shapes chase). Loading reads from a direction, a beat and progress. A pure shape **morph** did not read as loading (rejected as a loader).
- **Small sizes:** Quarters and Sweep hold at 16; Trio and Orbit blur below 24.
- **Colour:** our palette is even in chroma, so it has no poster brights (red 40 #e16e60, amber 30 #cea633). A bright set would be decoration only. Foundation change: to propose later, not decided.

## Ideas to test

1. **Shape library** — see parked work above. Used for illustrations, empty states, avatar fallbacks, loaders, refresh, AI states, Cover. Own shapes, not M3's.
2. **Expressive colour** — bright flat fills and gradients as a separate set, for decoration only. Never carries text unless checked. Links to the open decision "bright fills (Tag / Badge)".
3. **Display type** — GT Flexa already gives the bold voice. Test very large display, tight leading, diagonal / rotated type in expressive layouts only.
4. **Motion** — reveal / loop / evolve as the model for loaders, refresh, AI and illustrations. A "stop-motion" feel (stepped easing) for expressive moments only. Shape morph on selection is already on the "later" list.
5. **Cursor** — custom animated cursor on the docs site only, never in product.
6. **Composition** — diagonal grids and overlapping blocks for covers and big headers.
7. **Font: LL Circular** (Lineto, lineto.com/typefaces/circular) — the font illo uses (added 9 Dec). Geometric, round, friendly: it matches the Bauhaus shapes. 8 weights Thin → ExtraBlack + italics; a Circular Mono exists. Paid licence (like GT Flexa); free trial available.
   - Open: where it goes. (a) Display font in place of GT Flexa, (b) text font in place of Geist, (c) both + Circular Mono for code, (d) only in the DS identity (Cover, docs site). Fonts sit in the Brand layer, so a brand can swap without touching the type scale.
   - To check before deciding: licences (desktop / web / app) and cost; legibility in small UI text (`I l 1`, `0 O`, `rn m`); tabular figures for `numeral`; variable font or not.
   - Foundation change (decision 006): to propose later, not decided.

## Accessibility guardrails

- Decoration is hidden from screen readers.
- Text on gradient or busy shapes: contrast checked at the worst point, or not allowed.
- Motion off with reduced motion; no motion from interaction that can't be turned off (2.3.3 AAA).
- Stop-motion flicker: never more than 3 flashes per second (2.3.1 / 2.3.2).
- Custom cursor keeps the system cursor's size and hotspot; always readable.
- **Loaders, refresh, AI states:**
  - The state is also given in text for screen readers (`role="status"` / `progressbar`, `aria-busy`): "Loading", "Generating", "Done".
  - Reduced motion: a still shape or a slow fade, never nothing. The user must still see that something is happening.
  - Graphic parts (shape, track) at least 3:1 against the background (1.4.11).
  - Motion that lasts more than 5 s next to other content can be paused or stops (2.2.2).

## Where to start (when we come back)

The **Figma Cover** utility component: low risk, visible, a good test of shapes + colour + type together. Then the expressive **loader** (the product Spinner already exists as an arc).
