# Legacy index — everything from before the restart (4 Dec 2026)

**Status: reference only. Nothing below is a base or a source of truth for DS:77.** Ideas can be re-proposed; values and decisions must be re-approved from scratch.

## Sources
| What | Where | Notes |
|---|---|---|
| DS site (Expo web build) | https://claude.ai/artifact/HdbWta8WeN6aXgSvRX2VjJ | Same build as the uploaded `Augustin_DS.zip` (identical app.js). Tokens extracted → `legacy/v0-tokens.json`, read-out → `legacy/v0-audit.md` |
| Phone previews | Flick Inbox https://claude.ai/artifact/4FsJKrAtdeg26UgGjEDsqs · Ritual Today https://claude.ai/artifact/13BfBPkEVLS4tDRpPzigQt | App screens built on v0 |
| Code | GitHub `MoopTheLoon/moop` (private) — `packages/ds` (DTCG tokens, Style Dictionary, generators `scales.cjs`, `theme-rules.mjs`, `figma-sync.mjs`), `apps/ds-site`, vendored `tools/ux-ui-kit` + 29 skills in `.claude/skills` | Branches: main, wip/size-primitives-typography-roles, preview/phone-screens, backup/site-2026-12-03, snapshot/before-figma-edits-2026-12-04 |
| Figma | "Augustin DS" https://www.figma.com/design/2QYjpCmMcRs8T7Or0we8Ks | Pages: Foundations, Screens, Components, _Snapshot 2026-12-04, _Snapshot (after slots), Foundations v3 — proposal |
| Docs | `legacy/project-starter.md`, `legacy/figma-changelog.md`, `legacy/foundations-v3-proposal.md` | Not available here: design-system.md, ds-foundations-v2.md, ds-audit.md, colour-plan.md (still in "Projet Flick") |

## Conflicts between legacy rules and DS:77 instructions (DS:77 wins)
- Repo `CLAUDE.md` makes **Material 3 the best-practice reference** with M3 component sizes in `comp.*` → DS:77: references only, no clones.
- Starter / v3 gate is **WCAG 2.2 AA** → DS:77: **AA and AAA checked on every build**.
- Repo `CLAUDE.md` says colour scales are Radix as published → DS:77 foundations start from zero.
- Figma figures as "Augustin DS" with mixed v0/v2/v3 work → DS:77 needs its own clean files in the team folder (Foundations, Components…).

## Ideas worth re-proposing (not decided)
Contrast-anchored colour steps in OKLCH (step = contrast) · brands as modes in a `.Brand` collection (Pro plan: 10 modes, no extended collections) · Layout collection per device incl. TV · concentric radius rule · roundness per brand · type roles that scale per device · dark elevation = lighter surface + hairline · simpler, non-M3 component set.

## Known facts to carry over
- Figma plan: Professional (10 modes per collection, no extended collections).
- Fonts licensed: GT Flexa + GT Flexa Mono (App + Web). GT Flexa can't be loaded by Figma's plugin API → bindings by hand. Geist is free (OFL).
- Icons in code: Material Symbols Rounded (Apache 2.0).
