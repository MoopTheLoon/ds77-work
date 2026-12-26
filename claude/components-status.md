# DS:77 — components status (25 Dec 2026)

**The live list is the roadmap sheet** (https://claude.ai/artifact/QK3Guf8eLsa2FZtFHSz6rb): one row per component, with its decision and notes. This page is the short version, updated in the same session. Order of work: `roadmap.md`. Kept for later: `backlog.md`.

✅ built in Figma, with a contract · 🟡 decided, not built · ⬜ to do · ⏸ parked point. "Code" = a real React component exists (`packages/react`); everything else has a contract and a demo on the test page only.

**In short:** every component of the first lists is built. Left: the other small components, the AI components, Layouts, then the code (9 parts coded).

## Built
| Group | Components |
|---|---|
| **Actions** | Button · Icon Button · Floating Button (081) · Toggle Button · Icon Toggle Button · Button Group · Split Button (all on Button Part) · Link (code) · Segmented Control · Toolbar · More Menu (pattern) · Context Menu (code-only contract) |
| **Inputs and selection** | Text Input · Password Input · Search Input · Text Area · Phone Input · Number Input · OTP Input · Select · Menu (+ Footer) · Combobox · **Power Search (091), 26 Dec** · Date Input · Calendar (**+ Months 094, History 096**) · Date Picker · Input Group · Input Label · Checkbox · Radio · Switch (+ groups) · Chip (+ **Chip Row, 078**) · Selectable Card (+ Group) · Slider · **File Upload (066, 23 Dec)** |
| **Feedback and status** | Badge · Status Dot · Banner · Toast · Empty State · Tooltip · Rich Tooltip · Spinner · Skeleton · Progress Bar · Progress Circle |
| **Navigation** | Tabs · **Vertical Tabs (096), 26 Dec** · Breadcrumbs · Pagination · Stepper · Nav Item · Side Navigation · Rail · Bottom Bar · Page Header · Top Bar |
| **Containers and overlays** | Card · Divider · Accordion · Panel Header · Dialog · Side Panel · Bottom Sheet · Popover · Docked Panel · Resize Handle · Hover Card (067) · **Carousel (069) · Lightbox (070) · Command Palette (071) · Section Header (074), 24 Dec** · **Carousel Indicator (094), 26 Dec** |
| **Data and identity** | Avatar (+ Item, Group) · Icon · Icon Tile · Image · Tag (**Mono option, 065**) · Status Tag · List (+ Item, Heading) · **Article Row, Source Icon (073) · Swipe Actions (075), 24 Dec** · **Media Item · Logo Strip (078) · Image Group (079), 25 Dec** · Table / Data Table (**groups, columns menu, filters, footer, 083**) |
| **Content** | Inline Code (code) · Code Block · Citation · Blockquote (code) · Metadata List · Stat · Timestamp · Rich Text View · **Outline (076) · Markdown Reader (077), 25 Dec** · Rich Text Editor · Comment Box · **Shape · Illustration (094), 26 Dec** |
| **AI** | **Prompt Input · User Message · AI Message · File Row (084), 25 Dec · Reasoning · Plan · Sources (088), 26 Dec** · **Feedback Form (094) · AI Label (096), 26 Dec** |
| **Code only** | Text · Heading · Section · Text List · Visually Hidden · Keyboard Key |

## To do, in order
| # | What | Status |
|---|---|---|
| 4 | Floating Button | ✅ 081 |
| 4b | Pagination and Table, from the new Sanofi files | ✅ 083 |
| 5 | AI components: conversation 084 · reasoning and sources 088 · approval 089 · tool detail, versions, advice 093 | ✅ |
| 6 | Power Search | ✅ 091 |
| 7 | Skeleton shimmer (loading light) | ✅ 092 |
| 7b | Visual direction: Shape, Illustration, Spinner Shapes · points decided on 26 Dec | ✅ 094 |
| 7c | Points decided, second round | ✅ 096 |
| 8 | Layouts: Stack, Grid, Container, App Shell, Overlay 🟡, Scrollable Area, Navigation tabs, site header and footer | ⬜ second last |
| 9 | Code | ⬜ last |

## Parked points on built components
- Whole items parked (Augustin, 26 Dec): shape change on selection.
- Open: Icon Button, icon size (Work 100), and the font of the text, two switches on the test page. All other points are closed.

## Foundations
Color · Base · Breakpoint · Density · Tone · Surface · Type: ✅, v0.5 published 24 Dec (see-through grey, 068). ⏸ tinted band for page sections (R3).

## Figma files
Foundations v0.5 published. Components: never published yet, no need for now (Augustin, 24 Dec).
