# DS:77 — status (20 Dec 2026, 14:20)

**All decisions and rules: `decisions/README.md` (index, updated 20 Dec 14:15). Read it before changing anything.**
**What's next, in tiers Essential / Next / Parked (V2): `claude/roadmap.md`. Status of every component and foundation: `claude/components-status.md`. Everything kept for later (to-dos, open decisions, review notes, real-screen gaps, inspirations): `claude/backlog.md`. Every source and what we took: `research/sources.md`.** (These four replace `components-roadmap.md`, 21 Dec.) This file only says where we are now and what we learned.

## ▶ Project tidy run (21 Dec, 03:30) — done
- **Every Project doc copied to `ds77-work`** (84 docs, same paths): ds77-work PR #1 (untouched copy, merged), then PR #2 (this tidy run).
- **Roadmap split:** `components-roadmap.md` → `roadmap.md` (tiers, order) · `components-status.md` (tables) · `backlog.md` (everything else). Stale items fixed: Popover is built (053), accordion hover decided (Work ✅ 098, PR #74), backup paths now `Desktop/En cours/Apps/DS77`.
- **`research/sources.md` started:** every source → what we took → which decision. New rule: a source that feeds a decision gets a line there in the same session.
- **New rule (Augustin, 21 Dec):** Claude opens **and merges** its own `ds77-work` PRs (054 amended). `ds77` stays Augustin's to merge.

## ▶ Files and org (21 Dec, 02:30) — decision 054
- **Where things live:** Project = why (decisions, drafts, research, sources, roadmap) · `ds77-work` (private GitHub) = history + backup of every Project doc · `ds77` = truth (`spec/`, contracts, tokens) + code · Figma = design (Work = tests).
- **Repo PR #77** (branch `spec-folder`): `docs/foundations` → `spec/foundations` (updated to 052), `spec/components.md`, `spec/figma.md`, `spec/README.md`, `spec/recipes.md`. Check green.
- **New rules:** a decision updates its `spec/` file or contract in the same session. **At the end of each session that changes Project docs, push them to `ds77-work`** (`add_repo MoopTheLoon/ds77-work push`, same paths, one branch + PR, Claude merges it: `gh api -X PUT repos/MoopTheLoon/ds77-work/pulls/<n>/merge`).
- The Mac pulls both repos daily (steps in `backlog.md`).

## ▶ Note for the Files / Org conversation (21 Dec, 02:10)
- **`.claude/` removed from `ds77` main (PR #76, merged).** It held 10 helper skills + 14 notes copied from `murphytrueman/design-system-ops` (MIT, with its licence). Nothing used them. Don't add them back.
- **Branch `archive/design-system-ops-helpers` in `ds77` is an archive, not a leftover:** keep it when tidying branches (or move it into `ds77-work` if all archives go there). Augustin also has a zip of the 38 files.

## ▶ Now (20 Dec, 14:20)
- **#66, #67 merged. Open PR #68** (branch `fields-field-label`): every field on Field Label. Old branches `small-batch`, `small-batch-2` can be deleted.
- **Next (roadmap, Essential):** Layouts core (app frame, Overlay, Side Navigation). Popover waits for Date Picker.
- **Done 20 Dec:** **Status Dot (046)** + Avatar `Show Presence` · **Segmented Control (047)** · **Tabs overflow (048)** · **Field Label + Input Group (049)** · **Context Menu (050, code only)** · **Slider (051)** · **Tracks D (052)** on `.Bar`, `.Segment`, Spinner, Progress Circle. Contracts written / re-extracted (0 differences, lint 0), decisions 046–052 + amendments to 005, 017, 018, 027, 032, 036, 044; test page updated; Figma version "Small batch (Status Dot … Slider, tracks)".
- **Components ids (20 Dec):** Status Dot page `441:2`, set `441:14` · Avatar `270:15558` (`Show Presence#442:0`) · Segmented Control page `442:3680` (Item `442:3849`, Control `442:3880`) · Tab set `354:239` (`Show Chevron#442:774`) · Field Label `443:319` (Shared `96:2`) · Input Group page `443:523` (`.Add-on` `443:860`, Input Group `443:1287`) · Slider page `444:2`, set `444:328` · `.Bar` `369:45` · Spinner `167:59` · Progress Circle `369:278`.
- **Done 20 Dec (afternoon):** every field + Checkbox / Radio Group legend on Field Label (exposed); Field Label `State` Default / Disabled (`450:2`, `450:9`); Large field labels 16; Figma version "Fields on Field Label".
- **Work:** ✅ up to 090 except ⏳ 020, 023, 026; 080 Popover ✅ P2 (built with Date Picker). **⏳ Layouts options drawn 20 Dec, waiting for picks:** 091 Nav Item `402:2` (rec N1) · 092 Rail `403:2` (rec R3 = sidebar collapsed) · 093 Bottom Bar `404:2` (rec B1) · 094 Header `405:2` (rec H2 + H3) · 095 Docked panel `406:2` (rec D2 + D3) · 096 Dark on the frame `407:2` (rec K1, try K2) · 097 Overlay edge `408:2` (rec E2).
- **Done 19 Dec (late morning):** **Accordion (042)**, **Pagination (043)**, **Stepper (044)**, **Toolbar (045)** in Components + contracts + decisions + test page; On Solid backdrops back on 4 sets (aligned to the set layout); phone dialog examples centred (328); Foundations checked = repo tokens (9 collections identical); Work 079 / 081 / 082 / 083 ✅.
- **Done 18–19 Dec:** Empty State (037), Toast (038), Banner (039 + G0 / T2), grey + brand accents (024), Icon Button On Solid (013), Badge anchor rule (075), Side Panel (040), Bottom Sheet (041) + Floating, Avatar Group tooltips, Tooltip placement / never cut / touch, Progress Circle help without icon, Components file clean-up.
- **Components ids (19 Dec):** Accordion page `414:2` (Accordion Item `414:483`, 72 variants; Accordion `414:541`; Examples `414:542` / `414:600`) · Pagination page `414:738`, set `414:803` · Stepper page `415:2` (Step `415:91`, Stepper `415:177`) · Toolbar page `415:324`, set `415:410` · Backdrops (named `Backdrop`, bottom layer) `409:2` (Icon Button Subtle), `409:3` (Link), `409:4` (Spinner), `409:5` (Keyboard Key) · Side Panel page `396:146`, set `396:148` · Bottom Sheet page `396:147`, set `396:191` · Banner set `378:64` · Badge page `317:2` · Avatar page `270:2` · Tooltip `325:20133`, Rich Tooltip `325:20140` · Panel Header set `362:8` · Dialog set `362:67` · Progress Bar `369:62` (Small Top variant `369:46`) · Toggle Button Subtle `75:7395` · Icon Toggle Button Subtle `75:4823` · Icon Button Outline `52:5426` · Divider `354:288` · Menu `172:2245`.
- **Work:** ✅ up to 083 (except 080); ⏳ 020, 023, 026, 080 (Popover, parked until Date Picker), ✅ 084 Status Dot `369:2`, ✅ 085 Segmented Control `370:2`, **086 Tabs overflow `371:2`, 087 Field Label + Input Group `372:2`, 088 Context Menu `373:2`, 089 Slider `374:2`** (drawn 19–20 Dec, reworked 20 Dec, waiting for picks); ✅ 090 Tracks `385:2` = D (brand tint, 4 gap, round ends).
- **Segmented Bar (19 Dec):** `.Segment` `421:707`, `.Segmented Bar` `421:708` (Progress Bar page); used by Stepper Compact and `.Strength Meter` `93:66` (Tone mode per level).
- **Release notes:** Components `2:126` (one note "Unreleased · v0.1"), Foundations `3:1601` (v0.3 `180:2`). Foundations text styles use GT Flexa: load only the entry's fonts.

## Coded test pages
- https://claude.ai/artifact/C6ordhnf1eGj2chXyiu5db (version 1797773812-50c3) — Workspace, Sign up, All components, Foundations; Theme / Density / Shape switches. Local copy: `/home/claude/testpages/` (`index.html`, `ds77.css`, `avatar-photo.jpg`); screenshot helpers `/tmp/shot9.py` (`page()` helper, importable) … `/tmp/shot30.py`.
- **Augustin also edits the page through the agent inside the artifact.** Before each publish: `list_files` (or read) the live version, work from it, keep his edits. Refused as "would undo recent changes" but intended → `base_version` + "!".
- **Everything learned there is in `claude/test-pages-findings.md`.** Test pages feed the build.
- **The page script is one block `{ … }`:** `$`, `$$`, `I` live inside it. New code goes before the block's closing `}` (after `route();radii();…`), never after it ("$ is not defined", 19 Dec).
- Helper names in the page script are global: no reuse (`ST`, `TONES`, `STG`, `STONES`, `STATUSES`, `STGD`, `PB`, `RC`, `SC`, `C`, `D`, `TI`, `ES`, `TOAST`, `BN`, `L`, `SAMPLES`, `SPD`, `NAMES`, `placeTip`). **CSS class names clash too: `.side`, `.sheet`, `.box`, `.pb` already exist** (sheets use `.spnl` / `.bsht`; boxed accordion `.acc.bx`). Visually hidden text = `.vh`; overlay shadow = `var(--sh-overlay)`. No `arguments` in arrow functions. Never a MutationObserver that changes what it observes.
- Classes: `.card2`, `.scard`, `dialog.dlg` (+ `.spnl`, `.bsht`, `.float`, `.full`, `.hdl`), `.pb`, `.prg`, `.pring`, `.es`, `.toast(s)`, `.bnr`, `.tab`, `.lt`, `.gtip`, `.tip` / `.rtip` + `.fx`, **`.acc` (`.div` / `.bx` / `.con`, `.lg`, `.st`), `.pg` / `.pgc`, `.stp` / `.stv` / `.mk`, `.tbar` (`.fl`) — block `#navdemo`**; **20 Dec: `.sdot`, `.pres`, `.sgc`, `.tabs.scroll`, `.tabsar`, `.fdl`, `.igr`, `.ao`, `.sld`, `.cmrow`, `.menu.ctx`, `.pcs`; Spinner and Progress Circle are drawn as SVG arcs by a script (`.spin` gets an `<svg>`, `.pring` is replaced) — blocks `#sddemo` … `#cmdemo`. The global `$` takes one argument (no root): use `el.querySelector`. CSS added near the top loses to later rules of the same weight: double the class (`.spin.spin`).** **Arcs: draw each one as its own SVG path (`A` command), never with `stroke-dashoffset` (Safari drew part of the track missing, 20 Dec).**
- `AV()` makes a `<button>` by default; `TAG(label,{href})` = clickable tag; `MI({val:0})` writes no `data-val`.

## Agent-ready DS (decision 026)
- Contract = `components/<name>/contract.json` + `<name>.md`; `tools/contracts/extract-figma.js` + `build_contract.py` (`write` / `check` / `lint`); `packages/react` with Text, Heading, Section + 13 tests. Last run 19 Dec: 0 differences, lint 0.
- **Rule:** a Figma change to a component = re-extract its contract in the same session; new rules get a level.

## Figma files (DS:77 folder)
- **Foundations** https://www.figma.com/design/QdODH7YcuqpaMDzEDl7W7c — published 18 Dec; **checked 19 Dec: identical to `tokens/src/figma-export.json`** (hash per collection, order aside).
- **Components** https://www.figma.com/design/ty3Fwi2hB6jFyPx0oZDhOK — not published. Last versions: "Before On Solid backdrops", "Before Accordion, Pagination, Stepper, Toolbar", "Accordion, Pagination, Stepper, Toolbar".
- **DS:77 Work** https://www.figma.com/design/Owp6O1xEygX6h6znxjHyvX — ✅ 012 → ✅ 083 (not 080), `---` `110:27019`, ⏳ 020, 023, 026, 080, `---` `110:26424`, 🗄. **Work has no library linked: mockups are drawn frames** (Progress Bar can't be imported there until published).
- **Material 3 Design Kit** (reference): https://www.figma.com/design/j2f4Z1QuFdlI4ITavjjTjr.

## Code and docs
- **Merged into `main`:** PR #26 → #65 (#39 closed). Open: none.
- **Tokens build:** `tokens/scripts/build.mjs`; `tokens/src/figma-export.json` compact; add variables by hand when they match Figma; `npm --prefix tokens run build`. Contrast check 910 pairs, 0 fail.
- Local copies of project docs for rewrites: clone `ds77-work` (every doc, same paths) and upload with `project_write` + `local_path`.

## Learned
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
