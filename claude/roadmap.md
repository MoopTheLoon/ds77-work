# DS:77 — roadmap (25 Dec 2026)

**What we build next, in order (Augustin, 23 Dec, 00:58).** Status of each component: the roadmap sheet. Details and ideas: `backlog.md`. Where we are now: `status.md`.

**Everything is V1.** There is no "Parked for V2" list any more: those items are to do.

**Keep in mind while working (Augustin, 24 Dec):** every new or changed component already uses the same prop names, value spellings and variant names as the rest (see 6a), and its motion uses the 010 tokens with a reduced-motion version (see 6b). The full clean-up and review come at the end.

## 1. Smaller components, one by one ← now
1. ~~File Upload~~ ✅ built 23 Dec (066)
2. ~~Hover Card~~ ✅ built 23 Dec (067)
3. ~~Carousel · Lightbox~~ ✅ built 24 Dec (069, 070)
4. ~~Command Palette~~ ✅ built 24 Dec (071)
5. ~~Article Row~~ ✅ built 24 Dec (073) · ~~Section Header~~ ✅ built 24 Dec (074) · ~~swipe actions~~ ✅ built 24 Dec (075)
6. ~~Outline · Markdown Reader~~ ✅ built 25 Dec (076, 077)
7. ~~Real screens (R4 to R15)~~ ✅ built 25 Dec (078, 079)
8. ~~Test pages: old ones on the newer components, five new ones, Flick, Ritual, moop.studio~~ ✅ 25 Dec. Keep them up to date with each new component.
9. ~~Floating button~~ ✅ built 25 Dec (081)
10. ~~Pagination and Table~~ ✅ built 25 Dec (083)

**AI (section 2) ✅ done 26 Dec. ← next:**

11. ~~Power Search~~ ✅ built 26 Dec (091)
12. ~~Skeleton shimmer~~ ✅ built 26 Dec (092). Parked by Augustin, 26 Dec: shape change on selection (AI Label built since, 096) (the shape loader moved to 6d, with the visual direction, Augustin, 26 Dec)
13. Rich Text View in code: with the AI components or with code, whichever comes first

## 2. AI components
- **Simple, and following what Augustin did for Sanofi** (structure and behaviour), drawn with DS:77. **Files updated 25 Dec, read:** `research/sanofi-update-25dec.md`. **Three groups: ~~1 conversation~~ ✅ 084 · ~~2 reasoning and sources~~ ✅ 088 · ~~3 cards~~ ✅ 089, not needed: our Card and our parts.** Question: ✅ 090.
- Rows "AI · …" in the sheet, then Chat, built from them. Prompt Input = CB2 (063). ~~AI insight line (Flick)~~ ✅ 093. Also: AI loading sign, with the visual direction (6d).

## 3. Decisions waiting
**Order (Augustin, 26 Dec, 11:37): first the components left, the open decisions and the parked points, then Layouts.** Cards on the grey frame in dark go with Layouts.
- ~~Components left before Layouts: AI answer versions and model choice, Tool Call detail, Chat, AI insight line~~ ✅ 093. **Components to design before Layouts: none left. Open decisions now, first the icon size in Icon Buttons.**
- ~~Tinted band, Button Group vs Segmented Control, Tables 16, month jump, italic, visual direction~~ ✅ 094.
- ~~Second round of points: month view, AI Label, vertical tabs, dark Toast, warning orange (stays)~~ ✅ 096.
- ~~Font of the text (023)~~ ✅ Geist stays (097).
- **Open:** icons without 16 (097, replaces 100), switch "Icons" on the test page. The one list: the roadmap document.

## 4. Layouts (second last)
- Dark: things on the frame (Work 096), with **cards on the grey frame: same grey in dark; Augustin sees an elevation problem, shadow or border (25 Dec)**, edge of overlays (097). Moved here by Augustin, 26 Dec.
- **Every layout is designed for phone, tablet, desktop and TV from the start (Augustin, 26 Dec).**
- App frame, Overlay, Scrollable Area · Stack, Grid, Container
- Navigation tabs (a tab that opens our Menu ✅ 080) · where Toolbars sit · density in component sizes
- Website: header, footer, bands, content width, section spacing
- **TV (part of Layouts, Augustin, 26 Dec):** focus and D-pad, safe margins, text and target sizes, page layouts, which components work on TV. TV breakpoint and density are foundations: propose, then wait.
- **Mobile:** phone and tablet page layouts, web and apps; notch, system bars, keyboard, landscape.
- **Phones (Augustin, 25 Dec):** go through every component and every test page on a phone. Seen so far: the row menu of a task goes on its own line (Project), title buttons wrap one by one (Editor, Booking), the settings at the top of the test pages take four lines, tables, two-month calendar.

## 5. Code (last)
- 9 of 176 documented parts are coded. Then the documentation site, the output check for agents, and brands (Flick, Ritual; a serif title option, size-matched backup fonts).
- **"Uses" / "Used by" in every contract** (23 Dec, from hvpandya.com): filled by the contract script, never by hand (Dialog uses Panel Header; Panel Header is used by Dialog, Side Panel, Bottom Sheet). Tells agents what a component is made of, and tells us which contracts to re-check when a component changes. Can be done any time before the code.
- **Check everything that uses a changed part** (23 Dec, from "Meet the agent team behind our design system": their tests passed while a change removed 64 px from every existing sidebar). Needs "Used by". Before merging a change to a shared part (Panel Header, Button Part, `.Field End`…): list every component that uses it, screenshot each one in Figma; in code, later, a visual comparison of every story. Part of the check, not a new rule.
- **Code Connect** (23 Dec, Figma's "AI coding agents" guide): each component gets its Code Connect link when it is coded (Figma component ↔ React component, props mapped from the contract's Figma names), so agents reading Figma use our code instead of rebuilding it. Figma cites Coinbase: better adherence, ~22.5 % fewer tokens. **Comes after 6a:** once names and values match one rule, each mapping is mechanical (generated from the contract, no per-component translation).

## 6. At the end, before the code (Augustin, 24 Dec)
**6a. Same props in Figma and code.** One naming rule so every component behaves the same in both, **and so Code Connect mappings can be generated from the contracts** (Augustin, 24 Dec). Scan of the 133 contracts (24 Dec) found:
- sizes spelled two ways (`sm / md / lg` and `small / medium / large`);
- "Show X" booleans named three ways (`showIcon`, `cut` for Show Cut, `prev` for Show Previous);
- states mixed (`rest` and `default`; `selected-hovered` as one state);
- hover / press / focus listed as code props (in code they come from the browser; only disabled, selected, loading, error are props);
- `tone` mixing colours with a context (`on-solid`);
- loading as `State=Loading` in Figma but a `loading` boolean in code.

Steps: naming options on a Work page (Augustin decides, e.g. `showIcon` vs "icon given") → short `spec/props.md` → a check in `npm run check` that lists what breaks it → clean-up in Figma and contracts, a few components at a time, re-checked → Code Connect generated from the contracts.

**6c. More expressive components (Augustin, 25 Dec).** Which ones, and how. Few moments, never on everyday controls; expressive motion tokens (010), reduced motion always. First ideas, to test live on the test page:
- **Done moments:** Checkbox, done button, Switch: the check draws itself, a small bounce. Toast success: the icon pops in.
- **Loading:** Spinner with changing shapes, ~~Skeleton shimmer~~ ✅ 092, an AI thinking sign of our own.
- **Selection:** ⏸ parked (Augustin, 26 Dec). Toggle Button, Segmented Control, Chip: the corners change shape when on.
- **Big moments:** Empty State with a drawing, Progress Circle that celebrates 100 %, Stepper finish, a Ritual streak.
- **Marketing:** Carousel, Logo Strip, big titles with GT Flexa, coloured Cards and Sections.
- Goes with the visual direction and its shapes (6d).

**6b. Motion review.** List everything that moves (menus, dialogs, sheets, tooltips, accordions, toasts, progress, hover), check it against the 010 tokens and reduced motion, and use the transitions.dev skills (Polish, Design system; github.com/Jakubantalik/transitions.dev) as a reviewer. Our tokens stay the source (their example `duration-fast` 250 ms ≠ our `sm` 150); any token change goes to Augustin first (foundations).

**6d. Visual direction (Work 026), before 6c.** Decide the direction, build the set of shapes, then the **shape loader** (grouped here by Augustin, 26 Dec), illustrated empty states, AI thinking sign. Ideas: `research/visual-direction.md`.

## Done
Foundations v0.5, about 80 components in Figma with their contracts, text components in code (064), Tag Mono (065), File Upload (066), Hover Card (067), see-through grey (068), Carousel (069), Lightbox (070), Command Palette (071), hover on pictures (072), Article Row + Source Icon (073), Section Header (074), Swipe Actions (075), Outline (076), Markdown Reader (077), Chip Row, Media Item, Logo Strip (078), Image Group and ring options (079), Floating button (081), brief template for new chats and hand-overs (`templates/brief.md`, 23 Dec, PR #94).
