# 019 — Agent-ready DS:77 (contracts, agent files, code-only components)

**Status: DRAFT, 13 Dec 2026.** Nothing changes until Augustin approves. Decisions needed at the end.

## Goal
Any agent (Claude Code, Cursor, Figma Make, Stitch…) can build on DS:77 correctly: foundations, components, layouts. Every decision and its reason is stored so later changes made with AI don't undo past choices. Figma stays where Augustin designs and approves, but the **component contract** is what everyone (people, agents, scripts) agrees on.

## What agents actually need (in order of impact)
1. **A check they can run.** A red result fixes more than any rule. Lint (no raw values), contract check, contrast, 200 % text.
2. **Exact facts as data.** Names, props, values, tokens per part and state. Never guessed. A generator that is missing a fact stops; it doesn't invent one.
3. **A short entry point that routes.** One small `AGENTS.md` that says where things are. Not one huge file: loading everything costs tokens and gives worse results (Atlassian measured DESIGN.md alone: ~92 % more tokens, 2.7× more variation than their on-demand MCP).
4. **"Use this, not that".** When not to use a component, what to use instead. Stops agents from inventing or rebuilding components.
5. **One correct example per component.** A real code snippet beats a paragraph.
6. **Decisions with rejected options.** So an agent doesn't "fix" something chosen on purpose.
7. **Predictable paths and stable names.** `components/<name>/contract.json` always. Same names in Figma and code (or the rename written down with the reason).
8. **Rules matching the installed version.** Rules ship inside the package.

## Structure: one source, many outputs

```
ds77/
  AGENTS.md                 rules for agents + map of the repo (short)
  tokens/                   DTCG JSON (from Figma variables)
  components/<name>/
    contract.json           facts
    <name>.md               reasons, usage, a11y, decision links
  primitives/<name>/        code-only components, same two files
  patterns/  layouts/       later, same two files
  decisions/                NNN-*.md (what, why, rejected, date) + README index
  generated/ (built, never edited)
    DESIGN.md               portable summary (Google spec, alpha)
    llms.txt                index of everything
    figma-make/guidelines/  Guidelines.md + one file per component
    skill/                  Claude skill
    package/agents/         copied into the npm package
```

- **Source** = tokens + contracts + decisions. Everything in `generated/` comes from them.
- **MCP server:** later. Until then agents read files; predictable paths are enough.
- **DESIGN.md:** an output for one-shot tools (Stitch, Figma Make, quick prototypes). Its CLI lints (contrast AA, broken refs) and exports DTCG / Tailwind. Spec is alpha, so we generate it rather than write it.

## Contract format

### `contract.json` (facts)
```json
{
  "name": "Button",
  "status": "stable",
  "version": "0.1.0",
  "figma": { "file": "Components", "sets": ["Button / Solid", "Button / Default", "Button / Outline", "Button / Subtle"] },
  "props": [
    { "name": "tone", "figma": "Tone", "values": ["brand", "neutral", "danger"], "default": "brand" },
    { "name": "size", "figma": "Size", "values": ["sm", "md", "lg", "xl"], "default": "md" },
    { "name": "emphasis", "figma": "component set", "values": ["solid", "default", "outline", "subtle"], "default": "solid",
      "note": "Figma uses one set per emphasis (012). Code uses one prop." }
  ],
  "anatomy": ["container", ".State Layer", "icon-start", "label", "icon-end", "focus-ring"],
  "states": ["rest", "hovered", "pressed", "focused"],
  "flags": ["disabled"],
  "tokens": [
    { "part": "container", "property": "height", "when": { "size": "md" }, "token": "size/control/md" },
    { "part": "label", "property": "typography", "when": { "size": "md" }, "token": "label/md" }
  ],
  "a11y": { "role": "button", "keyboard": ["Enter", "Space"], "target": "size/target/min" },
  "decisions": ["012", "013", "025"],
  "useInstead": { "navigation": "Link", "on/off": "Toggle Button" }
}
```
The `tokens` list has one row per part × property × condition (like the article: one row = one fact). Button's real rows come from `tools/figma/recipes/buttons.json`: the recipes are already half a contract.

### `<name>.md` (reasons)
Fixed headings so agents find things: **Purpose** · **When not to use** (and what instead) · **Example** (one snippet) · **Keyboard and ARIA** · **WCAG checks** · **Figma ↔ code names** (renames + why) · **Decisions** (date, who, link).

## Figma and the contract
- Augustin designs and approves in Figma. Claude updates the contract from Figma (official Figma MCP) or updates Figma from the contract (recipes).
- **A check compares Figma, contract and code.** Any difference gets one of three answers: fix it, ticket it, or decide it (name + date in the contract).
- This changes the working rule "Figma is the source of truth" → "**the contract is what we agree on; Figma is where design decides**". Needs approval (D1).
- Tooling: our official Figma MCP already runs plugin code (as for recipes), so the check can be our own script. Figma Console MCP (Southleft, v1.46, Oct 2026) has a ready DS audit and Figma ↔ code parity check, but needs its Desktop Bridge plugin on Augustin's computer. Optional.

## AGENTS.md (outline)
1. What DS:77 is, in 3 lines.
2. Hard rules: semantic tokens only, no hex / px values, no default Tailwind palette; never rebuild a component that exists, import it; focus ring and states from tokens; icons only Material Symbols via `Icon`; text only through `Text` / `Heading`; layout only through primitives (Stack, Inline, Grid…).
3. Before building UI: read the contract of every component you use.
4. After building: run `ds77 check` (lint + contrast + contract + 200 % text).
5. Map: where tokens, contracts, decisions live.
6. When something is missing: build it locally from tokens, write a draft contract next to it, open a request.

## Code-only components (primitives)
Rule: **a component lives in Figma only if it shows something new on screen.** The rest is code-only, built from tokens, with a contract like any component (`figma: none`).

| Group | Components |
|---|---|
| Layout | Box, Stack (vertical), Inline (horizontal, wraps), Grid, Container (margins + max width per breakpoint), Bleed (negative margin), Section |
| Text | Text, Heading |
| Interaction | Pressable (base for custom buttons), Anchor (base for custom links) |
| Accessibility | Visually Hidden, Skip Link, Live Region, Focus Scope |
| Plumbing | Theme (`data-brand`, `data-mode`, `data-density`, `data-tone`), Portal + Layer (`layer/*`), Presence (motion + reduced motion), Show / Hide (by breakpoint) |
| Formatting | Format Number, Format Date, Relative Time |

Practices to keep (Atlassian primitives):
- Pick by layout: Stack vertical, Inline horizontal, Grid 2D. Box only when nothing else fits.
- Props take token names directly (`gap="md"`), never values.
- One limited style escape hatch, typed on tokens, only our breakpoints + reduced motion + forced colours. Keeps agents on-system.
- Text colour inherits from a parent Text; inside a solid fill it switches to `on-solid` by itself.

### Heading
```tsx
<Section>                       // level + 1 for everything inside
  <Heading>Title</Heading>      // level from context, look from level
  <Heading appearance="title-lg">Card title</Heading>
</Section>
<Heading level={1} appearance="display-md">Page</Heading>  // explicit when needed
```
- `level` 1–6 (from `Section` nesting by default) sets the element. `appearance` sets the look.
- Default look per level: 1 heading lg · 2 heading md · 3 heading sm · 4 title lg · 5 title md · 6 title sm. Display and numeral only on purpose.
- Link inside the heading, never around it; `stretched` link for cards; `anchor` adds a `#` link (docs).
- `text-wrap: balance` on display and heading. No built-in margin: the parent's gap spaces it.
- Platforms: web h1–h6; iOS `accessibilityHeading(.h1…)`; Android has heading on / off only (no level).

### Text
```tsx
<Text variant="body-md" as="p" weight="strong" color="subtle" tabular maxLines={2}>
```
- `as`: span (default), p, strong, em, label. `variant` = our type roles (body, label, caption, code). `tabular` from 006. `maxLines` truncates.
- Colour inherits from a parent Text; `on-solid` inside solid fills.

## Tone as a mode (foundation proposal, separate approval: D4)
Banner, Badge, Toast, Tag use generic `tone/*` tokens; a `Tone` collection (neutral, brand, danger, warning, success, info, discovery) switches them. Code: `data-tone="danger"`, nested components inherit. Done elsewhere: Chakra / Panda `colorPalette` (virtual colour), Radix Themes `color` prop (nested components inherit the accent), Wise sentiment themes. Benefit: one component instead of 7 variants, a new tone needs no component change, one rule for agents. Cost: every tone needs the same ladder (ours does), one mode choice per Figma frame, check Figma's mode limit (7 needed).

## Text at 200 % (test, not a mode)
No new collection. A script copies components to `_Playground` with every text at 200 % and reports what clips, overlaps or overflows. Same check in code later (Playwright, root font size 200 %). WCAG 1.4.4.

## Decisions needed
- **D1** Contract = what we agree on; Figma = where design decides (changes the working rule).
- **D2** Repo structure above + `generated/` outputs (AGENTS.md, DESIGN.md, llms.txt, Figma Make guidelines, skill).
- **D3** Code-only rule + list; Heading / Text / Section API.
- **D4** Tone as a mode (foundations).
- **D5** 200 % text check in the build.

## Order
1. Button contract (pilot), from the buttons recipe + 012 / 013 / 025.
2. Contract check against Figma (Button).
3. AGENTS.md v0.
4. Contracts for every done component.
5. Text, Heading, Section, Stack, Inline, Grid in code.
6. Generated outputs (DESIGN.md, llms.txt, guidelines). MCP later.

## Sources (checked 13 Dec 2026)
- Patrick Federi, "A Component Is What You Agree On" (Medium, Dec 2026): contracts JSON + MD, generators, differ, agents report / design decides, rules in the npm package.
- Atlassian: "Teaching AI to speak our design language" (structured content), "Atlassian's DESIGN.md is here" (test numbers), `atlassian.design/llms-primitives.txt`, Heading level provider.
- Google Labs `design.md` (spec alpha; lint, diff, export DTCG / Tailwind).
- Layout CLI (early stage, no release): useful workflow idea (get design system → tokens → write → check compliance → preview). Not a dependency.
- Southleft Figma Console MCP v1.46 (DS audit, parity check, token import / export).
- Figma Make guidelines docs (Guidelines.md + one file per component).
- Wise multi-brand (Ness Grixti), Cordwainer Heading, Chakra / Panda virtual colour, Radix Themes colour.
- Not read: LinkedIn setup guide (setup only), "Design System AI Agent Readiness Checker" (link blocked).
