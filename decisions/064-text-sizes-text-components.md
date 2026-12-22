# 064 — Text sizes, heading ladder, text components

**22 Dec 2026, approved by Augustin.** Amends 006 (body 16 everywhere) and 026 (Heading defaults). Built the same day: Figma Foundations + Components, code, test page (PR #92).

## 1. Text size follows where it is read
| Where | Size name | Text | H1 | H2 | H3 | H4 |
|---|---|---|---|---|---|---|
| Apps | Medium | 14 | 24 | 20 | 16 | 14 |
| Websites with little text | Large | 16 | 28 | 24 | 20 | 16 |
| Blog articles | Extra Large | 18 | 32 | 28 | 24 | 20 |

- One ladder of six existing styles: title sm / md / lg (14 / 16 / 20), heading sm / md / lg (24 / 28 / 32). One step per level; bigger text starts one step higher. H5 and H6 look like H4.
- In apps: page title 24, dialog and side panel title 20, card and small panel title 16. **Page Header title 20 → 24.**
- Display (40 and up) = hero titles only.
- Code: `<Section textSize="md | lg | xl">`, set once; `lg` when nothing is set.

**Why:** "16 everywhere" was wrong for dense apps and small for long reading (Augustin). Tailwind Typography has the same three sizes, Carbon splits product (14) and editorial (16), Atlassian uses its largest body for blogs and one heading size for app page titles, a smaller one for dialogs.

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
- The Figma plugin can't load GT Flexa: 7 titles (Page Header 1, Rich Text View 6) are bound to the heading variables, not linked to the text style. Same look. Link them by hand when convenient.

## Rejected
- Body 16 everywhere; heading sizes picked one by one; a seventh size.
