# 082 — Control heights reviewed

**25 Dec 2026, decided by Augustin** (his idea: 56 and 96 go in the existing scale, reviewed, not in a scale of their own). Amends 007.

| Name | xs | sm | md | lg | xl | 2xl | 3xl | 4xl |
|---|---|---|---|---|---|---|---|---|
| Height | 24 | 32 | 40 | 48 | **56** | 64 | 80 | **96** |

- **New:** 56 and 96, for the Floating Button and the Bottom Bar. New base size `size/56`.
- **New names, same heights:** 2xs → xs · xl → 2xl · 2xl → 3xl. So 24 is Extra Small, like in the components.
- **Components follow:** 64 is 2X Large (Button, Icon Button, Toggle Button, Icon Toggle Button, Split Button, Button Part, Icon Tile, Avatar); the 80 Avatar is 3X Large. Same drawings. Spinner, Progress Circle, Icon, Section Header and text parts have their own scales and don't change.
- **Exception, written in its contract:** the Floating Button names its three sizes Small 56, Medium 80, Large 96.
- Done now because nobody uses the Components library yet.

## Rejected
- `size/floating` (56, 80, 96) on its own: a second scale for one component.
