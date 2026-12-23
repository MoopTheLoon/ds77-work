# DS:77 — components and foundations status (21 Dec 2026)

Where each part stands. Order of work: `roadmap.md`. Everything kept for later: `backlog.md`.

✅ done in Figma (Components file) · 🟡 decided / started · ⬜ not started · ⏸ parked · ⏳ open in Work · V2 = after the first release · ✖ not doing
Every ✅ component has a contract in the repo (`components/<name>/`, decision 026). Numbers = decisions; R1–R15 = real-screen gaps (`backlog.md`).

## Actions
| Component | Status | Notes |
|---|---|---|
| Button (Solid · Default · Outline · Subtle) | ✅ | 012 · ⏸ Elevated (review 8) · no Extra Small · ⏸ icons at both ends, buttons on tinted bands (R10, R11) |
| Button Part · Button Group · Split Button | ✅ | 025 / 021 / 020 · ⏸ Button Group keyboard |
| Icon Button | ✅ | 013 · Subtle On Solid · badge anchor (075) · ⏳ icon size (Work 100) · ⏸ labelled (R6) |
| Toggle Button · Icon Toggle Button | ✅ | 014 · ⏸ completion control (R5) |
| Link | ✅ | 022 |
| Segmented Control | ✅ | 047 · sliding pill (code) · no hover on selected (PR #71) |
| More Menu (pattern) · Toolbar | ✅ | 045 · Floating option · overflow in code |
| Context Menu | ✅ | 050 (code only) |

## Inputs and selection
| Component | Status | Notes |
|---|---|---|
| Checkbox · Radio · Switch (+ groups) | ✅ | 015 / 016 · group legend = Field Label |
| Chip | ✅ | 028 · ⏸ review 7 · ⏸ scrolling row (R12) |
| Text Field · Password · Search · Text Area · Phone Field | ✅ | 017 · on Field Label (PR #68) · rename to Input (⏳ 101) · ⏸ review 6, 12 |
| Field Label · Input Group | ✅ | 049 · Field Label State Default / Disabled · model ⏳ 101 |
| Code Field | ✅ | 023 · on Field Label · → Code Input |
| Menu · Select | ✅ | 019 · Select on Field Label · review 4 decided · ⏸ review 9 |
| Selectable Card + Group | ✅ | 033 |
| Slider | ✅ | 051 |
| Combobox · Date Input · Calendar · Date Picker · Number Input · File Upload | ✅ | File Upload 23 Dec (066) · Calendar: Ritual history (21 Dec) |
| Power Search | V2 | |

## Feedback and status
| Component | Status | Notes |
|---|---|---|
| Badge | ✅ | 028 · anchor rule (075) |
| Status Dot | ✅ | 046 · Tone mode · + Avatar presence |
| Banner | ✅ | 039 · G0, T2 |
| Empty State · Toast · Spinner · Skeleton | ✅ | 037 / 038 / 018 / 031 |
| Tooltip · Rich Tooltip | ✅ | 4 from the trigger, never cut, touch rule |
| Progress Bar · Meter · Progress Circle | ✅ | 036 · tracks D (052) · ⏸ value inside the ring ≥ 12 px (R4) |
| Expressive loader (shapes) | ⏸ | Work ⏳ 026 |

## Navigation
| Component | Status | Notes |
|---|---|---|
| Tabs · Breadcrumbs | ✅ | 032 / 031 · ✅ overflow 048 |
| Pagination · Stepper | ✅ | 043 / 044 · Compact = Segmented Bar (S4) · ⏳ step error (Work 099) |
| Nav Item · Side Navigation · Rail | 🟡 | decided (091 N1 + groups, 092 R1), build with Layouts |
| Page Header · Top Bar | 🟡 | decided (094), build with Layouts · real case: Ritual (21 Dec) |
| Bottom Bar | 🟡 | decided (093 B9), build with Layouts · real cases: Flick, Ritual (21 Dec) |
| Site header · footer (marketing) | ⬜ | Layouts extras · moop.studio (21 Dec) |
| Navigation tabs · Outline | ⬜ | Layouts extras |
| Command Palette | ⏸ | V1 if time |

## Containers and overlays
| Component | Status | Notes |
|---|---|---|
| Card · Divider | ✅ | 033 / 031 · ⏸ flat + border option (Astryx) · ⏸ media item without a shell (R13) |
| Panel Header · Dialog | ✅ | 035 / 034 |
| Side Panel | ✅ | 040 · overlay only |
| Bottom Sheet | ✅ | 041 · Floating option |
| Collapsible · Accordion | ✅ | 042 · 3 looks, chevron End / Start, Size Medium / Large · hover + F3 spacing (Work ✅ 098, ✅ 103, PR #74) |
| Popover | ✅ | 053 · built 21 Dec (PR #75) · phones: Bottom Sheet? (with Date Picker) |
| Hover Card | ✅ | 067 · 23 Dec |
| Overlay | 🟡 | V1, Layouts (edge in dark: Work ⏳ 097) |
| Docked panel · Resize Handle | 🟡 | decided (095 D2 + D3), build with Layouts |
| Carousel (snap to start) · Lightbox | ⬜ | Next |
| List · List Item · Item row · Section Header · Article Row · Metadata List | ⬜ | List / List Item = Essential 5; the rest Next · real cases: Flick, Ritual (21 Dec) |
| Scrollable Area (code) | ⬜ | Layouts |

## Data and identity
| Component | Status | Notes |
|---|---|---|
| Avatar · Avatar Item · Avatar Group | ✅ | 027 · group tooltips · badge on the circle (075) · presence = Status Dot (046) · ⏸ colour from the name, pulse |
| Icon · Icon Tile · Image · Tag · Status Tag | ✅ | statuses: one common source (Essential 4) · ⏸ image stack (R7), source icon (R8), image ratios (R15) |
| Table / Data Table | ⬜ | Essential 6 |
| Stat | ⬜ | maybe a code-only pattern · real cases: all three (21 Dec) |
| Blockquote · Citation · Code · Code Block · Markdown / Rich Text View | ⬜ | Next |
| Timestamp (relative time, code) | 🟡 | code only |
| Rich Text Editor · Chat | V2 | |

## Foundations collections
| Collection | Status |
|---|---|
| Color · Base · Breakpoint · Density | ✅ · grey + brand accents 18 Dec · ⏸ tinted section surface (R3) |
| Tone · Surface | ✅ |
| Type | ✅ · ⏸ eyebrow / overline (R1), headline emphasis (R2) |

## Shared parts, code-only, recipes, utilities
- Shared: `.Help Text`, `.Inset Icon Button` (⏸ logic), `.Field Start` / `.Field End` (→ `.Input Start` / `.Input End` with the rename), `.Keyboard Key`, `Flag` (⏸ library), `Requirement`, `.Strength Meter` (✅ on `.Segmented Bar`, 19 Dec), `.Bar`, `Field Label`.
- Code-only: Text · Heading · Section · Text List · Visually Hidden ✅ (`packages/react`, with Link, Inline Code, Keyboard Key, Blockquote; 27 tests, 064); with Layouts: Stack, Grid, Container, App Shell, Form Layout, Scrollable Area, Aspect Ratio, Overlay; with content: Code, Kbd, Blockquote, List, Visually Hidden; Relative Time; Tag Group · Chip Group contracts; Pressable · Anchor · Skip Link · Live Region · Focus Scope · Theme · Portal · Presence · Format Number / Date ⬜.
- Recipes: Buttons ✅ (`build-buttons.js`), Fields ✅ (no build script yet).
- Figma utilities: Cover ✅ · Release notes ✅ (19 Dec: one grouped note per file so far).
