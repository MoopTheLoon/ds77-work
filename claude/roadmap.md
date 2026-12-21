# DS:77 — roadmap (21 Dec 2026)

**What we build next, in order.** One of three files that replace `components-roadmap.md` (21 Dec, tidy run):
- `roadmap.md` (this file): tiers and order.
- `components-status.md`: where each component and foundation stands (✅ / 🟡 / ⬜).
- `backlog.md`: everything kept for later — to-dos, open decisions, decided-to-apply, review notes, real-screen gaps, inspirations.

`status.md` only says where we are now.

**Rule (19 Dec):** every approved "to build" item gets a line here or in the backlog, and is checked at the end of each round.

## Three tiers (Augustin, 19 Dec)
- **Essential** = V1, first. What almost every product needs. V1 can't ship without it.
- **Next** = V1, after Essential. Useful, but a product can live without it for a while.
- **Parked** = V2, after the first release.

**Order (Augustin, 20 Dec): finish components and foundations first, Layouts after.** Layouts picks made so far are in `backlog.md` › "Decided, to apply when building".

## Essential (in this order)
1. ✅ **Built 19 Dec (PR #63), from Work 079 / 081 / 082 / 083:** Accordion · Pagination · Stepper · Toolbar.
2. ✅ **Built 20 Dec (PR #66), from Work ✅ 084–090, decisions 046–052:** Status Dot + Avatar presence · Segmented Control · Tabs overflow · Field Label + Input Group · Context Menu (code only) · Slider · track look D. Every field on Field Label (PR #68).
3. **Inputs:** first settle the **inputs model (Work ⏳ 101 prototype)**: one word "Input" (Field → Input everywhere, once the model is chosen); pick the input → Start / End = None · Inside · Joined → part Type. Input Group stays in Figma. Names: Text Input, Select, Search (or Search Input), Password Input, Phone Input, Code Input (= one-time code boxes). Then **Popover** (✅ 053, built 21 Dec) · **Combobox** (type to filter, one or many values with Input Chips) · Date Input / Calendar / Date Picker · Number Input. **Calendar also needed by Ritual's habit history (real screens, 21 Dec): marked days, today, other months.**
4. **Statuses — one common source** (Augustin, 20 Dec: yes): one status list (Tone 029) used by Status Tag, Status Dot, Chip with status, Select with a status icon. Badge = counts / dots only. Test to add: status tag + filter chip + tag link side by side — clear what's clickable, Tab skips the status tag.
5. **List / List Item** (with the Item row idea; settings rows, selection, nav lists). **Real screens (21 Dec) need it most: Flick article rows, Ritual habit rows** (leading slot, title + 2-line clamp, Tags, trailing slot: thumbnail, check, ring; dividers; list section heading).
6. **Table / Data Table** ("full but simple").
7. **Foundations still open:** Font (Work ⏳ 023), bold fills / warning orange (⏳ 020), visual direction and shape loaders (⏳ 026), dark elevation on the frame (⏳ 096), overlay edge in dark (⏳ 097), icon size in Icon Buttons (⏳ 100). Gap ladder stays as is (no 20 / 40, Augustin 20 Dec). **+ real screens R1–R3** (eyebrow style, headline emphasis, tinted section surface: `backlog.md`).
8. **Layouts core (after 3–7):** Work 091–095 decided 20 Dec (N1, R1, B9, H1–H3, D2 + D3: `backlog.md`). Then build: app frame, **Overlay** (layer + scrim + elevation, shared by Dialog, Side Panel, Bottom Sheet, Popover, Lightbox), Side Navigation / Nav Item / Rail / Top Bar / Bottom Bar / Page Header, docked panels + Resize Handle, layout primitives in code (Stack, Grid, Container, App Shell, Scrollable Area). Handy tool: Pierre Karanfilovic's responsive workshop (pierrekaranfilovic.com/tools/responsive).

## Next (V1, after Essential)
- Timestamp (code) · Hover Card.
- Layouts extras: navigation tabs, Outline (on this page), Aspect Ratio, where Toolbars sit. **+ marketing pages: site header, footer, bands, content width, section spacing (real screens, 21 Dec).**
- File Upload · Metadata List · **Stat** (needed by all three real screens, 21 Dec).
- Content: Blockquote · Code · Code Block · Citation · Markdown / Rich Text View · text components in code.
- Media: Carousel (snap to start) · Lightbox.
- Command Palette (Search + Menu in a Dialog).
- List extras: swipe actions, Article Row, Section Header.
- Real screens R4–R13, R15 (`backlog.md`).

## Parked (V2)
- Power Search · Rich Text Editor · Chat (with the AI components, agent states and human gates). **+ AI marker / insight line (Flick's "Directly applicable to…", 21 Dec).**
- TV focus and D-pad patterns. Expressive shape loader. Shape morph on selection.

## Later / platform
- AI loading signature.
- Density wired into component default sizes.
- Fonts: GT Flexa alternative; size-matched backups. **Serif option per brand (Flick titles, R14).**
- **Brands in code (R14):** a second brand (Flick / Ritual orange) through the token build.
