# Sources — what DS:77 learned from, and where it went

Every article, system, study and inspiration we used, what we took, and which decision it fed. Started 21 Dec 2026 from the decision files, drafts and research notes.

**How to keep it:** when a source feeds a decision, add one line here in the same session (and keep the source in the decision's own Why / Sources). A source we read but didn't use goes under "Read, not used". Never a reason to copy: we take ideas, not components or values.

Numbers = decisions (`decisions/NNN-*.md`). D1–D9 = parts of 026. R = palette rules (`specs/colour-palette.md`).

---

## Articles and people

| Source | What we took | Decisions |
|---|---|---|
| Patrick Federi, "A Component Is What You Agree On" (Medium, Dec 2026) | Contract = JSON facts + MD reasons; generators; a differ; agents report, design decides; rules ship in the package | 026 D1, D2 |
| Atlassian, "Teaching AI to speak our design language" + "Atlassian's DESIGN.md is here" | A single big file costs ~92 % more tokens and 2.7× more variation than on-demand context; DESIGN.md pushed agents to rebuild instead of import | 026 (short entry point, DESIGN.md as an output only) |
| Samarth Nayyar, Voyage case study | Docs alone didn't stop AI drift; reviewing every gap did | 026 D6 (gaps log) |
| Praashant Dubey, "Your Design System's New User Is an AI Agent" (15 Dec 2026) | Agents pick the right component but get details wrong; "avoid where possible" reads differently to each reader | 026 D7 (rule levels, `never` list) |
| Luke Murphy, zeroheight research (~1,000 agent runs, Smashing Magazine, 8 Dec 2026) | Undocumented keyboard behaviour is wrong about half the time | 026 D7 (keys and focus as data) |
| Christine Vallaure de la Paz, "Reach, Read, Check" | Contracts = Read, checks = Check | 026 D7 |
| Ale Contini (Miro), "Rebuild in MDS" Claude Code skill | Spec mapped to components, each detail's source, guesses become questions, approved before building | 026 D8 (spec before build) |
| Florian Gampert, "Keep AGENTS.md and DESIGN.md short" (+ Xu and Wu preprint) | Long files lose lines; one "list each mismatch" line changed agent behaviour (4.2 % → 91.4 %) | 026 D9 (7 rules + a map, rule 6: the contract wins) |
| Alonso Arias, "What is a design harness?" | Four layers (constraints, context, validation, evaluation); cut repetition, never the reasons; validation by another agent | 026 D9 (checks over sentences, second-agent side-by-side check) |
| John Maeda, GitHub Replica (open source) | A harness to look at; its self-chosen lessons made everything look the same | 026 D9 (rejected agent-accepted learnings), Open ("Rebuild in DS:77" skill) |
| Vitaly Friedman, "Badges vs. Pills vs. Chips vs. Tags" | Things you act on must look different from things you only read | 028 |
| "Badges, pills, chips & tags: which ones should I be able to click?" (20 Dec) | Confirms the 028 model; its quick test for the statuses work | 028, roadmap Essential 4 |
| Fantasy, "AI-ready Figma components" | Foundations first; names clear to people are clear to AI; document intent, anatomy, states | Direction (references) |
| `voltagent/awesome-design-md` (DESIGN.md format) | A short intent file for one-shot tools, generated later | 026 D2 |
| Google Labs `design.md` (alpha spec) | Lint, diff, DTCG / Tailwind export; spec too young to be a source | 026 D2 (generated, not written) |

## Design systems

| System | What we took | Decisions |
|---|---|---|
| **Material 3** (site, kit audit 6 Dec, Material Color Utilities) | Tone = L\* and tone-gap contrast; containers tone 90 / 30; dark chroma × 0.81; state layers; button types as separate sets; separate toggle components; icon = line height; default button 40 with 48 target; optical roundness; Rounded preset (4 / 8 / 12 / 16 / 28 / 32); duration tokens and springs (standard + Expressive); one shape for fields and menus; split button with small inner corners; connected button groups; chips with check replacing the icon; bottom sheet platform look; DislikeAnalyzer | R1, R8, R12, 005, 010, 011, 012, 013, 014, 008, 019, 020, 021, 028, 041 |
| **Atlassian** | Emphasis ladder and `background.*.bold`; token naming; elevation as surface + shadow pairs; overflow shadow; tooltip with no level; ratio 1.2; radius by element type; "Shape rounder" theme; tag never status, max 200; lozenge dropdown trigger; link underline by type; modal header + close; input token; avoid yellow text | 003, 004, 005, 006, 008, 017, 022, 028, 035 |
| **Carbon (IBM)** | Productive vs expressive motion (easings); grid spans the main content; text input sizes 32 / 40 / 48 and size guideline; read-only pattern; data-viz palettes from the UI palette, alert colours apart; progress bar sizes and alignments; modal widths in columns; tags with border = interactive; arc + track spinner; fixed product headings | 006, 009, 010, 017, 018, 028, 034, 036, spec D1–D5 |
| **Radix** (Colors, Themes) | Alpha twin per step; light greys ≈ 0.006 chroma; one radius setting per theme, checkboxes never round; accent colour inherited by nested components | R7, R12, 008, 029 |
| **Fluent (Microsoft)** | Shadow recipe (ambient halo + key, offset half the blur, doubled in dark); drawer header with action slot; `contentBefore` (we limit it on purpose) | 004, 017, 035 |
| **Adobe Spectrum** (+ Leonardo) | Contrast depends on the page; in-field buttons kept apart from normal buttons; error replaces help text; small circle spinner that replaces an icon; `staticColor` on solids; action groups | 005, 017, 018, 021 |
| **USWDS** | Grades and magic numbers (40 / 50 / 70) | 001, R1 |
| **Salesforce, IBM** | Same grade-gap rule | 001 |
| **Tailwind v4** | Breakpoints; OKLCH scales with saturation lowest at the light end | 002, 009, R4 |
| **SAP Fiori, Cloudscape (AWS)** | Density follows the input or the user; never changes text; padding moves in compact | 002, 007, 009 |
| **Salt (J.P. Morgan)** | One spacing scale; mobile density moves less | 007, 009 |
| **eBay Playbook** | One state layer, pressed = twice hovered (no ripple) | 011 |
| **Polaris (Shopify)** | 50 ms duration steps; checkbox 16; segmented button groups | 010, 015, 021 |
| **GitHub Primer** | Label / Token / CounterLabel split; system fonts after the brand font; 1 px overlay edge in dark | 028, 006, Work ⏳ 097 |
| **GitLab** | Font stack order (brand → system → emoji); reduced dark saturation | 006, R8 |
| **Vercel Geist** | SemiBold for emphasis; strong tightening on large text | 006 |
| **shadcn** | Filled `Kbd`; boxes drawn over one OTP input | 017, 023 |
| **Meta Astryx** (review 19 Dec) | Clickable vs selectable cards apart; drawer header shares the dialog header; names in group avatars; list of missing parts (Aspect Ratio, Status Dot, Overlay, Scrollable Area, Timestamp, Hover Card, Item…) | 027, 033, 035, 046, backlog (Astryx review) |
| **Apple HIG** | Concentric corners (corner-only nesting, minimum); 44 pt targets; native sheets; iOS 26 floating sheet | 007, 008, 041 |
| **GOV.UK** | Label above, no floating label; body never smaller on phones; one OTP input | 006, 017, 023 |
| **NN/g** | Top labels, no placeholder as label | 017 |
| **Wix, Workday, Amex, Pluma, DXC, eBay** (checkbox survey) | Hover on the box, error state with a message | 015 |
| **Coinbase** | Stroke widths 2 / 4 / 8 | 018 |
| **Wikimedia Codex, Elastic EUI** | Quiet hover = alpha; borders on dark edges (compared, not taken) | 004, draft 005 |
| **Ant, Chakra / Panda, Wise (Ness Grixti), Cordwainer, MUI** | Compact algorithm; virtual colour palette and sentiment themes (→ Tone as a mode); Heading level provider; adornments | 007 (draft), 029, 026 D3, 017 |
| **Fluid** (Augustin's previous system) | Hidden primitive collections, global sizes, reference-colour tier, motion docs model; fixes listed | 003 (draft 002), 006 (draft 007) |

## Research and standards

| Source | What we took | Decisions |
|---|---|---|
| WCAG 2.2 (1.4.1, 1.4.3, 1.4.4, 1.4.6, 1.4.8, 1.4.11, 1.4.12, 1.4.13, 2.1.1, 2.1.2, 2.2.2, 2.3.1–2.3.3, 2.4.3, 2.4.7, 2.4.13, 2.5.5, 2.5.7, 2.5.8) | The gate: AAA text, AA floor; non-text 3:1; focus appearance; targets; dragging alternatives | 001, 002, 005, 006, 007, 010, 011, 015, 022, 028, 041 |
| WAI-ARIA Authoring Practices (APG) | Keyboard patterns: composite (one Tab stop), menu button, tabs, dialog, accordion, toolbar, slider, radio group | 026 D7, 028, 032, 034, 042, 045, 047, 051 |
| Björn Ottosson, Oklab (2020) | Hue and saturation in OKLCH | R2 |
| Hunt (1952), Hunt effect | Dark coloured fills one step further from the page | 005 rule 2 |
| Stripe, "Designing accessible color systems" · Evil Martians Harmony | Perceptual-space generation, equal weight per grade | 001 (research), R4 |
| Petroff (2021) · Machado, Oliveira, Fernandes (2009) | Categorical order by perceptual distance incl. colour-vision deficiency | spec D2 |
| Matplotlib colormaps · ColorSchemes.jl · EU Data Visualisation Guide | Sequential lightness, diverging with equal ends, colour-blind limits | spec D2–D4 |
| Next.js / Nuxt Fontaine | Size-matched local fallback font (Geist Fallback) | 006 |
| web.dev / Chrome (`one-time-code`) | One real input for codes | 023 |
| Google Calendar (dark surfaces) | Tonal frame: content 94, frame 90 | 004, 009 |

## Visual inspiration

| Source | What we took | Where |
|---|---|---|
| illo.tv, illo × Storytel | Bold shapes; reveal / loop / evolve motion states | `research/visual-direction.md`, Work ⏸ 026 |
| Bauhaus, Constructivist posters | Shape set cut from circle / square / triangle; diagonals, big type | visual direction (parked) |
| LL Circular (Lineto) | Font candidate | visual direction, Work ⏳ 023 |
| Material 3 Expressive | Bold but systematic; Expressive springs | 010, visual direction |
| "Muse" mobile menu · Google Clock swipe · Claude Android content sheet · carousel snap to start | Push-aside menu, swipe-to-act, sheet on a frame, snap | backlog (inspirations) |
| moop.studio, Flick, Ritual (real screens, 21 Dec) | Gaps R1–R15 | `claude/real-screens-gaps.md`, backlog |

## Tools

| Tool | What we took | Where |
|---|---|---|
| Pierre Karanfilovic's tools (responsive workshop, localization test, token inspector, contrast matrix) | References for Layouts and the RTL / long-text check | roadmap Essential 8, 026 D9 Open |
| Southleft figma-console-mcp | DS audit and parity check: optional | 026, `claude/references.md` |
| Layout CLI (`uselayout/cli`) | Workflow idea only | 026 (rejected as dependency) |
| Figma Make guidelines | Generated guidelines folder | 026 D2 |
| Carbon MCP | Model for a DS:77 MCP later | 026 D2, references |
| designsystems.one · Lyse · Refero Styles | Comparisons; CI score later; inspiration | references |
| `murphytrueman/design-system-ops` (MIT) | Helper skills copied, unused, removed 21 Dec; kept on branch `archive/design-system-ops-helpers` | status (21 Dec) |
| `flag-icons` (MIT) | Flags in code | 017 |
| Material Symbols (Apache 2.0) · Geist (OFL) · GT Flexa / GT Flexa Mono (licensed) | Icon font; text font; display and mono | 006, 011, 012 |
| WAI-ARIA APG, carousel pattern | Region named by its title, arrows keep focus, no auto-rotation | 069 |
| Inclusive Components (cards) · Adrian Roselli (block links) | Only the title is a link, its click area covers the row, buttons apart | 073 |
| Atlassian tokens (`color.interaction.hovered`) · eBay interaction states · CatalystOne avatar | Hover on pictures: its own layer, light in dark | 072 |
| Radix, Base UI (hover card, preview card) · GitHub hovercards · Chrome hovercard guide | Preview only, never the only place for a fact; opens on focus too | 067 |
| Uber Base (file uploader) · shadcn (attachment) | Trash icon, a file row with its own progress and error, checking step after the upload | 066 |
| Tailwind Typography (prose sizes) · Carbon type sets · Atlassian applying typography | Text size by place: 14 / 16 / 18; one heading scale apart from the body | 064 |

## Read, not used
- Material letter spacing (too loose for Geist / GT Flexa) — 006.
- HCT for greys (reads screen grey as cyan) — R2.
- Bezold–Brücke / Abney effects (legacy v3 hue corrections) — R6 rests on Material's DislikeAnalyzer instead.
- LinkedIn setup guide, "Design System AI Agent Readiness Checker" (link blocked) — draft 019.
