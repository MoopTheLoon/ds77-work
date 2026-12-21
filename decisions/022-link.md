# 022 · Link

Date: 10 Dec 2026 · Status: decided, built in Figma (Components → Link)

## Decisions
- **Tones:** Brand (`text/brand/default`, hover `text/brand/strong`) · Neutral (`text/default`) · Subtle (`text/subtle`) · On Solid (`text/brand/on-solid`). Neutral and Subtle turn brand on hover.
- **Type:** Standalone (on its own) · Inline (inside a sentence).
- **Underline: the type decides, not the tone** (amended 10 Dec, like Atlassian):
  - Inline is always underlined, in every tone. Our link colour doesn't reach 3:1 against body text, so colour alone isn't enough (WCAG 1.4.1).
  - Standalone underlines on hover and focus, in every tone.
  - Usage rule: Neutral, Subtle and On Solid Standalone go only where it's clearly a link (nav, footer, lists, breadcrumbs). Anywhere else, use Brand or Inline.
- **Text styles:**
  - Inline: `link/sm · md · lg/default`.
  - Standalone: `body/*/strong` at rest, `link/*/strong` on hover and focus.
  - Size follows the text the link sits in.
- **Icons:** `Icon Start` (what it is: download, file) and `Icon End` (where it goes: arrow, `open_in_new`). Same as Button. Never on Inline.
- **No visited colour.** The usual visited purple clashes with our violet brand. Can be added later for docs.
- **Focus:** 2 px ring, `radius/focus/xs`, 4 px around the text. On a solid fill: `border/focus/on-solid`.
- **No recipe.** A link is text, not a shared structure.
- **No Disabled.** A link that can't be used should be plain text.

## Foundations changes (approved 10 Dec)
- `border/focus` renamed `border/focus/default` (token = folder rule). New `border/focus/on-solid`: Light white · Dark brand 90, the same as on-solid text. The violet focus ring was nearly invisible on brand fills. Also for Buttons placed on solid fills.
- New text styles `link/sm · md · lg/default` and `link/sm · md · lg/strong`: the body styles, underlined. Designers can also apply them to words in a paragraph.
- `body/sm · md · lg` renamed `body/sm · md · lg/default` (token = folder rule).

## Figma note
- The underline must come from a text style. Figma copies a text underline set directly on the text across all variants once the Label property is linked. An underline inside a style survives.

## Open
- On Solid has no colour change on hover (underline only).
