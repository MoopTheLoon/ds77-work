# 026 — Agent-ready DS:77: contracts, agent files, code-only components, tone mode, 200 % text

**Approved:** 13 Dec 2026 by Augustin ("ok for all", D1–D5). Draft: `drafts/019-agent-ready-ds77.md` (full reasoning and sources).
**Changes:** working rule "Figma is the source of truth" (002, README). Repo `CLAUDE.md` updated.
**Amended:** 13 Dec 2026, D6 gaps log (Augustin: "it sounds good, add it"). Repo PR #30.
**Amended:** 15 Dec 2026, D7 rule levels, never list, keys and focus (Augustin: "ok"). Repo PR #43.
**Amended:** 16 Dec 2026, D8 spec before build; D6 adjusted so gaps are found in the spec (Augustin: "ok can add all that, as long as everything makes sense together"). Repo PR #43.
**Amended:** 20 Dec 2026, D9 short AGENTS.md, checks over sentences (Augustin: "do whatever you think is better… judge from all the sources"; no new rules on rules). Repo PR #69.
**Amended:** 21 Dec 2026 by 054 — D2: decisions are no longer copied into the repo; the repo holds the settled rules in `spec/` and links to decision numbers.

## What

### D1 — The contract is what we agree on; Figma is where design decides
- Every component has a **contract**: `components/<name>/contract.json` (facts: props, anatomy, states, one row per part × property × condition → token) + `<name>.md` (purpose, when not to use, example, keyboard and ARIA, WCAG checks, Figma ↔ code names, decisions).
- Design is made and approved in Figma, then written into the contract, then ported to code.
- `tools/contracts/build_contract.py check` compares Figma with the contract. Every difference gets one answer: **fix it, ticket it, or decide it** (name + date in the contract).
- Code-only facts (no Figma equivalent) live in the contract only.

### D2 — One source, many outputs
- Source: tokens (DTCG) + contracts + decisions.
- Generated later (never edited by hand): `DESIGN.md` (Google spec, for one-shot tools), `llms.txt`, Figma Make `guidelines/`, a Claude skill, the `agents/` folder shipped in the npm package. MCP server later.
- `AGENTS.md` at the repo root: short rules + map. Written by hand (D9: as short as possible).
- **Decisions stay written in this Project** (where we work). ~~A copy goes into the repo's `decisions/` at each release.~~ Since 054: the repo holds the settled rules in `spec/` and cites decision numbers; decisions stay here only.

### D3 — Code-only components
- **A component lives in Figma only if it shows something new on screen.** The rest is code-only, built from tokens, with a contract (`figma: none`).
- List: Box, Stack, Inline, Grid, Container, Bleed, Section · Text, Heading · Pressable, Anchor · Visually Hidden, Skip Link, Live Region, Focus Scope · Theme, Portal + Layer, Presence, Show / Hide · Format Number, Format Date, Relative Time.
- **Heading:** `level` (1–6, from `Section` nesting by default) sets the element; `appearance` sets the look. Default look: 1 heading lg · 2 heading md · 3 heading sm · 4 title lg · 5 title md · 6 title sm. Link inside the heading; `stretched` link for cards; `anchor` for `#` links; `text-wrap: balance` on display and heading; no built-in margin. Android: heading on / off only.
- **Text:** `variant` (type roles), `as` (span default, p, strong, em, label), `weight`, `color` (inherits from a parent Text; `on-solid` inside solid fills), `tabular` (006), `maxLines`.
- Primitive props take token names, never values. One limited style escape hatch typed on tokens.

### D4 — Tone as a mode (foundations)
- Components that exist in every status colour (Banner, Badge, Toast, Tag, Help Text later) use generic `tone/*` tokens; a `Tone` collection with modes neutral · brand · danger · warning · success · info · discovery switches them. Code: `data-tone="…"`, nested components inherit.
- **Button family keeps `Tone` as a variant property** (012 rejected tone via a variable mode for buttons; unchanged).
- Token names and the collection are designed with the first component that needs them (Banner), options in Work first.

### D5 — 200 % text is a check, not a mode
- A script copies components to `_Playground` with all text at 200 % and lists what clips, overlaps or overflows. Same check in code later (Playwright, root font size 200 %). WCAG 1.4.4.

### D6 — Gaps log (amended 13 Dec 2026; adjusted 16 Dec by D8)
- Agents build **only from DS:77 parts**. Never invent a component, token or value.
- **Gaps are found in the spec (D8), before building:** each missing part is written in the spec and logged in `ds77-gaps.md` at the root of the project being built (template: repo `templates/gaps.md`). Augustin sees them when he approves the spec. A gap found while building stops the build and goes into the spec.
- If building goes ahead before a gap is decided: build it plainly from existing parts and tokens, mark the stand-in `// DS77-GAP: <id>`, and tell Augustin.
- **Augustin decides each gap:** use an existing part · new component or token (Figma first, then contract, then code; never by the agent) · not needed. The agent never designs the missing part: a plain stand-in is all it builds.
- Replaces the old rule "build it locally and write a draft contract".
- **Why:** from Samarth Nayyar's Voyage case study: docs alone didn't stop AI output drifting from the system; reviewing every gap did. Gaps also show what DS:77 really needs next, from real projects.

### D7 — Rule levels, never list, keys and focus (amended 15 Dec 2026)
- **Every rule has a level:** `must` / `must-not` (always) · `should` / `should-not` (unless there's a reason, written down) · `spec` (how the component is built; any code that builds it must match). JSON: `{ "level": "…", "rule": "…" }`. Never "avoid where possible".
- **`never` list per contract:** prop combinations that are not allowed, with why and what to use instead, so a check can catch them (`*` = any value; `[]` when none).
- **Keyboard and focus as data:** `a11y.focusable` (true / false / when), `a11y.keys` (each key and what it does), `a11y.focus` (where focus goes on open, close, remove). Replaces `a11y.keyboard`. Follows the WAI-ARIA APG patterns.
- Usage rules that lived only in the `.md` move into the JSON (Button emphasis and Danger, Link vs Button…).
- **`build_contract.py lint`** checks the shape of every contract (levels, never, keys, focus). AGENTS.md rule 2 (since D9): follow each rule at its level, nothing from `never`, keys and focus exactly as written.
- **Why:** from Praashant Dubey's "Your Design System's New User Is an AI Agent" (15 Dec 2026) and Luke Murphy's research (zeroheight, ~1,000 agent runs, Smashing Magazine 8 Dec 2026): agents pick the right component but get details wrong; "avoid where possible" reads as a law to one reader and a hint to another; undocumented keyboard behaviour is wrong about half the time. Same model as "Reach, Read, Check" (Christine Vallaure de la Paz): our contracts are Read, `check` and `lint` are Check.
- **First pass (15 Dec):** 47 contracts, 234 rules levelled (158 spec · 49 must · 18 must-not · 9 should); `never` on Avatar, Badge, Button Part, Chip, Keyboard Key, Link, Tag. The levels were set by Claude from the existing rules and decisions: no rule was made stricter than its decision, except where a decision said "only" (→ must).
- **Levels stay open (Augustin, 15 Dec):** test and learn from real agent runs. A `should` that needed to hold every time becomes `must`; a `must` that blocks sensible choices becomes `should`. Each change = an Amended line here with date and reason.

### D8 — Spec before build (amended 16 Dec 2026)
For every new screen, flow or rebuild (not a small fix), an agent works in five steps (AGENTS.md rule 4 + `templates/spec.md` since D9):
1. **References:** Figma frame, screenshot, live page, code. A screenshot alone is not enough: click through the states.
2. **Spec** (`templates/spec.md`): one line per element → DS:77 component + props; each detail says where it comes from: `contract` · `figma` · `reference` · `guess`. Every guess becomes a question. Every missing part becomes a gap (D6). States, keys and focus taken from the contracts (D7).
3. **Augustin approves the spec:** answers the questions, decides the gaps.
4. **Build from the approved spec,** rules at their levels (D7).
5. **Side-by-side check:** the build next to its reference, at real size, **by a second agent that didn't build it** (D9). Each difference is fixed, explained (a DS:77 rule wins over the reference: say which) or asked. Same three answers as the Figma ↔ contract check (D1).
- **How it fits:** D7 makes the contracts precise; D8 makes the agent read them before building and say what it doesn't know; D6 catches what DS:77 lacks at the spec step, where it's cheapest.
- **Why:** from Miro's "Rebuild in MDS" Claude Code skill (Ale Contini, Miro): agents recreating UI ignored the design system; a spec mapped to components, with each detail's source and guesses turned into questions, approved before building, gave a near pixel match. Fixing a spec is cheaper than fixing a build; building before the spec is approved leads to endless iteration.

### D9 — Short AGENTS.md, checks over sentences (amended 20 Dec 2026)
- **AGENTS.md = 7 rules + a map** (57 → 22 lines). Each rule said once, with its reason in a few words. Details live in one place each: spec steps in `templates/spec.md`, gap steps in `templates/gaps.md`, contract format in `components/README.md`.
- **A rule a machine can check becomes a check, not a sentence.** AGENTS.md says "Done = `npm run check` green"; the check carries the detail. `npm run check` (repo root) runs contract lint, contrast and React tests today; the output check (tokens only, no `never` combination, keys present) joins it with the code package.
- **Cut repetition, never the reasons.** The why stays next to each rule (contract `.md`, decisions).
- **New rule 6:** when the contract, Figma and code disagree, follow the contract and list each mismatch (the contract is what we agree on, D1). Agents otherwise pick whichever source they read first.
- **The side-by-side check is done by a second agent** that didn't build the screen (D8 step 5).
- **Augustin keeps deciding what DS:77 learns** (D6, D7): agents propose gaps and mismatches, never accept them.
- **Before adding a line to AGENTS.md:** would removing it make an agent go wrong more often? If not, it doesn't go in. If a check can catch it, write the check instead.
- **Why:** from Florian Gampert ("Keep AGENTS.md and DESIGN.md short": in a long file lines get lost and agents may decide a line doesn't apply; a "follow the code, list each mismatch" line took agent choices that follow the code from 4.2 % to 91.4 % in Xu and Wu's preprint) and Alonso Arias ("What is a design harness?": constraints, context, validation, evaluation under human judgment; a team cut its docs from ~10,500 to ~4,100 lines with the same results, but removing the reasons broke them; validation by another agent; GitHub Replica's agent that chose its own lessons made everything look the same). John Maeda: Replica is open source, a reference for the "Rebuild in DS:77" skill.
- **How it fits:** DS:77 already has the four harness layers: constraints (tokens, contracts), context (decisions, `.md` reasons), validation (`npm run check`, `check`, side-by-side), evaluation (gaps log, open rule levels, Augustin decides). D9 only makes the entry point shorter and moves sentences into checks.

## Why
- Agents need facts as data, a short entry point, "use this, not that", one example, decisions with rejected options, and a check they can run. A single big file costs more tokens and varies more (Atlassian measured DESIGN.md alone: ~92 % more tokens, 2.7× more variation than on-demand context).
- Copies drift. A check that lists differences keeps Figma, contract and code together.
- The Button pilot found a real drift on day one (below).

## Rejected
- DESIGN.md as the source (portable, but loads everything; alpha spec).
- Figma as the only source (agents can't read intent from a file; code-only facts have no home).
- Code as the only source (design loses control).
- Text-scale as a variable mode (adds a collection for a test).
- A dependency on Layout CLI (early stage) or Figma Console MCP (needs a local plugin): ideas taken, tools optional.
- Agents writing draft contracts for missing parts (D6): it lets agents design; the gap log keeps design decisions with Augustin.
- (D7) Rules without levels, with the strength left to wording ("avoid", "prefer"): agents and people read it differently.
- (D8) Building first, finding gaps with stand-ins along the way (the old D6 order): gaps and wrong guesses show up only after the work is done.
- (D8) A spec for every change: too heavy for a small fix.
- (D9) "Follow the code" when sources disagree (Florian's line): for DS:77 the contract is what we agree on, so it wins.
- (D9) Agent-accepted "learnings" (Replica's first try): their own team took that decision back.
- (D9) Forking Replica as our harness now: we already have the layers; look at it when building the skill.

## Pilot result (13 Dec 2026)
- `components/button/contract.json` + `button.md`, `AGENTS.md`, `tools/contracts/dump-figma.js` + `check_figma.py` (branch `contracts-pilot`, not pushed yet).
- Check: 1,728 facts (192 Rest variants × height, padding, gap, radius, fill, border, label style, colour, icon) → **0 differences** between Figma and the contract.
- **Deviation found:** the buttons recipe says gap `space/inset/sm` (8) at every size; Figma and 012 use `space/inset/xs` (4) at Small. Contract follows Figma and 012. Recipe to fix.
- Not checked yet: hovered / pressed / focused variants (state layer, focus ring).

## Open
- Contract JSON schema file.
- Check states (state layer opacity, focus ring) in the dump.
- Contracts for every done component, then Text / Heading / Section / Stack / Inline / Grid in code.
- **DS:77 skill = "Rebuild in DS:77"** (Voyage case study + D8): given a screenshot, a page or a Figma frame, it runs the five D8 steps and builds only from DS:77 parts. Look at GitHub Replica's open-source harness first (D9).
- **Visual check per coded component** (D8 step 5 applied to the system itself): each coded component screenshotted next to its Figma variant; differences fixed, explained or asked. Plus a11y checks per coded component.
- (D7, D9) **Output check:** a pass-or-fail check on code an agent writes (tokens only, known components, no `never` combination, keys present). With the code package; joins `npm run check`.
- (D9) **Right-to-left and long-translation check** next to the 200 % text check (D5).
- (D7) **"Ask five times" test:** give an agent the contracts, ask the same question five times; different answers = unclear docs. Before each release.
- (D7) **Agent states and human gates** for AI components: per state, what starts it, what the user sees, what happens next; where a person must approve before an agent acts.
- (D7) **Button Group keyboard (open, test and learn):** single selection is one Tab stop (radiogroup); multiple and actions are one stop per item today. APG's toolbar pattern would make every group one Tab stop. Test both with keyboard and screen reader once coded.
- (D7) **Rule levels (open, test and learn):** see D7 "Levels stay open".
