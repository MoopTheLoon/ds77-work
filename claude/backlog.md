# DS:77 — backlog (22 Dec 2026)

**Everything kept for later:** to-dos, open decisions, decided-to-apply, review notes, real-screen gaps, inspirations. Order of work: `roadmap.md`. Where each part stands: `components-status.md`. Where we are now: `status.md`. The 21 Dec review is closed (22 Dec, decisions 057, 059–063).

## To do (Augustin)
| Point | Notes |
|---|---|
| **GitHub `ds77`** | Only `main` and the two `archive/` branches are left (22 Dec). They point to history that is also in `main`; keep them as bookmarks. |
| **Publish Foundations, then Components** | Foundations v0.4 (064: `caption` removed); Components after each batch. |
| **Work ⏳ 020, 023, 026, 096, 097, 100** | Open or parked: see Open decisions. |
| **Real screens R1–R15** | Pick, after options in Work (below). R1, R2 done (064). |

`ds77-work` PRs: Claude opens and merges them itself (Augustin, 21 Dec).

### Backup on the Mac — done 21 Dec
Both repos cloned with GitHub Desktop into `/Users/moop/Desktop/En cours/Apps/DS77/` (`ds77`, `ds77-work`). Daily pull by cron at 13:00:
- `0 13 * * * cd ~/Desktop/"En cours"/Apps/DS77/ds77 && git fetch --all --prune && git pull --ff-only >> ~/ds77-backup.log 2>&1`
- `5 13 * * * cd ~/Desktop/"En cours"/Apps/DS77/ds77-work && git pull --ff-only >> ~/ds77-backup.log 2>&1`

To edit: `crontab -e`, `i`, paste, `Esc`, `:wq`. Cron needs Full Disk Access (System Settings → Privacy & Security → Full Disk Access → + → Cmd+Shift+G → `/usr/sbin/cron`); without it the pull fails silently and `~/ds77-backup.log` says why.

## Open decisions (options in Work first)
- **Dark: things on the frame (Work ⏳ 096):** K1 (lines, no token change) or K2 (darker frame in dark). Try both on the coded test pages. Linked: 033 "raised = frame in dark".
- **Overlay edge in dark (Work ⏳ 097):** leaning E2 (1 px line in dark only, like GitHub Primer); scrim stays whole window (004).
- **Icon size in Icon Buttons (Work ⏳ 100, parked; switch removed from the test page 22 Dec):** I1 16 / 20 / 24 (suggested), I2 16 / 16 / 20, I3 20 / 20 / 24.
- **Real screens R1–R15 (21 Dec):** below.
- **Bold fills / warning orange (Work ⏳ 020, parked).** Font (Work ⏳ 023). Visual direction, shape loaders (Work ⏳ 026).
- Vertical tabs with Side Navigation.
- **Skeleton shimmer:** later, one effect.
- **Side Navigation items: end padding vs radius** (with Layouts).
- **Tone and Surface in code:** nested `data-theme` resets them.
- Menu Item Start as a part with a Type? Banner in a pane corner (Layouts).
- Popover on phones: Bottom Sheet? (with Date Picker, 053).
- Accordion: content indent with the chevron at the start is a raw number (042).

- **Tables 14 / 16 (064, 23 Dec):** one size, 14, for now. A 16 option = a Size on the table that sets every part.

## Decided, to apply when building
- **Context Menu on touch:** long press → Bottom Sheet (X3, later).
- **Nav Item / Side Navigation (Work ✅ 091, 20 Dec):** N1 — selected = tint (radius = pane xl − 8 = md) + selected text + bold label + filled icon; 2 apart; height = control default (40 / 32); section headings; groups one level (chevron at the end, children at the label edge).
- **Rail (Work ✅ 092, 20 Dec):** R1 — 80 wide, pill 56 × 32 behind the icon, label 12 below, count badge on the icon (075). Medium screens (768–1023).
- **Bottom Bar (Work ✅ 093, 20 Dec):** B9 — B6 expanding capsule + a separate action button on the right.
- **Header (Work ✅ 094, 20 Dec):** all three exist — H1 global header on the frame (top-nav products, sites), H2 logo + search + account in the sidebar with a Page Header per pane, H3 = H2 + Breadcrumbs in the Page Header. New parts: **Page Header** (title, actions, optional Breadcrumbs, Back on phones) and **Top Bar** (phones).
- **Docked panel (Work ✅ 095, 20 Dec):** D2 width from the body grid (4 of 12 at lg / xl, 5 at 2xl) + D3 resizable option (**Resize Handle**: 8 wide, grip 4 × 32 neutral/bold, min 320, max half the body, keyboard arrows, width remembered). Below lg: detail full width with Back, or a Side Panel for short tasks.
- **Tabs arrows (048, 20 Dec):** arrows sit on the track line, disabled at the ends (never hidden), clicks snap to the start of a tab. Update the Figma Tabs overflow example.
- **Menu with mixed items (review 4, 20 Dec):** if any item has an icon, every item keeps the (empty) icon box. Apply to Menu.
- Test-page findings waiting for their component: `test-pages-findings.md`.

## Real screens rebuilt (21 Dec) — what DS:77 is missing
Test: moop.studio, Flick (Inbox, Flick view), Ritual (Habits, One habit) rebuilt on the coded test pages (tabs Moop Studio, Apps). Full list of what was invented, with what was done and why: **`real-screens-gaps.md`**. Nothing decided yet.

### Already planned (now with a real case)
| Item | Where it is | Real case |
|---|---|---|
| List Item + list section heading | Essential 5 | Flick articles, Ritual habits, "Morning / Afternoon…" headings |
| Calendar | Essential 3 | Ritual history |
| Bottom Bar | Layouts, decided B9 | Flick, Ritual. The test page's floating bar is close to B9 (capsule + separate action button): check it against 093 when building |
| Top Bar / Page Header (Back + title + actions) | Layouts, decided 094 | Ritual header, Ritual back button |
| Site header + footer | Layouts extras (Next) | moop.studio |
| Stat | Next | moop.studio, Ritual |
| ~~Article Row~~ ✅ 073 · ~~Section Header~~ ✅ 074 · ~~swipe actions~~ ✅ 075 | Done | Flick rows, Ritual swipe to mark done |

### New, to decide (options in Work first)
| # | Item | Tier | Notes |
|---|---|---|---|
| R1 | **Eyebrow / overline style** | ✅ 064 | `label/sm`, `text/subtle`, sentence case. |
| R2 | **Emphasis in a headline** | ✅ 064 | One word or short phrase, `text/brand/default`. |
| R3 | **Tinted section surface** | Essential 7 (foundation, Augustin) | Full-width band lighter than `background/brand/default` (10): the site's lavender is ~5 (`brand/subtle`?). |
| R4 | **Progress Ring with a value inside** | ✅ 079, Progress Circle: inside from 48, parts | The test page wrote "1/4" in 10 px: **breaks the 12 px minimum (006)**. Bigger ring at Small, or value outside. |
| R5 | **Completion control** | ✅ 079, rule: Icon Toggle Button Solid Round | Habit done / not done: round check that turns brand. Or a rule: use Checkbox Large / Icon Toggle Button (014 is Neutral only). |
| R6 | **Labelled Icon Button** | ✅ 079, option: label below | Icon + label under it (Flick's Keep / More). Same family as the Rail item (092). |
| R7 | **Image stack** | ✅ 079, Image Group | Overlapping thumbnails with a cut (Flick bundle). Like Avatar Group, for pictures. |
| R8 | **Source icon / favicon** | ✅ 073 | Source Icon, with Article Row. |
| R9 | **Overdue / late text rule** | ✅ 079, rule | "Was due 9 days ago" in danger text: rule for late states in lists. |
| R10 | **Button with icons at both ends, external-link icon** | ✅ 079, rule | "Book a 30-min call" + `arrow_outward`. |
| R11 | **Buttons on a tinted band** | Next | Outline is see-through on a tint and looks weak; the page added a raised fill. Rule: which emphasis on bands. |
| R12 | **Scrolling chip row** | ✅ 078, Done, Chip Row | Filter chips in one scrolling row with an edge fade (phones). |
| R13 | **Logo strip · media item / project card** | ✅ 078, Done, Media Item and Logo Strip | moop.studio clients row; project grid without a card shell. |
| R14 | **Brands in code + serif option** | Later / platform | Flick / Ritual orange and Flick's serif titles: the Brand layer is in the decisions (001, 006), the token build only makes the default brand. |
| R15 | **Image ratios** | ✅ 078, Done, no new ratio; Image Fit | Site screenshots are ~1264 / 817 (≈ 3:2 but not exact): check the list covers real cases. |

## Astryx review (Augustin, 19 Dec) — what we take, and how
| Item | Decision | How it fits DS:77 |
|---|---|---|
| **Aspect Ratio** | 🟡 V1, code-only | layout primitive for video, maps, embeds; Image already has `Ratio`. With Layouts. |
| **Status Dot** | ✅ built 20 Dec (046) | a small dot in a **Tone** (029) for a state (online, running, failed), alone or before a label; also the **Avatar presence** dot (bottom-right, 075). Badge dot stays "new / needs you". |
| **Blockquote · Citation · Code · Code Block** | ✅ built (059–061) | Code in GT Flexa Mono; Code Block with a copy button; Citation for sources in AI answers. |
| **Carousel** | 🟡 V1, Next | option **snap to start** (each card lines up with the start edge when scrolling stops). Keyboard + previous / next. |
| **Chat** | **V2** | with our AI components. |
| **Collapsible** | ✅ 042 | = one Accordion Item. |
| **Command Palette** | ✅ 071, 24 Dec | built. |
| **Context Menu** | ✅ built 20 Dec (050, code) | our Menu opened by right-click / long-press / Shift+F10. Mostly code. |
| **Date Input / Calendar** | ✅ built (056, 062) | |
| **Field Label** | ✅ built 20 Dec (049), on every field (PR #68) | shared part: label, "• Optional" / "• Required", info icon → Rich Tooltip, description, State Disabled. Becomes Input Label with the rename. |
| **Input Group** | ✅ built 20 Dec (049, G4) | add-ons joined 2 apart; inside vs joined rule. Model to settle (Work ⏳ 101). |
| **Hover Card** | ✅ 067 | |
| **Heading + text components** | ✅ built (064) | |
| **Item** | 🟡 with List | generic row (start / content / end) shared by Menu, List, Nav, Metadata rows. |
| **Layout** (primitives) | 🟡 V1, Layouts | Stack, Grid, Container, App Shell, Section, Form Layout. |
| **Lightbox** | 🟡 V1, Next | full-screen media viewer (Overlay + Image + previous / next). |
| **Metadata List** | ✅ built (057) | key → value pairs for detail panels. |
| **More Menu** | ✅ pattern | Icon Button + Menu (045). |
| **Navigation tabs · Outline · Resize Handle** | 🟡 V1, Layouts | Outline = "On this page" for long pages and docs. Resize Handle decided (095 D3). |
| **Overlay** | 🟡 **V1** (Augustin), Layouts | the layer above the page: scrim, elevation, focus handling, top layer; one primitive under Dialog, Side Panel, Bottom Sheet, Lightbox, Popover. Edge in dark = Work ⏳ 097. |
| **Rich Text Editor** | ✅ built (057, 063) | built on Toolbar (083). |
| **Scrollable Area** | 🟡 V1, code-only, Layouts | same scrollbar on every OS, edge fade / line when content is hidden, focusable for keyboard scrolling. |
| **Segmented Control** | ✅ built 20 Dec (047) | one choice among 2–5 views, radio-group keys; sliding pill in code; no hover on the selected item. |
| **Combobox** | ✅ built (056, 061) | type to filter a list, one value or many (Input Chips). |
| **Slider** | ✅ built 20 Dec (051) | |
| **Stepper** | ✅ 044 | |
| **Table** | ✅ built (056, 057) | "full but simple". |
| **Tabs overflow** | ✅ built 20 Dec (048) | More tab + Menu, swipe on phones, arrows option (on the line, disabled at the ends, snap to tab start). |
| **Timestamp** | 🟡 V1, code-only (Augustin: ok) | relative time ("2 min ago") with the full date on hover and in `<time datetime>`. Timer ✖. |
| **Toolbar** | ✅ 045 | placement in pages with Layouts. |

## Review batch (Augustin, 14 Dec 23:30) — test pages and old DS
Parked on purpose. Options in Work before any change.
| # | Point | Notes |
|---|---|---|
| 2 | **Icon size in Icon Buttons** | Work ⏳ 100 (open decisions above). |
| 4 | **Menu with mixed items** | ✅ decided 20 Dec (decided, to apply above). |
| 5 | **Menu shortcuts** | ✖ no tabular figures (20 Dec). |
| 6 | **Filled fields** | grey fill, no border, border on focus; pill search. (Look again with the inputs model.) |
| 7 | **Chips like Material** | regular weight, rounded rectangle, selected = tint without border. |
| 8 | **Buttons with a shadow, floating button** | ✅ built 25 Dec, its own component (081, 082). |
| 9 | **Menu items with more padding** | icon → label ~12. Test against Select alignment. |
| 12 | **Input with a solid button inside** | round brand button in a pill search. (With the inputs model.) |
| 14 | **App components (Flick-style)** | Page Header, Top Bar, Section Header, Article Row. With Layouts / List. Page Header + Top Bar decided (094). 21 Dec: Flick and Ritual rebuilt on the test pages (real screens above). |

## Come back later
| Point | Notes |
|---|---|
| **Link titles to their text style by hand** | Page Header 1, Rich Text View 9, Stat 3, plus Drop Area Expressive 3 (066) and Section Header 6 (074): GT Flexa can't be loaded by the plugin (064). Same look, no rush. |
| **Components release note** | one note, stops at 19 Dec: add 20–22 Dec before the first publish. |
| **AI components** (Augustin, 21 Dec 04:39) | after the smaller components; Sanofi files updated and read 25 Dec. Simple, following his Sanofi work. Research in Work from the Sanofi page (AI [Sanofi]) + other sources; rows in the roadmap sheet. **Prompt Input** = CB2 (063). Not started. |
| **Rich Text View in code** | designed, not coded yet: takes Markdown, shows it with our components. Useful for AI messages. |
| **Avatar Group Small: 20 px to click** (Augustin, 24 Dec: keep as is) | parked. The overlap leaves 20 px of each avatar to click; AA asks 24. Idea: pictures that touch instead of covering each other, at that size only. |
| **AI Label** (Augustin, 26 Dec) | parked. A mark for AI content that opens an explanation. |
| **Shape change on selection** (Augustin, 26 Dec) | parked. Corners change when Toggle Button, Segmented Control or Chip is on. Refused for chips on 14 Dec. |
| **Carousel position line** (Augustin, 24 Dec) | parked. Our track below the row, with "1–3 of 8" and the arrows (069, option C). |
| **File cards** (Augustin, 23 Dec) | parked. File Upload as cards (picture on top). Open: where the progress sits so every card keeps one height; tried on the picture, and under the text. |
| **Small file row** | for comments and AI attachments: 48 tall, padding 4. With the AI components. |
| **GT Flexa Mono on the web** | licence + font files. |
| **Italic** | Geist has none; parked. |
| **Period picker on the test page** | arrow keys between days don't work yet (062). |
| **`title/md` import into Work** | failed twice: a library glitch, the key is unchanged. |
| **Year / month jump in Calendar + native picker on phones** (Augustin, 21 Dec 04:37) | parked; decision 057. |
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
| **"Rebuild in DS:77" skill** | runs the D8 steps, builds only from DS:77 parts. Look at GitHub Replica (open source) first. **21 Dec: the real-screens test is a first manual run of it** (`real-screens-gaps.md`). |
| **Output check** | tokens only, known components, no `never` combination, keys present; joins `npm run check`. With the code package. |
| **Visual check per coded component** | screenshot next to its Figma variant, at real size. |
| **Right-to-left and long-translation check** | next to the 200 % text check (D5). Pierre Karanfilovic's localization test (pierrekaranfilovic.com/tools/localization) shows the idea. |
| **"Ask five times" test** | before each release. |
| **Agent states and human gates** | for AI components (V2 with Chat). |
| **Recipes in contracts** (033) | a proper `recipes` field with the code. |
| **Rule levels / Button Group keyboard — test and learn** | each change = an Amended line in 026. |
| **Extractor** | reads only the top-left radius; hidden layers not extracted; drop slot-content rows. |

## Inspirations to keep
Every source and what we took from it: `../research/sources.md`.
1. **Mobile menu that pushes the page aside** ("Muse"): for Side Navigation on mobile, Layouts.
2. ✅ built 24 Dec (075) **Swipe-to-act list item, joined like Split Button** (Google Clock): for List Item. **Ritual wants swipe to mark done (21 Dec).**
3. **Content sheet on a frame** (Claude Android): for Layouts.
4. **Carousel snapping to the start** (19 Dec).
5. **Pierre Karanfilovic's tools** (20 Dec, pierrekaranfilovic.com/tools): responsive workshop (Layouts), localization test (RTL / long text), token inspector, contrast matrix. Handy references, not dependencies.
6. **"Badges, pills, chips & tags: which ones should I be able to click?"** (20 Dec): our 028 model already matches; use its quick test for the statuses work.
- **AI, "What went wrong" after a bad answer** (dropped for now, Augustin, 26 Dec): reasons as chips, a text area, in a card below the answer, never a dialog.
