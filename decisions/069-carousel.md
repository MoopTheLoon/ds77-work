# 069 — Carousel

**24 Dec 2026, approved by Augustin.** Options were on the test page. Built in Figma the same day, page "Carousel".

**Amended 25 Dec (086):** arrows on pictures = Floating Button Extra Small 40, inside, 8 from the edges, centred on the picture.

## Decided
- **A row of cards or pictures that scrolls**, each card snaps to the start. The last one on screen is cut on purpose: it says there is more.
- **Two places for the arrows (both kept):**
  - **Title Row** (default): two small Outline arrows beside the title, disabled at the ends. Nothing covers the pictures.
  - **On Pictures:** round arrows on the edges, hidden at the ends, dots below. For a row of pictures, or when there is no title row.
- An arrow moves by the number of whole cards on screen. Swipe works too.
- Never moves by itself, never loops.

## Parked
- C, a position line below (our track, like Progress Bar and Slider) with "1–3 of 8".

Sources: WAI-ARIA APG carousel pattern; backlog 19 Dec (snap to start).
