# Design system — project starter

_Prepared 4 Dec 2026 from the "Projet Flick" conversation, so the design system can live in its own Claude project. Add this file to the new project's knowledge and paste the "Project instructions" section into the project's custom instructions._

---

## Project instructions (paste into the project's custom instructions)

You are helping Augustin, a product designer (design systems), build **his own design system: one system for everything he will design or build in his career** — websites, mobile apps, tablet, desktop, TV — with themes, modes and brands. Foundations must be best-in-class and every change must be balanced against that goal.

Rules:
- **Figma first.** Changes are made and finalised in Figma ("Augustin DS"), logged in a changelog, then ported to code in one pass. Never sync code → Figma before that pass.
- **Don't change foundations** (colours, fonts, type scale, radius, spacing) without Augustin's approval: propose, then wait. Previous foundations can be questioned.
- **Material 3 is a reference, not the model** — it's too complex for his needs. Take inspiration from Radix, Apple HIG, Geist (Vercel), shadcn, Primer (GitHub), Atlassian, Adobe Spectrum. Components must not be M3 clones.
- **Accessible by default:** WCAG 2.2 AA checked on every build (APCA only as an extra signal; WCAG 3 is still a draft).
- **Plan before building:** Augustin writes the plan; ask before large rebuilds.
- Don't change the apps (Flick, Ritual, TV launcher) until the DS is final.
- Tone: warm, direct, transparent. Drafts must be usable as is.

---

## Where things are

| What | Where |
|---|---|
| Figma file | "Augustin DS" — https://www.figma.com/design/2QYjpCmMcRs8T7Or0we8Ks (Professional plan: 10 modes per collection, no extended collections) |
| Code | GitHub `MoopTheLoon/moop` (private): `packages/ds` (tokens in DTCG, Style Dictionary v5), `apps/ds-site` (Expo web). `CLAUDE.md` holds the rules for Claude. |
| Branches | `main` · `wip/size-primitives-typography-roles` (sizes + 50–950 generator, parked) · `preview/phone-screens` (phone previews) · backups `backup/site-2026-12-03`, `snapshot/before-figma-edits-2026-12-04` |
| DS site | https://claude.ai/artifact/HdbWta8WeN6aXgSvRX2VjJ |
| Phone previews | Flick Inbox https://claude.ai/artifact/4FsJKrAtdeg26UgGjEDsqs · Ritual Today https://claude.ai/artifact/13BfBPkEVLS4tDRpPzigQt |
| Figma baselines | pages `_Snapshot 2026-12-04` and `_Snapshot 2026-12-04 (after slots)` (never edit) |
| Detailed docs (in "Projet Flick") | `design-system.md` (decisions, phases) · `ds-foundations-v2.md` · `ds-audit.md` · `colour-plan.md` · `figma-changelog.md` (every Figma change, to port to code) · `foundations-v3-proposal.md` |

Fonts: GT Flexa (titles), GT Flexa Mono (code) — App + Web licences bought; Geist for interface text. GT Flexa can't be loaded by Figma's plugin API: its text-style bindings are done by hand in the desktop app.

---

## State on 4 Dec 2026

**Built (Figma, not yet in code):** variables in Fluid's tier structure — `.Global Colors` → `.Reference Colors` (modes Default / Flick / Ritual) → `Colors` (Light / Dark, 114) · `.Global Sizes` → `Sizes` · `Typography` · `Motion`. Text and shadow styles bound to variables. Components with slots and hug sizing; Screens page (Flick, Ritual; default / app light / app dark).

**Open from yesterday:** GT Flexa family/weight bindings on 6 styles (manual) · `font-weight/semibold` and `font-family/reading` marked ❌ by Augustin (used by bodyStrong, overline, Reading styles) · tag radius · card radius / FAB shape · focus ring · motion (springs vs durations) · moop button size · two code bugs seen on phone (ArticleRow too wide on narrow phones; NavBar covers the end of lists).

---

## Foundations v3 — ideas on the table (not decided)

Visual proposal: Figma page **"Foundations v3 — proposal"**. Full text: `foundations-v3-proposal.md`.

1. **Colour — a step means a contrast** (approved in principle: "sounds good"). OKLCH, 50–950; every hue's step sits at the same contrast against the page: 500 = 3:1 (icons, borders, focus), 600 = white text at 4.5:1 (solid fills), 700 = text on tinted surfaces. Dark mode = same steps against a dark page, calmer chroma (tints −45–65 %, fills −10–15 %), off-black page, off-white text. 13 hues around the wheel + grey / slate / stone neutrals; any brand hue can be generated; small hue corrections (yellows redden as they darken, blues cyan as they lighten). Status hues fixed (red, amber, green, blue).
   - Open: orange buttons — deep #C84E00 + white text (one rule) vs bright #F96800 + black text vs near-black buttons.
   - Open: default neutral — slate (cool) / grey (pure) / stone (warm).
2. **Type roles that scale per device:** Display / Heading / Body (+ Strong) / Label in L-M-S, Caption, Overline, Code; body 16 everywhere, headings smaller on mobile (ratio 1.2 mobile, 1.25 desktop); letter-spacing 0 (or −1 % on Display). Families per brand.
3. **Spacing 4 px base**, semantic inset / gap / section (section spacing per device).
4. **Radius:** 0 / 4 / 8 / 12 / 16 / 24 / 32 / full; **nested rule inner = outer − padding** (Apple concentric corners), never below 4; **roundness per brand** (sharp / soft / round).
5. **Devices — a Layout collection:** Mobile < 600 · Tablet 600–1023 · Desktop ≥ 1024 · Wide ≥ 1440 · TV 960×540 dp. Grid 4/8/12, margins, default control size (48 touch, 40 pointer, 56 TV), heading sizes.
6. **Brands as modes** (stand-in for Enterprise "extended collections"): `.Brand` collection, one mode per brand (≤ 10): brand scale, neutral, font families, radius scale.
7. **Elevation:** shadows in light; lighter surface + hairline in dark. **Motion:** 4 durations + 2 easings, springs for movement, reduce-motion respected.
8. **Components to move away from M3** (after foundations): Button primary / secondary / outline / ghost + danger tone; FAB → floating Button; text field with label above; iOS-like switch; segmented control + underline tabs; Chip → Tag + toggle pill; simpler progress, slider, sheet, list item.

---

## Plan — to write (Augustin)

_Suggested skeleton; replace freely._

1. **Goals & scope** — what the DS must cover (products, platforms, brands), what it won't.
2. **Principles** — 3–5 rules every decision is checked against.
3. **References** — which systems inspire what (colour, type, components).
4. **Foundations** — order and decisions: colour → type → space/radius → devices → brands → elevation/motion.
5. **Components** — list, priority, what changes vs today.
6. **Patterns & templates** — web pages, app screens, TV.
7. **Tooling** — Figma structure, code (tokens, components, docs site), sync process.
8. **Migration** — Flick, Ritual, TV launcher, websites; when and how.
9. **Milestones** — what "done" means for each step.
