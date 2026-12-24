# 064 — Text sizes, one heading scale, text components

**22 Dec 2026, approved by Augustin.** Amends 006 (body 16 everywhere) (026 Heading defaults stay). Built the same day (PR #92).
**Corrected 23 Dec, Augustin, before release:** headings no longer change with the text size; H4, H5 and H6 each have their own size.

## 1. Text size follows where it is read
| Where | Size name | Body text |
|---|---|---|
| Apps | Medium | 14 |
| Websites with little text | Large | 16 |
| Blog articles | Extra Large | 18 |

Code: `<Section textSize="md | lg | xl">`, set once; `lg` when nothing is set.

**Headings: one scale everywhere, one style per level**
| H1 | H2 | H3 | H4 | H5 | H6 |
|---|---|---|---|---|---|
| heading/lg 32 | heading/md 28 | heading/sm 24 | title/lg 20 | title/md 16 | title/sm 14 |

- In blog articles, stop at H4: H5 and H6 are smaller than the text.
- A component picks the style that fits its space, whatever the level: app page title 24 (**Page Header 20 → 24**), dialog and side panel 20, card and small panel 16.
- Display (40 and up) = hero titles only.

**Why:** "body 16 everywhere" was wrong for dense apps and small for long reading. Tailwind Typography has the same three text sizes, Carbon splits product (14) and editorial (16). Atlassian's headings are one scale apart from the body, with the same six sizes, and its app page titles are 24.

## 2. `caption` removed
Same values as `body/xs` (12/16), which came a day later. One name is enough. HTML `<caption>` and `<figcaption>` are elements, not styles.

## 3. Around a title
- **Small label above a title** (R1): `label/sm`, `text/subtle`, sentence case. No new style.
- **One coloured part in a title** (R2): one word or short phrase in `text/brand/default`, only in display and heading styles. The title must make sense without the colour.

## 4. Components
- **Rich Text View:** Size Medium / Large / Extra Large. Links are Inline (underlined). Code Block, tables, Metadata List and footnotes keep their size.
- **Blockquote:** + Extra Large (18, source 16).
- **In code:** Link, Inline Code, Keyboard Key, Blockquote, **Text List** (bullets and numbers in running text; List stays for interface rows), Visually Hidden.
- `Text` has no `code` variant any more: Inline Code or Code Block. **The Figma `code` text style stays** (Augustin).
- Keyboard Key: the prop is `look` in code (`style` is an HTML attribute); a symbol gets a spoken `name` (⌘ = Command).

## Known
- The Figma plugin can't load GT Flexa: 13 titles (Page Header 1, Rich Text View 9, Stat 3) are bound to the heading variables, not linked to the text style. Same look. Link them by hand when convenient.

## Rejected
- Body 16 everywhere.
- Headings that grow with the text (22 Dec version): three scales to remember, and H4 to H6 looked the same.

## Open (23 Dec)
- **Tables:** text 14 for now, one size. A 16 option for all cells is to be decided: each size would set every part (text, Tag, Avatar, Link…), since a Tag is one step smaller than the text.

## Added 23 Dec (Augustin)
- **Tables in Rich Text View** line up with the paragraphs: no space before the first column or after the last. Not a variant of Data Table, which keeps its 16.
- **Every title is tied to the scale:** Top Bar title = `title/md`; Stat Large value = `numeral/sm` in GT Flexa (40 on phones, 48 on wider screens).

**Amended 24 Dec 2026 (074):** Display is also allowed for section titles on websites (`display/sm`, 48 / 40), never in apps.
