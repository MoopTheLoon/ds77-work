# 092 — Loading light

**26 Dec 2026, decided by Augustin** (11:25, "light for both"; 11:34, Reasoning). Closes "no shimmer yet" of 031. Uses 010, 068, 084.

One light for everything that loads.

## What it is
- **Skeleton:** a soft band crosses all the shapes of a group together, from left to right. The band is the Skeleton grey laid twice, 60 % of the group wide.
- **"Thinking…" (AI Message, Running):** the same light on the word. No Spinner next to it.
- **Reasoning, first line while it works** ("Comparing both components…"): the same light, no icon, no Spinner, no time. Closed or open. At the end, the check icon and "Thought in 3 steps" come. New option **Show Icon**, on by default.
- **Steps inside Reasoning:** the running step keeps its Spinner, no light: the icons line up.
- `duration/loop/md` (2 seconds), `linear`. No new token.
- **Motion off:** nothing moves.

## Why
- One light per group is calmer than one per shape.
- The word already moves, a Spinner next to it is a second movement.
- The word rests in `text/subtlest` (was `text/subtle`), or the light can't be seen. 6.5:1 on light (AA), 8.1:1 on dark (AAA), on the page.

## How it was agreed
- "Light for both" was read as light **without** the Spinner on "Thinking…" (the recommended option), told at once.
- Reasoning was forgotten at first. Augustin asked, saw it on the test page, and said yes ("ok perfect").

## In Figma
- Skeleton doesn't move. Page Skeleton, "Examples · Loading Light" (`679:1734`): the light halfway, light and dark.
- AI Message, Running: Spinner removed, `text/subtlest`; its Reasoning line has Show Icon off.
- Reasoning: Show Icon; example "While It Works", light and dark (`681:1730`, `681:1740`).

## Rejected
- **Pulse** (everything fades in and out): the shapes almost disappear at the lowest point.
- **Still**, like before.
- **Light and Spinner** on "Thinking…". **Spinner only**, like before.

## Sources
- WCAG 2.2.2: a loading animation can be essential when nothing else can be done and stillness looks frozen (https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide). Next to other content it is not certain, so the light stops as soon as the content is there.
- eBay Playbook: light from left to right, 833 ms then a pause of 667 ms (https://playbook.ebay.com/design-system/components/loading-skeleton/?tab=motion).
- AI Elements: light on words, 2 seconds, linear (https://elements.ai-sdk.dev/components/shimmer).
