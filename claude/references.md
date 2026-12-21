# References

Sources we learn from. None of them is a source of truth. We take ideas, never copy components or values.
Checked 4 Dec 2026.

## Design systems

| System | What to take from it | Access | Code |
|---|---|---|---|
| **Material 3** — m3.material.io | Component anatomy, states, accessibility, motion physics as tokens, adaptive layouts | Needs JavaScript; readable through Chrome | Public (Compose, web) |
| **Atlassian** — atlassian.design | Token naming (`color.text.accent.red`, `elevation.surface.hovered`), elevation as surfaces, AI patterns | Readable | npm packages |
| **Geist (Vercel)** — vercel.com/geist | Colour system, "materials" (radius + fill + stroke + shadow presets), every docs page readable as Markdown (add `.md`) | Readable | npm `@vercel/geistcn`; source and licence not stated |
| **Carbon (IBM)** — carbondesignsystem.com | Density and size set by context (layout tokens), productive vs expressive type, **Carbon MCP** | Readable | Public on GitHub |
| **SAP** — sap.com/design | The link is only an overview. The useful part is **SAP Fiori**: cozy / compact density | Readable (Fiori pages) | — |
| **eBay Playbook (Evo)** — playbook.ebay.com | Brand foundations beyond UI: motion, writing, composition, photography | Readable (overview) | Not linked |
| **Vibe (monday.com)** — vibe.monday.com | Repo setup for AI: `CLAUDE.md`, Claude skills, an MCP server, codemods, testkit. Foundations include **UX writing** next to colour, motion, radius, shadow, spacing, type | Storybook; readable through Chrome | Public: `mondaycom/vibe` |
| **Astryx (Meta)** — astryx.atmeta.com | "Agent ready" DS: CLI + MCP, theme generator, 190+ components (beta) | Readable | Public: `meta/astryx` |

## Visual inspiration (look and identity)

Added 9 Dec 2026. Details and first ideas: `research/visual-direction.md`.

- **illo.tv** — bold shapes, flat colour + gradients, big type, illustration style (Foodora), animated cursors. Case study: illo.tv/storytel-visual-identity (shapes with reveal / loop / evolve states).
- **Material 3** — expressive but systematic and accessible.
- **Bauhaus** — basic shapes, primary colours, grid.
- **Constructivist posters** — diagonals, huge type, red / black / cream.
- More to come.

## Tools

| Tool | What it does | Cost | Worth it for us? |
|---|---|---|---|
| **figma-console-mcp** (Southleft) | Reads and writes Figma variables, modes, components; token export; audits. Works on the Pro plan via a plugin | Free, MIT | **Yes.** Needs Figma Desktop, its plugin and a Figma token. Cloud mode works with Claude.ai |
| **Lyse** — getlyse.com | Scores a DS 0–100 (tokens, a11y, docs, theming, AI-readiness); checks pull requests | Free, AGPLv3, alpha | **Later**, in CI once code exists |
| **Carbon MCP** | Serves Carbon's docs, tokens, icons and code to AI tools | — | **As a model**: we build the same for DS:77 later |
| **Layout** — layout.design + `uselayout/cli` | Extracts a DS from Figma or a site into `layout.md` + an MCP server | CLI free (MIT). App: free (3 extractions/month), Pro $24/month | **No.** We build from Figma ourselves |
| **designsystems.one** | Gallery of 122 systems, agent-ready index, token diff, a11y checklist | Free | **Yes**, for comparisons |
| **Refero Styles** | 2,000+ DESIGN.md files from real sites | Price not shown | Inspiration only |
| **Southleft** | Consultancy. Free tools: design-systems-mcp, FigmaLint | Services and course (with Brad Frost) paid | Free tools only |

## Articles and formats

- **DESIGN.md** (`voltagent/awesome-design-md`, MIT): a Markdown file describing how a product looks, for AI agents. 9 sections: theme, colour roles, type, components, layout, elevation, do's and don'ts, responsive, agent prompts.
- **Atlassian, testing DESIGN.md:** good for prototypes and visual intent. In production it was slower and less reliable than their MCP server and skills, and it pushed agents to rebuild components instead of importing them.
  → **For us:** later, a short DESIGN.md for intent + an MCP / skills for the details.
- **Fantasy, AI-ready Figma components:** foundations first; names that are clear to humans are clear to AI too; document intent, anatomy, states. Confirms our direction.
