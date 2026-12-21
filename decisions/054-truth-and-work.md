# 054 — Truth and work: where every DS:77 file lives

**Approved:** 21 Dec 2026 by Augustin ("ok for /spec", "all decisions don't need to be on github", "ok i'm down").
**Changes:** 026 D2 (decisions are no longer copied into the repo at each release).
**Amended:** 21 Dec 2026 by Augustin ("for ds77-work can you do the pr merges yourself") — Claude opens **and merges** its own `ds77-work` PRs. `ds77` PRs stay Augustin's to merge.

## What

### Five places, one job each
| Place | Holds | Answers |
|---|---|---|
| **Claude Project "💠 DS:77"** | decisions, drafts, research, sources, roadmap, backlog, status | Why did we do this? How did we get there? |
| **GitHub `ds77-work`** (private) | a copy of every Project doc, pushed by Claude | What did a doc say before? (history + backup) |
| **GitHub `ds77`** | the truth (`spec/`, contracts, tokens) + the code built from it + tools | What is DS:77, how must it be used? |
| **Figma** Foundations + Components | design, published libraries | What does it look like? |
| **Figma** DS:77 Work | options, tests, comparisons | What did we try? |

A docs site is built from the repo later (tool open; Storybook comes with the code package).

### `spec/` in the repo
- **`spec/` holds every settled rule that isn't one component's:** `spec/foundations/` (colour, type, space, shape, elevation, layout, motion, icons, focus, accessibility), `spec/components.md` (rules for all components), `spec/figma.md` (how the Figma files are built), `spec/recipes.md`. A component's truth stays in its contract (`components/<name>/`).
- **A spec file says how we do it and why, nothing else:** the rule, its reason in a few words, the decision numbers it comes from. No dates, no history, no rejected options, no sources, no names of other systems.
- **When a rule changes, the spec file is rewritten** to say the new truth. What changed and when lives in git history and `CHANGELOG.md`.
- **A decision updates its spec file in the same session** (like contracts, 026). A spec file that disagrees with a decision is a bug.
- `docs/foundations/` (written 6 Dec) was already this layer: it moves to `spec/foundations/` and is brought up to date. `docs/recipes/` → `spec/recipes.md`. `docs/` is gone.

### Decisions stay in the Project
- Full decisions (what, why, rejected, sources, amendments) are written here only. The repo links to their numbers.
- `research/sources.md`: one list of every article and inspiration, what we took, and which decision it fed. It shows how DS:77 was built, point by point.

### `ds77-work`
- Holds every Project doc, same paths. **Claude pushes the docs it changed at the end of each session** (one PR per session, merged by Claude). The Project has no version history: this is it.
- Augustin's Mac pulls `ds77` and `ds77-work` every day into `Desktop/En cours/Apps/DS77` (steps in `claude/backlog.md`).

## Why
- Agents and code need the truth next to the code, short and current. Reasoning is long and grows: it would bury the rules (026 D9: short files, reasons kept).
- Design systems that keep docs next to the code (docs as code) can't drift between docs and components. Reasoning lives elsewhere and is linked.
- The Project overwrites docs with no history; Claude can't keep one. A git repo gives history and a backup at once.

## Rejected
- Copying every decision into the repo at each release (026 D2): two copies drift, and the repo fills with process.
- `rules/` as the folder name: `spec/` says "how it's built", and the agent spec template already uses the word.
- A separate docs tool as the source of truth: the site is an output of the repo.
- Backing up to the Mac through the desktop app: not possible with this account.
