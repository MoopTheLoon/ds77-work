# DS:77 — roadmap: done, to do, and everything kept for later (21 Dec 2026, 02:10)

**This is the one place for everything kept for later** (parked items, open decisions, inspirations, review notes). `status.md` only says where we are now.

✅ done in Figma (Components file) · 🟡 decided / started · ⬜ not started · ⏸ parked · **Essential / Next / Parked (V2)** = tier, see below · ✖ not doing
Every ✅ component has a contract in the repo (`components/<name>/`, decision 026).
**Rule (19 Dec):** every approved "to build" item is listed here and checked at the end of each round.

## Three tiers (Augustin, 19 Dec)
- **Essential** = V1, first. What almost every product needs. V1 can't ship without it.
- **Next** = V1, after Essential. Useful, but a product can live without it for a while.
- **Parked** = V2, after the first release.

**Order (Augustin, 20 Dec): finish components and foundations first, Layouts after.** Layouts picks made so far stay in "Decided, to apply when building".

### Essential (in this order)
1. ✅ **Built 19 Dec (PR #63), from Work 079 / 081 / 082 / 083:** Accordion (on a Collapsible; looks Divided / Boxed / One container, chevron End / Start, Size Medium 14 / Large 16) · Pagination (Numbered + Compact) · Stepper (Horizontal / Vertical, compact = Progress Bar) · Toolbar (+ Floating option; More Menu = pattern).
2. ✅ **Built 20 Dec (PR #66), from Work ✅ 084–090, decisions 046–052:** Status Dot + Avatar presence · Segmented Control · Tabs overflow · Field Label + Input Group · Context Menu (code only) · Slider · track look D. Every field on Field Label (PR #68).
3. **Inputs:** first settle the **inputs model (Work ⏳ 101 prototype)**: one word "Input" (Field → Input everywhere, once the model is chosen); pick the input → Start / End = None · Inside · Joined → part Type. Input Group stays in Figma. Names: Text Input, Select, Search (or Search Input), Password Input, Phone Input, Code Input (= one-time code boxes). Then **Popover** (first needed here, ✅ 080 P2) · **Combobox** (type to filter, one or many values with Input Chips) · Date Input / Calendar / Date Picker · Number Input. **Calendar also needed by Ritual's habit history (real screens, 21 Dec): marked days, today, other months.**
4. **Statuses — one common source** (Augustin, 20 Dec: yes): one status list (Tone 029) used by Status Tag, Status Dot, Chip with status, Select with a status icon. Badge = counts / dots only (matches the "badges, pills, chips & tags" article). Test to add: status tag + filter chip + tag link side by side — clear what's clickable, Tab skips the status tag.
5. **List / List Item** (with the Item row idea; settings rows, selection, nav lists). **Real screens (21 Dec) need it most: Flick article rows, Ritual habit rows** (leading slot, title + 2-line clamp, Tags, trailing slot: thumbnail, check, ring; dividers; list section heading).
6. **Table / Data Table** ("full but simple").
7. **Foundations still open:** Font (Work ⏳ 023), bold fills / warning orange (⏳ 020), visual direction and shape loaders (⏳ 026), dark elevation on the frame (⏳ 096) and overlay edge in dark (⏳ 097), icon size in Icon Buttons (⏳ 100). Gap ladder stays as is (no 20 / 40, Augustin 20 Dec). **+ tinted section surface (real screens, see below).**
8. **Layouts core (after 3–7):** Work 091–097 drawn 20 Dec (✅ 091 N1 + groups · ✅ 092 R1 · ✅ 093 B9 · ✅ 094 H1 / H2 / H3 · ✅ 095 D2 + D3). Then build: app frame, **Overlay** (layer + scrim + elevation, shared by Dialog, Side Panel, Bottom Sheet, Popover, Lightbox), Side Navigation / Nav Item / Rail / Top Bar / Bottom Bar / Page Header, docked panels + Resize Handle, layout primitives in code (Stack, Grid, Container, App Shell, Scrollable Area). Handy tool: Pierre Karanfilovic's responsive workshop (pierrekaranfilovic.com/tools/responsive).

### Next (V1, after Essential)
- Timestamp (code) · Hover Card.
- Layouts extras: navigation tabs, Outline (on this page), Aspect Ratio, where Toolbars sit. **+ marketing pages: site header, footer, bands, content width, section spacing (real screens, 21 Dec).**
- File Upload · Metadata List · **Stat** (needed by all three real screens, 21 Dec).
- Content: Blockquote · Code · Code Block · Citation · Markdown / Rich Text View · text components in code.
- Media: Carousel (snap to start) · Lightbox.
- Command Palette (Search + Menu in a Dialog).
- List extras: swipe actions, Article Row, Section Header.

### Parked (V2)
- Power Search · Rich Text Editor · Chat (with the AI components, agent states and human gates). **+ AI marker / insight line (Flick's "Directly applicable to…", 21 Dec).**
- TV focus and D-pad patterns. Expressive shape loader. Shape morph on selection.

## Real screens rebuilt (21 Dec) — what DS:77 is missing
Test: moop.studio, Flick (Inbox, Flick view), Ritual (Habits, One habit) rebuilt on the coded test pages (tabs Moop Studio, Apps). Full list of what was invented, with what was done and why: **`claude/real-screens-gaps.md`**. Each item: where it goes. Nothing decided yet.

### Already planned (now with a real case)
| Item | Where it is | Real case |
|---|---|---|
| List Item + list section heading | Essential 5 | Flick articles, Ritual habits, "Morning / Afternoon…" headings |
| Calendar | Essential 3 | Ritual history |
| Bottom Bar | Layouts, decided B9 | Flick, Ritual. The test page's floating bar is close to B9 (capsule + separate action button): check it against 093 when building |
| Top Bar / Page Header (Back + title + actions) | Layouts, decided 094 | Ritual header, Ritual back button |
| Site header + footer | Layouts extras (Next) | moop.studio |
| Stat | Next | moop.studio, Ritual |
| Article Row · Section Header · swipe actions | Next (list extras) | Flick rows, Ritual swipe to mark done |

### New, to decide (options in Work first)
| # | Item | Tier | Notes |
|---|---|---|---|
| R1 | **Eyebrow / overline style** | Essential 7 (foundation, type) | moop.studio uses mono all caps; 006 forbids all caps. Options: `label/sm` + colour, or mono `code` style, sentence case. |
| R2 | **Emphasis in a headline** | Essential 7 (type rule) | One word in brand colour (moop.studio "move faster."). Rule or not. |
| R3 | **Tinted section surface** | Essential 7 (foundation, Augustin) | Full-width band lighter than `background/brand/default` (10): the site's lavender is ~5 (`brand/subtle`?). |
| R4 | **Progress Ring with a value inside** | Next (036 amendment) | The test page wrote "1/4" in 10 px: **breaks the 12 px minimum (006)**. Bigger ring at Small, or value outside. |
| R5 | **Completion control** | Next | Habit done / not done: round check that turns brand. Or a rule: use Checkbox Large / Icon Toggle Button (014 is Neutral only). |
| R6 | **Labelled Icon Button** | Next | Icon + label under it (Flick's Keep / More). Same family as the Rail item (092). |
| R7 | **Image stack** | Next | Overlapping thumbnails with a cut (Flick bundle). Like Avatar Group, for pictures. |
| R8 | **Source icon / favicon** | Next | 16 px square in article meta lines. With Article Row. |
| R9 | **Overdue / late text rule** | Next | "Was due 9 days ago" in danger text: rule for late states in lists. |
| R10 | **Button with icons at both ends, external-link icon** | Next (012 note) | "Book a 30-min call" + `arrow_outward`. |
| R11 | **Buttons on a tinted band** | Next | Outline is see-through on a tint and looks weak; the page added a raised fill. Rule: which emphasis on bands. |
| R12 | **Scrolling chip row** | Next (028 note) | Filter chips in one scrolling row with an edge fade (phones). |
| R13 | **Logo strip · media item / project card** | Layouts extras | moop.studio clients row; project grid without a card shell. |
| R14 | **Brands in code + serif option** | Later / platform | Flick / Ritual orange and Flick's serif titles: the Brand layer is in the decisions (001, 006), the token build only makes the default brand. |
| R15 | **Image ratios** | Next (033 note) | Site screenshots are ~1264 / 817 (≈ 3:2 but not exact): check the list covers real cases. |

## To do (Augustin)
**GitHub:** #71 and #75 merged. (1) merge PR #76 (removes `.claude/` helpers; conflict fixed 21 Dec, ready) · (2) delete old branches small-batch, small-batch-2, token-type-check. **Never merge or delete `archive/design-system-ops-helpers`** (it keeps the removed helpers).

| Point | Notes |
|---|---|
| Merge PR #77 | `spec/` folder (decision 054). |
| **Project tidy run (Claude, one chat)** | first full copy of every Project doc to `ds77-work`; split this roadmap into `roadmap.md` / `backlog.md` / `components-status.md`; start `research/sources.md` (every article and inspiration → what we took → which decision). Say "do the Project tidy run" in a new chat in this Project. |
| **Backup on your Mac** (agreed 21 Dec) | See "Backup routine" below. |

### Backup routine (Mac) — done 21 Dec: both repos cloned with GitHub Desktop into `/Users/moop/Desktop/En cours/Apps/DS77/` (`ds77`, `ds77-work`); daily pull via cron at 13:00 (paths below use the old folder, replace with this one)
1. Once, in Terminal: `cd ~/Desktop/"En cours"/Claude && mkdir -p DS77 && cd DS77 && git clone https://github.com/MoopTheLoon/ds77.git && git clone https://github.com/MoopTheLoon/ds77-work.git` (sign in to GitHub once: GitHub Desktop or `gh auth login`).
2. `crontab -e`, press `i`, paste the two lines, `Esc`, `:wq`:
   - `0 13 * * * cd ~/Desktop/"En cours"/Claude/DS77/ds77 && git fetch --all --prune && git pull --ff-only >> ~/ds77-backup.log 2>&1`
   - `5 13 * * * cd ~/Desktop/"En cours"/Claude/DS77/ds77-work && git pull --ff-only >> ~/ds77-backup.log 2>&1`
3. System Settings → Privacy & Security → Full Disk Access → + → Cmd+Shift+G → `/usr/sbin/cron`. Without it the pull fails silently; `~/ds77-backup.log` says why.
| Publish Components library | when you want the new components (Accordion, Pagination, Stepper, Toolbar, Side Panel, Bottom Sheet, the 20 Dec batch, fields on Field Label…) in other files. |
| Work ⏳ 096–101 | dark frame (K1 / K2), overlay edge (E2?), accordion hover (A1 / A2, live on the test pages), step error (E1?), icon size (I1?), inputs model prototype. |

## Astryx review (Augustin, 19 Dec) — what we take, and how
| Item | Decision | How it fits DS:77 |
|---|---|---|
| **Aspect Ratio** | 🟡 V1, code-only | layout primitive for video, maps, embeds; Image already has `Ratio`. With Layouts. |
| **Status Dot** | ✅ built 20 Dec (046) | a small dot in a **Tone** (029) for a state (online, running, failed), alone or before a label; also the **Avatar presence** dot (bottom-right, 075). Badge dot stays "new / needs you". |
| **Blockquote · Citation · Code · Code Block** | 🟡 V1, Next | Code in GT Flexa Mono; Code Block with a copy button; Citation for sources in AI answers. |
| **Carousel** | 🟡 V1, Next | option **snap to start** (each card lines up with the start edge when scrolling stops). Keyboard + previous / next. |
| **Chat** | **V2** | with our AI components. |
| **Collapsible** | ✅ 042 | = one Accordion Item. |
| **Command Palette** | ⏸ V1 if time | ⌘K / Ctrl+K box that jumps to pages or runs actions by typing. Search + Menu in a Dialog; no new parts. |
| **Context Menu** | ✅ built 20 Dec (050, code) | our Menu opened by right-click / long-press / Shift+F10. Mostly code. |
| **Date Input / Calendar** | 🟡 V1, Essential 3 | |
| **Field Label** | ✅ built 20 Dec (049), on every field (PR #68) | shared part: label, "• Optional" / "• Required", info icon → Rich Tooltip, description, State Disabled. Becomes Input Label with the rename. |
| **Input Group** | ✅ built 20 Dec (049, G4) | add-ons joined 2 apart; inside vs joined rule. Model to settle (Work ⏳ 101). |
| **Hover Card** | 🟡 with Popover (080) | preview on hover / focus of a person or link; no buttons inside. |
| **Heading + text components** | 🟡 V1, code-only | add Code, Kbd, Blockquote, List, Visually Hidden to Text / Heading / Section. |
| **Item** | 🟡 with List | generic row (start / content / end) shared by Menu, List, Nav, Metadata rows. |
| **Layout** (primitives) | 🟡 V1, Layouts | Stack, Grid, Container, App Shell, Section, Form Layout. |
| **Lightbox** | 🟡 V1, Next | full-screen media viewer (Overlay + Image + previous / next). |
| **Metadata List** | 🟡 V1, Next | key → value pairs for detail panels. |
| **More Menu** | ✅ pattern | Icon Button + Menu (045). |
| **Navigation tabs · Outline · Resize Handle** | 🟡 V1, Layouts | Outline = "On this page" for long pages and docs. Resize Handle decided (095 D3). |
| **Overlay** | 🟡 **V1** (Augustin), Layouts | the layer above the page: scrim, elevation, focus handling, top layer; one primitive under Dialog, Side Panel, Bottom Sheet, Lightbox, Popover. Edge in dark = Work ⏳ 097. |
| **Power Search** | **V2** | query builder with filter tokens; Search + Filter Chips cover V1. |
| **Rich Text Editor** | **V2** | built on Toolbar (083). |
| **Scrollable Area** | 🟡 V1, code-only, Layouts | same scrollbar on every OS, edge fade / line when content is hidden, focusable for keyboard scrolling. |
| **Segmented Control** | ✅ built 20 Dec (047) | one choice among 2–5 views, radio-group keys; sliding pill in code; no hover on the selected item. |
| **Combobox** | 🟡 **V1** (Augustin), Essential 3 | type to filter a list, one value or many (Input Chips). |
| **Slider** | ✅ built 20 Dec (051) | |
| **Stepper** | ✅ 044 | |
| **Table** | ⏸ V1, Essential 6 | "full but simple". |
| **Tabs overflow** | ✅ built 20 Dec (048) | More tab + Menu, swipe on phones, arrows option (on the line, disabled at the ends, snap to tab start). |
| **Timestamp** | 🟡 V1, code-only (Augustin: ok) | relative time ("2 min ago") with the full date on hover and in `<time datetime>`. Timer ✖. |
| **Toolbar** | ✅ 045 | placement in pages with Layouts. |

## Review batch (Augustin, 14 Dec 23:30) — test pages and old DS
Parked on purpose. Options in Work before any change.
| # | Point | Notes |
|---|---|---|
| 2 | **Icon size in Icon Buttons** | Work ⏳ 100: I1 16 / 20 / 24 (suggested), I2 16 / 16 / 20, I3 20 / 20 / 24. |
| 4 | **Menu with mixed items** | ✅ decided 20 Dec: if any item has an icon, every item keeps the (empty) icon box. Apply to Menu. |
| 5 | **Menu shortcuts** | ✖ no tabular figures (20 Dec). |
| 6 | **Filled fields** | grey fill, no border, border on focus; pill search. (Look again with the inputs model.) |
| 7 | **Chips like Material** | regular weight, rounded rectangle, selected = tint without border. |
| 8 | **Buttons with a shadow** | a fifth emphasis "Elevated". Check dark mode. |
| 9 | **Menu items with more padding** | icon → label ~12. Test against Select alignment. |
| 12 | **Input with a solid button inside** | round brand button in a pill search. (With the inputs model.) |
| 14 | **App components (Flick-style)** | Page Header, Top Bar, Section Header, Article Row. With Layouts / List. Page Header + Top Bar now decided (094). **21 Dec: Flick and Ritual rebuilt on the test pages; see "Real screens rebuilt".** |

## Come back later
| Point | Notes |
|---|---|
| **Segmented Control vs Button Group** (20 Dec) | keep both for now (Augustin); decide later. |
| **Panel Header Back padding** (035 Known) | keep as is; change when a case needs it. |
| **Coloured `on-solid-subtle` and text** | e.g. a secondary button on a Bold Danger banner: white on danger 50 ≈ 4.47:1, just under AA. Fix when a case needs it. |
| **Badge sizes next to Large controls** | S1 kept (16 / 8 everywhere). |
| **Tag Group · Chip Group contracts** | code-only, with the code. |
| **Status Tag Large (48)** | only if a real case needs it. |
| **Toast T1 (dark) and T3 (tinted)** | parked. |
| **Empty State V3 / V4** | with the visual direction. |
| **On Solid for other buttons** | when needed. |
| **Toast region in code** | `Live Region` code-only part. |
| **Bottom Sheet: standard (non-modal) sheet** | e.g. a music player. |

## Agents and contracts (026 D6–D9)
Done 20 Dec (PR #69 AGENTS.md short, PR #70 token type check in `npm run check`).
| Point | Notes |
|---|---|
| **Keep AGENTS.md short** | before adding a line: would removing it make an agent go wrong more often? If a check can catch it, write the check instead (D9). |
| **"Rebuild in DS:77" skill** | runs the D8 steps, builds only from DS:77 parts. Look at GitHub Replica (open source) first. **21 Dec: the real-screens test is a first manual run of it** (`claude/real-screens-gaps.md`). |
| **Output check** | tokens only, known components, no `never` combination, keys present; joins `npm run check`. With the code package. |
| **Visual check per coded component** | screenshot next to its Figma variant, at real size. |
| **Right-to-left and long-translation check** | next to the 200 % text check (D5). Pierre Karanfilovic's localization test (pierrekaranfilovic.com/tools/localization) shows the idea. |
| **"Ask five times" test** | before each release. |
| **Agent states and human gates** | for AI components (V2 with Chat). |
| **Recipes in contracts** (033) | a proper `recipes` field with the code. |
| **Rule levels / Button Group keyboard — test and learn** | each change = an Amended line in 026. |
| **Extractor** | reads only the top-left radius; hidden layers not extracted; drop slot-content rows. |

## Decided, to apply when building
- **Popover (Work ✅ 080, 20 Dec):** P2, shared Panel Header Small with Show Close; built with Date Picker.
- **Context Menu on touch:** long press → Bottom Sheet (X3, later).
- **Nav Item / Side Navigation (Work ✅ 091, 20 Dec):** N1 — selected = tint (radius = pane xl − 8 = md) + selected text + bold label + filled icon; 2 apart; height = control default (40 / 32); section headings; groups one level (chevron at the end, children at the label edge).
- **Rail (Work ✅ 092, 20 Dec):** R1 — 80 wide, pill 56 × 32 behind the icon, label 12 below, count badge on the icon (075). Medium screens (768–1023).
- **Bottom Bar (Work ✅ 093, 20 Dec):** B9 — B6 expanding capsule + a separate action button on the right.
- **Header (Work ✅ 094, 20 Dec):** all three exist — H1 global header on the frame (top-nav products, sites), H2 logo + search + account in the sidebar with a Page Header per pane, H3 = H2 + Breadcrumbs in the Page Header. New parts: **Page Header** (title, actions, optional Breadcrumbs, Back on phones) and **Top Bar** (phones).
- **Docked panel (Work ✅ 095, 20 Dec):** D2 width from the body grid (4 of 12 at lg / xl, 5 at 2xl) + D3 resizable option (**Resize Handle**: 8 wide, grip 4 × 32 neutral/bold, min 320, max half the body, keyboard arrows, width remembered). Below lg: detail full width with Back, or a Side Panel for short tasks.
- **Tabs arrows (048, 20 Dec):** arrows sit on the track line, disabled at the ends (never hidden), clicks snap to the start of a tab. Update the Figma Tabs overflow example.

## Open decisions (options in Work first)
- **Dark: things on the frame (Work ⏳ 096):** K1 (lines, no token change) or K2 (darker frame in dark). Try both on the coded test pages.
- **Overlay edge in dark (Work ⏳ 097):** leaning E2 (1 px line in dark only, like GitHub Primer); scrim stays whole window (004).
- **Accordion hover (Work ⏳ 098):** A1 inset pill or A2 full header + 8 above the content. Both live on the test pages.
- **Stepper error step (Work ⏳ 099):** only for non-linear steppers; E1 suggested.
- **Icon size in Icon Buttons (Work ⏳ 100):** I1 suggested.
- **Inputs model (Work ⏳ 101):** prototype to try.
- **Real screens R1–R15 (21 Dec):** see the section above.
- Vertical tabs with Side Navigation.
- **Bold fills / warning orange (Work ⏳ 020, parked).**
- **Skeleton shimmer:** later, one effect.
- **Side Navigation items: end padding vs radius** (with Layouts).
- **Tone and Surface in code:** nested `data-theme` resets them.
- Menu Item Start as a part with a Type? Banner in a pane corner (Layouts).
- Visual direction, shape loaders (Work ⏳ 026). Font (Work ⏳ 023).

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
| Combobox · Date Input · Calendar · Date Picker · Number Input · File Upload | ⬜ | Essential 3 (File Upload: Next) · Calendar: Ritual history (21 Dec) |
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
| Collapsible · Accordion | ✅ | 042 · 3 looks, chevron End / Start, Size Medium / Large · ⏳ hover (Work 098) |
| Popover · Hover Card | ⏸ | ✅ 080 P2 decided; build with Date Picker (Essential 3) |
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
- Code-only: Text · Heading · Section ✅ (`packages/react`, 13 tests); with Layouts: Stack, Grid, Container, App Shell, Form Layout, Scrollable Area, Aspect Ratio, Overlay; with content: Code, Kbd, Blockquote, List, Visually Hidden; Relative Time; Tag Group · Chip Group contracts; Pressable · Anchor · Skip Link · Live Region · Focus Scope · Theme · Portal · Presence · Format Number / Date ⬜.
- Recipes: Buttons ✅ (`build-buttons.js`), Fields ✅ (no build script yet).
- Figma utilities: Cover ✅ · Release notes ✅ (19 Dec: one grouped note per file so far).

## Inspirations to keep
1. **Mobile menu that pushes the page aside** ("Muse"): for Side Navigation on mobile, Layouts.
2. **Swipe-to-act list item, joined like Split Button** (Google Clock): for List Item. **Ritual wants swipe to mark done (21 Dec).**
3. **Content sheet on a frame** (Claude Android): for Layouts.
4. **Carousel snapping to the start** (19 Dec).
5. **Pierre Karanfilovic's tools** (20 Dec, pierrekaranfilovic.com/tools): responsive workshop (Layouts), localization test (RTL / long text), token inspector, contrast matrix. Handy references, not dependencies.
6. **"Badges, pills, chips & tags: which ones should I be able to click?"** (20 Dec): our 028 model already matches; use its quick test for the statuses work.

## Later / platform
- V2: Chat, Rich Text Editor, Power Search; AI loading signature; agent states and human gates; AI marker / insight line (Flick).
- TV: focus and D-pad navigation patterns.
- Density wired into component default sizes. Shape morph on selection (maybe).
- Fonts: GT Flexa alternative; size-matched backups. **Serif option per brand (Flick titles, R14).**
- **Brands in code (R14):** a second brand (Flick / Ritual orange) through the token build.
