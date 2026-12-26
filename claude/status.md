# DS:77 — status (26 Dec 2026)

**Rules and decisions: `decisions/README.md` (001–097). Read it before changing anything.** Order of work: `roadmap.md`. Kept for later: `backlog.md`. Status of every component: the roadmap sheet (https://claude.ai/artifact/QK3Guf8eLsa2FZtFHSz6rb). This file: where we are, how we work, what we learned. **Updated after each subject.**

## ▶ Now
- **Done 22 Dec:** the whole 21 Dec review (059–063), then **text components (064)**: text 14 / 16 / 18 by place, one heading scale everywhere (32 to 14, corrected 23 Dec), `caption` removed, Rich Text View and Blockquote sizes, Page Header 24, Link / Inline Code / Keyboard Key / Blockquote / Text List / Visually Hidden in code.
- **Tag Mono (065) built.** PR #92 and #93 merged.
- **Components is published** (Augustin, 26 Dec). Status Dot and other sets changed since: publish again at the next round.
- **064 closed.** Tables stay at 14; a 16 size waits for a real case.
- **Order (Augustin, 23 Dec):** smaller components one by one → AI (after he updates the Sanofi files) → waiting decisions → Layouts → code last. See `roadmap.md`.
- **File Upload (066) built** in Figma (page `554:866`), test page, contracts, PR #95 merged.
- **Hover Card (067) built** in Figma, test page, contract, `ds77` PR open.
- **See-through grey (068) done** in Foundations (v0.5 published), Components, contracts, test page. `ds77` #94 and #96 merged; #97 merged.
- Test page, Moop Studio: tags = Tag Mono, Small, Blue (24 Dec). Open it from Real screens.
- Foundations v0.4 is published (checked 23 Dec).
- **Carousel (069) and Lightbox (070) built** in Figma, test page, contracts, `ds77` #98 merged.
- **Command Palette (071) built** in Figma, test page, contracts; **layer behind Dialog, Side Panel, Bottom Sheet fixed** (opacity was applied twice). `ds77` PR #99.
- **Hover on pictures (072) closed:** Foundations v0.6 published, Components updated, `ds77` #100 merged (24 Dec).
- **Article Row (073) and Source Icon built** in Figma, test page, contracts. `ds77` PR #101.
- **Section Header (074) built** in Figma, test page, contract; Carousel uses it. `ds77` #102 merged.
- **Swipe Actions (075) built** in Figma, test page, contracts; avatar tooltip rule. `ds77` #103 merged.
- Avatar Group Small, 20 px to click (AA asks 24): parked, keep as is.
- **Outline (076) and Markdown Reader (077) built** in Figma, test page, contracts. `ds77` #104 merged.
- **Fixed 25 Dec, test page only:** in Markdown, a quote had no space above it, and table rows with two lines were too tight (now 8 above and below; one-line rows stay 40).
- **Chip Row, Media Item, Logo Strip, Image Fit (078) built** in Figma, test page, contracts. `ds77` #105 merged. Never use a container query on the test page: it freezes.
- **Last real-screen parts (079) built** in Figma, test page, contracts. `ds77` PR #106 merged. Validated by Augustin 25 Dec, moved to their place on the test page.
- **Test page (25 Dec):** clicks took 1.3 s because of grids inside grids; now plain stacking, 2 ms. Never put the component list back in a grid. **"To validate" is always the first group:** new things go there, and move to their place after his yes. Flick, Ritual and moop.studio updated.
- **Sanofi files read** (Table, Pagination, AI): `research/sanofi-update-25dec.md`.
- **Test pages, second round (25 Dec):** top menu = Examples · Real screens (two tabs that open our Menu) · Components · Foundations. New pages: Dashboard, People, Files, Booking, Blog article; new screens: Flick Library, Ritual New habit. Older pages use the newer parts. Live parts for pages: `window.X` (combobox, calendar, number, carousel, lightbox, hover card, file upload, editor, comment box).
- **Rules (080):** Banner place, tab that opens a menu (two behaviours), Bottom Bar 2 to 4. `ds77` PR #107 merged.
- Flick and Ritual use the real Bottom Bar (25 Dec). Never draw a look-alike in the app screens.
- **Floating button (081) built** in Figma, test page (also live on the Blog article page), contracts. `ds77` PR #107 merged.
- **Augustin's Figma comments (25 Dec, 14 of them).** Done: focus corners (Nav Item, List Item, Table Header Cell), Page Header height, no "Material" in examples, 32 around every set and one column per state, Timestamp, Table Message Row on Empty State + new Table Loading Row `622:30938`. Then his answers (19:15): Swipe Actions grey, error message under the Rich Text Editor, Primitives pages removed: done, `ds77` PR open. Then (19:46): **control heights (082)** done in Foundations, v0.7 published, `ds77` #109 merged, Floating Button heights bound; **Floating Button** `618:4273` is its own page `625:756`, and the Bottom Bar uses it. His comments are not resolved: he does it.
- **Pagination and Table (083) built** in Figma (pages `414:738`, `478:2898`), test page (in their place; To validate is empty), 8 contracts. `ds77` PR #110 merged.
- **Parked:** cards on the grey frame in dark (elevation, with Work 096 / 097).
- **AI, the conversation (084) built** in Figma (category AI, pages `638:1422` to `638:1426`), test page (group AI), 4 contracts. `ds77` PR open, branch `ai-conversation`, waits for his merge.
- **Review of 22:56.** Done on both, in PR #111: file error calmer, AI text 14 by default, suggestion icons, back to latest 40, Nav Item moved to the Side Navigation page (like Menu Item). Test page: disabled Switch now drawn like Figma (it was not; he spotted it).
- **Meter merged into Progress Bar (085)**: Figma, contracts, PR #111. Meter page removed (Figma version "Before: Meter merged…").
- **Floating Button Extra Small 40 (086) built**: Figma, test page, contracts, PR #111. Used by Carousel On Pictures and Back to latest.
- **Header padding (087, version D) built**: Panel Header, Page Header, Dialog, Side Panel, Popover, Bottom Sheet, in Figma, test page (measured), contracts. **PR #111 is complete (084 to 087), waits for his merge.** To validate is empty.
- **Keyboard fix (26 Dec):** in Dialog, Side Panel, Bottom Sheet, content that scrolls is a Tab stop. Test page and contracts, PR #111. Nothing in Figma.
- **AI, reasoning and sources (088) built (26 Dec)** in Figma (pages Reasoning `663:1838`, Sources `663:1839`; sets Reasoning `664:227`, Reasoning Activity `664:70`, .Reasoning Status `664:31`, Plan `664:232`, Sources Button `665:536`, Source Row `665:689`, Source List `666:92`), test page (group AI), contracts, PR #111. AI Message: Show Reasoning, Show Status, Show Sources, Show Source List. Prompt Input: Show Length, State Full. Status Tag: Static Hovered and Focused. Accordion: 8, rounded hover in Boxed. **PR #111 holds 084 to 088, waits for his merge.** To validate is empty.
- **Before proposing a change to an existing component, read "Rejected" in its decision** (Accordion hover, 26 Dec).
- **#111 merged by him (26 Dec).** **Card Look (Raised, Flat, Outline), Button / Surface (`668:1584`), approval example in Conversation (089) built** in Figma, test page, contracts, PR #112 merged. No AI cards.
- **Glow, question, capitals (090) built (26 Dec)** in Figma (`opacity/halo` in Foundations, Status Dot, Conversation: Asking a question `669:7500` light, `669:7807` dark), test page, contracts. `ds77` PR #113 merged. Foundations v0.8 published, Halo layer `441:11` linked to `opacity/halo`. To validate is empty.
- **Power Search (091) built (26 Dec)** in Figma (page `674:3547`; sets Power Search `674:4129`, Power Search Filter `674:3744`, Power Search Condition `674:4178`; examples light and dark), test page (after Combobox), 3 contracts. `ds77` PR #114 merged. **Chip hover (11:17):** the original Chip rule stays, Power Search follows it; Input Chip hover on the × only. PR #115 merged.
- **Loading light (092) built (26 Dec):** Skeleton, "Thinking…" (AI Message, Running) and the first line of Reasoning (new Show Icon), no Spinner. Figma example `679:1734`, test page (Skeleton, AI messages), contracts, `spec/foundations/motion.md`. `ds77` PR #116 merged, PR #117 (Reasoning) merged, then he publishes Components (091 and 092). To validate is empty. 
- **Last AI pieces (093) built (26 Dec):** AI Message `Show Versions`, Reasoning example "Tool Detail", Conversation example "Giving advice"; test page (AI messages, Reasoning). `ds77` PR #118 merged, Components published (091 to 093).
- **Points decided (094) built (26 Dec)** in Figma, test page, contracts, spec (new `visual-direction.md`). `ds77` PR #119 merged, Foundations v0.9 published, drawings linked to `background/illustration/*` in Figma (26 Dec, 18:05). `ds77` PR #121 merged.
- **Second round (096) built and merged (26 Dec).** **097:** today in Calendar History like in Calendar, Geist stays. `ds77` PR #123 waits for Augustin, then **Augustin publishes Components once** (094, the linked drawings, 096 and 097 together). Open: icons without 16, switch "Icons" on the test page (Today / A / B, side by side in "To validate"; A is Claude's pick). No token changed yet. Then Layouts.
- **Fewer raw values (095) built (26 Dec)** in Foundations, spec, tokens. `ds77` #119 and #120 merged, **Foundations v0.9 published** (26 Dec, 17:56). Test page refreshed.
- **moop.studio page:** pictures and logos come from his site, typed title, sections that rise, light / dark menu.
- He still has to accept the Foundations update inside the Components file.

## How we work
- **One conversation for components** (Augustin, 22 Dec), one subject at a time, simple words.
- **Loop:** options on the coded test page → Augustin picks → build on both (Figma and test page) → contract, CHANGELOG, `spec/` → `ds77` PR → decision file, index, roadmap sheet, this file → `ds77-work` PR.
- **Ask first:** no fix or foundation change without his yes.
- One open `ds77` PR at a time, new branch from `main`; check the PR state first. He merges `ds77`; Claude opens and merges `ds77-work`. Never merge or delete the two `archive/` branches.
- `save_file_version` before and after big Figma changes. Figma libraries: he publishes.
- Artifacts are "updated", never "published".

## Figma files
- **Foundations** `QdODH7YcuqpaMDzEDl7W7c` · **Components** `ty3Fwi2hB6jFyPx0oZDhOK` · **Work** `Owp6O1xEygX6h6znxjHyvX` (✅ pages before separator `110:27019`, ⏳ after) · Material 3 kit (reference) `j2f4Z1QuFdlI4ITavjjTjr`.
- **Release notes:** Components `2:126` (one note, stops at 19 Dec), Foundations `3:1601` (v0.4 `195:2`).
- **Ids (25 Dec):** Floating Button page `625:756`, set `618:4273` · Image Group Item `610:3678`, Image Group `610:3742` (Image page) · Progress Circle / Steps `610:713` · Labelled Icon Button `610:3624` (Icon Button page) · Chip Row `604:369` (Chip page) · Media Item page `606:2`, set `606:116` · Logo Strip page `606:236`, set `606:428`, Logo `606:256` · Outline page `598:2`: Item `598:67`, Outline `598:68`, Mark `598:94`, Marks `598:135`, Bar `598:164` · Markdown Reader page `599:68`, set `599:399`.
- **Ids (24 Dec):** Swipe Actions page `594:118`, set `594:455`, Swipe Action `594:187` · Section Header page `591:2`, set `591:270` · Article Row page `586:2`, set `586:1420`, Source Icon `586:15` · Command Palette page `573:2`, set `575:529`, Command Item `573:114`, Command Heading `573:3` · Carousel page `566:2`, set `566:713` · Lightbox page `567:2`, set `567:124`, Lightbox Thumbnail `567:32`.
- **Ids (23 Dec):** Hover Card page `560:2`, set `560:49` · File Upload page `554:866`: File Upload `555:468`, Drop Area `555:210`, File Item `554:1053`, File Icon `554:879`, File Thumbnail `554:885`.
- **Ids (22 Dec):** Rich Text View set `541:23374` · Blockquote `528:880` · Page Header `469:2899` · Code page `473:7` (Inline Code `509:16`, Code Block `473:2921`) · Citation `509:89` · Rich Text Editor `498:568`, Comment Box `498:694` · Chip `316:422` · Combobox `475:3603` · Menu Footer `528:3985` · Calendar Day `476:2981`, Calendar `476:2982`, Date Picker `477:3161`.
- **Components ids (20 Dec):** Status Dot page `441:2`, set `441:14` · Avatar `270:15558` (`Show Presence#442:0`) · Segmented Control page `442:3680` (Item `442:3849`, Control `442:3880`) · Tab set `354:239` (`Show Chevron#442:774`) · Field Label `443:319` (Shared `96:2`) · Input Group page `443:523` (`.Add-on` `443:860`, Input Group `443:1287`) · Slider page `444:2`, set `444:328` · `.Bar` `369:45` · Spinner `167:59` · Progress Circle `369:278`.
- **Components ids (19 Dec):** Accordion page `414:2` (Accordion Item `414:483`, 72 variants; Accordion `414:541`; Examples `414:542` / `414:600`) · Pagination page `414:738`, set `414:803` · Stepper page `415:2` (Step `415:91`, Stepper `415:177`) · Toolbar page `415:324`, set `415:410` · Backdrops (named `Backdrop`, bottom layer) `409:2` (Icon Button Subtle), `409:3` (Link), `409:4` (Spinner), `409:5` (Keyboard Key) · Side Panel page `396:146`, set `396:148` · Bottom Sheet page `396:147`, set `396:191` · Banner set `378:64` · Badge page `317:2` · Avatar page `270:2` · Tooltip `325:20133`, Rich Tooltip `325:20140` · Panel Header set `362:8` · Dialog set `362:67` · Progress Bar `369:62` (Small Top variant `369:46`) · Toggle Button Subtle `75:7395` · Icon Toggle Button Subtle `75:4823` · Icon Button Outline `52:5426` · Divider `354:288` · Menu `172:2245`.
- **Segmented Bar (19 Dec):** `.Segment` `421:707`, `.Segmented Bar` `421:708` (Progress Bar page); used by Stepper Compact and `.Strength Meter` `93:66` (Tone mode per level).

## Coded test pages
- https://claude.ai/artifact/C6ordhnf1eGj2chXyiu5db — Workspace, Sign up, All components, Foundations; Theme / Density / Shape switches. Local copy: `/home/claude/testpages/` (`index.html`, `ds77.css`, `avatar-photo.jpg`); checks: page errors 0, every block filled, before each update.
- **Augustin also edits the page through the agent inside the artifact.** Before each publish: `list_files` (or read) the live version, work from it, keep his edits. Refused as "would undo recent changes" but intended → `base_version` + "!".
- **Everything learned there is in `claude/test-pages-findings.md`.** Test pages feed the build.
- **Helpers such as `SD` live in their own block:** an error there stops everything after it (26 Dec). Check page errors after each change.
- **The page script is one block `{ … }`:** `$`, `$$`, `I` live inside it. New code goes before the block's closing `}` (after `route();radii();…`), never after it ("$ is not defined", 19 Dec).
- Helper names in the page script are global: no reuse (`ST`, `TONES`, `STG`, `STONES`, `STATUSES`, `STGD`, `PB`, `RC`, `SC`, `C`, `D`, `TI`, `ES`, `TOAST`, `BN`, `L`, `SAMPLES`, `SPD`, `NAMES`, `placeTip`). **CSS class names clash too: `.side`, `.sheet`, `.box`, `.pb` already exist** (sheets use `.spnl` / `.bsht`; boxed accordion `.acc.bx`). Visually hidden text = `.vh`; overlay shadow = `var(--sh-overlay)`. No `arguments` in arrow functions. Never a MutationObserver that changes what it observes.
- Classes: `.card2`, `.scard`, `dialog.dlg` (+ `.spnl`, `.bsht`, `.float`, `.full`, `.hdl`), `.pb`, `.prg`, `.pring`, `.es`, `.toast(s)`, `.bnr`, `.tab`, `.lt`, `.gtip`, `.tip` / `.rtip` + `.fx`, **`.acc` (`.div` / `.bx` / `.con`, `.lg`, `.st`), `.pg` / `.pgc`, `.stp` / `.stv` / `.mk`, `.tbar` (`.fl`) — block `#navdemo`**; **20 Dec: `.sdot`, `.pres`, `.sgc`, `.tabs.scroll`, `.tabsar`, `.fdl`, `.igr`, `.ao`, `.sld`, `.cmrow`, `.menu.ctx`, `.pcs`; Spinner and Progress Circle are drawn as SVG arcs by a script (`.spin` gets an `<svg>`, `.pring` is replaced) — blocks `#sddemo` … `#cmdemo`. The global `$` takes one argument (no root): use `el.querySelector`. CSS added near the top loses to later rules of the same weight: double the class (`.spin.spin`).** **Arcs: draw each one as its own SVG path (`A` command), never with `stroke-dashoffset` (Safari drew part of the track missing, 20 Dec).**
- `AV()` makes a `<button>` by default; `TAG(label,{href})` = clickable tag; `MI({val:0})` writes no `data-val`.

## Code
- `ds77`: `npm run check` = contract lint, token types, contrast, React tests. `packages/react`: 9 text components, 27 tests.
- Contracts: `components/<name>/contract.json` + `tools/contracts/`. A Figma change = contract updated in the same session.
- Tokens: edit `tokens/src/figma-export.json` to match Figma, then `npm --prefix tokens run build`.

## Learned
- **An auto-layout frame that hugs is never narrower than its widest child**, even with a negative gap. To let icons go 8 past an edge: a fixed frame 8 narrower, not clipped, children aligned to the other side (26 Dec).
- **`descriptionMarkdown` can be empty when `description` is not:** check before writing over it (26 Dec).
- **A nested instance keeps its component's own Tone mode:** set the mode on the instance too (Progress Circle in the length ring, 26 Dec).
- **A general `:focus-visible {position: relative}` moves anything placed with `fixed` or `absolute` (25 Dec):** give it its position back on focus.
- **Test page:** `.chat .log ol` styles every list inside a conversation, and `.cxm` is the context menu: check names before adding (26 Dec).
- **Test page:** in a comparison, measure each version before showing it (the Boxed accordion stayed at 0 in all three columns, 26 Dec).
- **Test page:** no container query on a preview box with a grid inside (the page took 23 s to load, 24 Dec). Check speed with `/tmp/perf2.py`-style runs; the first second is always slow.
- **`findOne` by layer name can catch a layer inside a nested instance** (Link has a "Label"): skip instance children (24 Dec).
- **Test page: never use `a`, `b`, `c` as variant class names** (`.b` is our Button): use a prefix (24 Dec, twice).
- **A colour token that is already see-through (scrim) must not get a layer opacity on top (24 Dec).**
- **Hidden layers of an instance are not found by a script (24 Dec):** show them, change them, hide them again.
- **Editing something inside a slot of an instance changes the ids of what is in it (24 Dec):** find the layer again after each change. Uploading pictures to Figma is blocked by the session network: use accent colours in examples.
- **State layer or ring looks too short after a build (23 Dec):** it was sized before the row hugged its content. Set its size again at the end.
- **Setting `Type` on a nested instance failed in a slot:** swap the whole part with the `Media` property instead, then set its text.
- **GT Flexa (22 Dec):** the plugin can't load it, so a style in GT Flexa can't be applied. Same look: set Geist Medium, write the text, then bind `fontSize`, `lineHeight`, `letterSpacing`, `fontFamily` with `setRangeBoundVariable` (family last). Text can't be edited after that.
- **GT Flexa Mono in a label that hugs or truncates (23 Dec):** Figma can't re-measure it. Put it in Geist Mono first (same letter width), let it hug, turn truncation back on, then bind the family. Example instances: set their text while the main component is in Geist Mono, then bind.
- **Combining as variants** changes property keys; a component already used elsewhere keeps its instances. A bound paint can show black or grey: give it the colour from `resolveForConsumer`.
- **Before removing a style or variable:** move every use first, in Work too, then delete.
- **Claude can't publish Figma libraries; Claude doesn't merge `ds77` PRs** (it does merge its own `ds77-work` PRs, 21 Dec). The test-page artifact is "updated", never "published".
- Claude's Figma connection can't load local fonts (GT Flexa, Open Sauce One), rename files, or copy layers between files. Only move Work pages that need moving.
- Image fills don't travel between files. A blocked Figma image download: screenshot a temporary rectangle filled with it.
- Never find or delete Work pages by number prefix only; pick the next free number from the page list.
- New or hidden variables / styles can't be imported until published. Components can't be imported into the Work file.
- Figma plan limit: 10 modes per collection.
- A text layer can be bound to a string variable (icon by mode); cloning keeps the binding.
- A component can carry a variable mode; set it on each variant, not only the set; nested parts without a mode inherit. Page variable modes change what a page shows. **A phone example needs the `base` Breakpoint mode on its frame, or widths bound to `size/dialog/*` stay at the page's breakpoint.**
- Instance swap: one default for every variant. Slot: each variant keeps its own default. `createSlot()` appends to the component root.
- **Slots in variant sets:** keep the first variant's key, point the others with `componentPropertyReferences = {slotContentId: key}`, delete extra slot properties. Always set `slotContentId` and `visible` together. The slot property takes the layer's name; `editComponentProperty` refuses slot properties. **Cloning a variant turns its slots into plain frames.** **19 Dec: building every variant with its own `createSlot()` named the same, then `combineAsVariants`, gives one shared slot property directly (Accordion Item, 72 variants).**
- **Components built by script: after `resize()` set `primaryAxisSizingMode = 'AUTO'` again (and `counterAxisSizingMode`), or the variant stays at the resize height and hides its slot (Accordion, Stepper, 19 Dec).** Frames made by `createAutoLayout` clip: set `clipsContent = false` when a focus ring sits outside.
- Renaming a variant value changes every contract that nests the component: re-extract them. New variants can copy an existing variant's bindings. **Variant option order follows creation order; `insertChild` on variants needs every font in the set loaded.**
- **Laying out big sets:** sort children by the axes (default first), place rows yourself; centre each variant in its row.
- Preferred values (swap / slot) only show in other files for published components.
- Component properties can't be bound to text inside a nested instance: expose it. `componentPropertyReferences` only after append. **Nested instances inside a slot of an instance keep the component's name (`Accordion Item`), not the variant name: find them by `mainComponent.parent.id`.**
- Native arcs: `arcData`; ring = fill + `innerRadius`.
- Figma can't show a layer only when another is hidden; can't cut a hole in a parent; can't restack siblings by state.
- Adding a State axis to a static set: rename, clone per state, re-link labels, absolute state layers.
- `findOne` / `findAll` skip text in nested instances unless `figma.skipInvisibleInstanceChildren = false`.
- **Work drawing helpers (20 Dec):** `/home/claude/lay/lib.js` (variables, styles, mkPage, layer = absolute rect with node opacity: a bound paint ignores paint opacity). After `resize()` on an auto-layout frame, set `primaryAxisSizingMode = 'AUTO'` again or it stays at the resize size (buttons, dialogs clipped). Dark mock: `setExplicitVariableModeForCollection` with the library Color collection works in Work.
- **Work drawing helpers:** a new Work page = clone the 082 root (`354:212`) and option frame (`354:235`), clear the holder, fill it; after `resize()` on an auto-layout item set `primaryAxisSizingMode = 'AUTO'` again or labels get squeezed (085).
- Frames created by a script land on the current page; `resize()` resets sizing modes to FIXED (resize first). Wrap rows: `counterAxisSizingMode = 'AUTO'` after resize.
- Gap tokens: 3xs 2 · 2xs 4 · xs 8 · sm 12 · md 16 · lg 24 · xl 32. Inset: xs 4 · sm 8 · md 12 · lg 16 · xl 24 · 2xl 32. Radius: sm 4 · md 8 · lg 12.
- Close button on a text line: 20 × 20 frame, `clipsContent = false`, 32 button at −6 / −6. Concentric radius doesn't fit a hanging close button (keep md).
- **Text truncation in Figma:** set `textTruncation = 'ENDING'` before `maxLines`, or `maxLines` stays 1. Rich text in an instance override works (`setRangeTextStyleIdAsync`).
- **One page re-stack script:** sort top-level frames by y, group frames that overlap vertically (a backdrop behind a set) into one block, place blocks 128 apart, left edge 0. **Set padding:** shift variants so the smallest x / y = 32, move the set the other way so nothing moves on the page, resize to content + 32. Auto-layout sets: set their padding to 32 instead.
- **On Solid backdrop script (19 Dec):** move On Solid rows last with 64 before them, backdrop frame = full set width × (rows + 32 each side), `background/brand/solid` (key dc9943d4a40c2235b9b4008df5fe8bf07230b2ea), inserted under the set, locked; then re-stack the page.
- **Foundations check:** export with `tokens/scripts/figma-export.js` (87 KB, too big to return) → return an FNV hash of each collection's sorted JSON rows instead and compare with the same hash in Python.
- Library variables by name: `teamLibrary.getAvailableLibraryVariableCollectionsAsync` → `getVariablesInLibraryCollectionAsync` → `importVariableByKeyAsync`. Text style keys: `label/sm` c5831134a38269a38b1f3aa413c0e62951927bea, `label/md` 339ce75afcb40e4710a7fe42ed9ebd41e518ddd4, `label/lg` a467031dbc23ed1e37722d9408d91462e971e4bb, `body/xs` 11a0750a6b0c51ef4d88954456eec6fcf97ba0d6, `body/sm/default` ad7b3e65547a6e969b40cce98414f4633caa848d, `body/sm/strong` cad1331e67af3461cde78a70169c662664ad287d, `body/md/default` cd42707ad3669e8fd3552f83052bdc7e0b7a7268, `body/md/strong` ec6f5ea74b4721a9f51fe3013cbea05ddb59699c, `title/lg` 10b749c4c83b9664712d302401500ba5cbdb65b5, `title/md` 82b9f062b94a10ef97d84df3f77a9ef3cdf36aaf, `link/sm/default` 56c1ef5841f4e378cb6bbc0e22479b1d57b4ca19. Effects: `elevation/raised` c930022a7f94483709f2c3c48406b9ca628fd72b, `elevation/overlay` 504b689cfc32bf5d7e9dcb54e613704bed9100d8, `elevation/lifted` 1bba1b442c60d5ecd39eae602e60a404672d0330. Surface default var key 6a409e88b988d013c29ac56f645fdf8571712212.
- Component ids: Icon `4:30`, Icon Tile `354:657`, Link `210:509`, Button Solid `52:8422` (variant `5:1027`), Default `52:8423` (`5:1187`), Outline `52:8424`, Subtle `52:8425`, Icon Button Subtle `52:8068`, Tag `310:1194`, Avatar `270:15558`, Panel Header `362:8`.
- Material Symbols Rounded Light; filled = `variationSettings FILL 1`.
- Cloned variants lose property references: re-link. `combineAsVariants` can scramble positions.
- Hug + max width + ellipsis: root hugs with `maxWidth`, label FILL, `textTruncation`, `maxLines`.
- Plugin API components: `strokesIncludedInLayout = false`. A bound paint ignores `.opacity`.
- Backups: `save_file_version` (title + description) before big updates. A failed run rolls back entirely.
- Contract extraction: ≤ 64 KB, padded to ~63 KB; filter the page loop to the right page ids; drop slot-content rows (rows under `Content/`, `Items/`, `Steps/`; not Items/ for Avatar Group); `findings` are strings; **`write` rewrites every extract in the folder: one folder per run**; new contracts: `write` first, then add the hand parts (status, version, purpose, decisions, props, rules, never, a11y, useInstead, open) with a script, then `check` + `lint`; `never` only with props the contract lists.
- Tooltip placement in code: one function for all (flip above → below, then clamp 8 from the edge, `position: fixed`). `@media (hover: none)` hides plain tooltips on touch.
- GitHub: REST only (`gh pr list` uses GraphQL: use `gh api "repos/MoopTheLoon/ds77/pulls?state=open"`); force-push / reset / branch deletion blocked. `--jq '"\(.number) \(.html_url)"'`. Check a PR is open before pushing to it.
- Project docs: replaced whole; `project_write` refuses unless the current text is in context (read it first, or the last write was yours); `local_path` works; keep the local copy for the next rewrite.
