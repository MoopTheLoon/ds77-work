# DS:77 — roadmap (24 Dec 2026)

**What we build next, in order (Augustin, 23 Dec, 00:58).** Status of each component: the roadmap sheet. Details and ideas: `backlog.md`. Where we are now: `status.md`.

**Everything is V1.** There is no "Parked for V2" list any more: those items are to do.

**Keep in mind while working (Augustin, 24 Dec):** every new or changed component already uses the same prop names, value spellings and variant names as the rest (see 6a), and its motion uses the 010 tokens with a reduced-motion version (see 6b). The full clean-up and review come at the end.

## 1. Smaller components, one by one ← now
1. ~~File Upload~~ ✅ built 23 Dec (066)
2. ~~Hover Card~~ ✅ built 23 Dec (067)
3. **Carousel (snap to start) · Lightbox** ← next
4. Command Palette (Search + Menu in a Dialog)
5. Article Row · Section Header · swipe actions
6. Outline ("On this page") · Markdown file reader
7. Real screens: ring with a value (R4), completion control (R5), Icon Button with a label (R6), image stack (R7), source icon (R8), late text rule (R9), Button with icons at both ends (R10), scrolling chip row (R12), logo strip and project card (R13), image ratios (R15)
8. Power Search
9. Shape loader · shape change on selection · Skeleton shimmer
10. Rich Text View in code: with the AI components or with code, whichever comes first

## 2. AI components
- **Simple, and following what Augustin did for Sanofi** (structure and behaviour), drawn with DS:77. He is updating the files first (Reasoning, Chain of Thought, Task List, Sources…). **Read the updated files before starting.**
- Rows "AI · …" in the sheet, then Chat, built from them. Prompt Input = CB2 (063). Also: AI insight line (Flick), AI loading signature.

## 3. Decisions waiting
- ~~See-through grey~~ ✅ decided (068, 24 Dec); apply in Figma once Foundations v0.5 is published
- Dark: things on the frame (Work 096), edge of overlays (097)
- Light tinted band for page sections (R3), buttons on it (R11)
- Icon size in Icon Buttons (100) · Bold fills, warning orange (020)
- Font (023), visual direction (026) · Button Group vs Segmented Control · Tables 14 / 16
- Year / month jump in Calendar · Italic

## 4. Layouts (second last)
- App frame, Overlay, Scrollable Area · Stack, Grid, Container
- Navigation tabs · where Toolbars sit · density in component sizes
- Website: header, footer, bands, content width, section spacing
- TV: focus and D-pad

## 5. Code (last)
- 9 of 133 documented parts are coded. Then the documentation site, the output check for agents, and brands (Flick, Ritual; a serif title option, size-matched backup fonts).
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

**6b. Motion review.** List everything that moves (menus, dialogs, sheets, tooltips, accordions, toasts, progress, hover), check it against the 010 tokens and reduced motion, and use the transitions.dev skills (Polish, Design system; github.com/Jakubantalik/transitions.dev) as a reviewer. Our tokens stay the source (their example `duration-fast` 250 ms ≠ our `sm` 150); any token change goes to Augustin first (foundations).

## 6. At the end, before the code (Augustin, 24 Dec)
**6a. Same props in Figma and code.** One naming rule so every component behaves the same in both. Scan of the 133 contracts (24 Dec) found:
- sizes spelled two ways (`sm / md / lg` and `small / medium / large`);
- "Show X" booleans named three ways (`showIcon`, `cut` for Show Cut, `prev` for Show Previous);
- states mixed (`rest` and `default`; `selected-hovered` as one state);
- hover / press / focus listed as code props (in code they come from the browser; only disabled, selected, loading, error are props);
- `tone` mixing colours with a context (`on-solid`);
- loading as `State=Loading` in Figma but a `loading` boolean in code.

Steps: naming options on a Work page (Augustin decides, e.g. `showIcon` vs "icon given") → short `spec/props.md` → a check in `npm run check` that lists what breaks it → clean-up in Figma and contracts, a few components at a time, re-checked.

**6b. Motion review.** List everything that moves (menus, dialogs, sheets, tooltips, accordions, toasts, progress, hover), check it against the 010 tokens and reduced motion, and use the transitions.dev skills (Polish, Design system; github.com/Jakubantalik/transitions.dev) as a reviewer. Our tokens stay the source (their example `duration-fast` 250 ms ≠ our `sm` 150); any token change goes to Augustin first (foundations).

## Done
Foundations v0.4, about 80 components in Figma with their contracts, text components in code (064), Tag Mono (065), File Upload (066), Hover Card (067), brief template for new chats and hand-overs (`templates/brief.md`, 23 Dec, PR #94).
