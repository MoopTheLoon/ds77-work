# 077 — Markdown Reader

**25 Dec 2026, decided by Augustin** ("A on screens and B on phones yes"). Built in Figma the same day, page "Markdown Reader".

## Decided
- **One component that adapts to its own width:**
  - **Wide** (from 720): Read / Source, Copy, Download and Outline are visible.
  - **Narrow** (panels, phones): only Copy; the rest is in More. The outline is the Outline Bar.

## Claude's choices, built as defaults (he can change them)
- Header = our Panel Header Small. Text = Rich Text View Large (16).
- The limit of 720.
- Never runs HTML from the file; links are http or https only.

## Known
- In Figma the Content slot holds sample text: the plugin can't place Rich Text View (GT Flexa). Swap by hand if needed.
- Download can't be tested on the test page (Claude blocks downloads there).
