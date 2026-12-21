# Audit, 21 Dec (morning review)

Augustin reviewed last night's work and found too many misses. This audit covers every point he raised, then a side-by-side check of each component built 20–21 Dec: Figma, test page, contract.

## 1. What went wrong last night
| Miss | Cause | Fixed |
|---|---|---|
| Work 114–118 placed at the top of the file | the separator I placed them against (110:26424) no longer exists, so they went to index 0 | moved after ⏳ 111, in number order |
| Code Block "no outline, no line count, colour code" treated as options | read as a question; it was an instruction | applied in Figma, test page, contract |
| Combobox menu (Select all / options / Clear all + Done) not applied | drawn only | built on the test page, Figma description, Work 117 v2 |
| Markdown: "use our table" + "what else isn't ours" not answered | skipped | full map below; 118 applied |
| Bottom Bar: I changed paddings per item | misread the bug | reverted; real bug fixed (see 2) |
| Rich Text Editor marked "waiting for a pick" | "E1 and E2 look good" was a yes | built (E1 + E2 extras + M1) |
| Syntax colours drawn without checking contrast | rushed | measured: see 114 |
| Work drawings: spaces dropped, ligatures, chips under the chevron | drawing bugs, not checked closely | redrawn and checked by screenshot |

## 2. Point by point
- **Bottom Bar.** Cause found by filming frames: on click both labels were open for one frame (bar 320 → 285, a jump). Fix: each label animates to its measured width, same duration and easing, so the bar changes width once and smoothly. Paddings = Figma (unselected 56 fixed, selected hugs, 16 sides). Reduced motion: no animation.
- **Combobox.**
  - Padding: one inset on every side = (box − chip) / 2. Figma had the same fault (chips ~16 in, 4 above), so both are fixed.
  - Single: back to the normal Input inset.
  - Chips 24 inside a 40 box (C2) on the test page. Figma has no 24 chip yet, so C1 / C2 is still open (Work 117). (Later on 21 Dec: page put back to Figma's 32 until decided.)
  - Behaviour research: chips inside the box is the common pattern (Calcite, Dialtone, Fluent, Benevity Skyline); Carbon and Telerik use one count tag; Polaris puts tags under the field. Ours (one line at rest + "+N more", wrap when focused, 3 lines max) matches the common pattern. "+N more" now tells screen readers what it hides.
  - Menu: Select all, Divider, options, Divider, Clear all (Subtle) + Done (Solid). Single menu: check on the picked item, like Select.
- **Markdown.** The test-page table now matches Table Cell / Header Cell exactly (40 rows, 16 sides, label/sm subtle header, body/sm cells, 1 px line). See section 4 for every part.
- **107 List.** The test page showed only the 3 looks; now it has every 107 example. Missing in Figma: **Level 2** (approved in 107): added as a boolean (indent = Start box width).
- **114 Code Block.**
  - S1 is shown in 7 languages, light and dark. Copy positions drawn: A 2 px, B same padding as the code, C centred on the first line.
  - **Finding:** every "strong" accent is about 15:1 on the code fill, the same as body text, so the hues barely show. Readable syntax colours need a softer accent text step (≈7:1, AAA). That is a foundation change and waits for Augustin.
  - Geist Mono draws `<!--` and `->` as arrows (ligatures). Figma can't turn them off; code turns them off.
- **115 Inline Code.** Shown next to Citation, 5 pairings. A circle only fits 1–9.
- **116 B3.** Built: Figma Data Table (both looks), test page. Table Row gets **Selected Hovered**.
- **117.** F2 bottom padding fixed (8 + 24 × 3 + 4 × 2 + 8 = 96). Chevron stays on line 1. D1 v2 drawn.
- **118.** Applied in Figma and the test page.
- **Rich Text Editor.** Built: Rich Text Editor (Toolbar 045 + Content slot + Footer; Rest / Focused / Error / Disabled; Show Toolbar / Show Footer), Comment Box (Rest / Focused / Disabled), test page demo.

## 3. Side by side: Figma, test page, contract
| Component | Found | Done |
|---|---|---|
| Side Navigation | test page lacked Reports and the Help footer | added |
| Rail | test page lacked logo and Inbox badge | added |
| Top Bar · Page Header | ⌘K keys against the edge (test page) | 10 px from the edge |
| Bottom Bar | animation jump | fixed (2) |
| Number Input | matches | — |
| Combobox | padding wrong in Figma and test page | fixed (2), chip size open |
| Calendar · Date Picker | examples ignored 113; Disabled not struck; Past lost its Day binding; weight unified | examples redone; Disabled struck; binding fixed; SemiBold override for Today / Selected / range ends (contract note) |
| List | 107 examples missing on test page; Level 2 missing in Figma | both added |
| Data Table · Table Row | B3, Selected Hovered missing | built |
| Inline Code · Code Block | outline, line numbers; set shrunk to 48 px | removed; set resized |
| Blockquote | matches | — |
| Timestamp | all formats showed "12 min ago" | property removed, each format shows its example |
| Rich Text View | no table, footnote, definition list or highlight; raw spacers; gap before commas | added; spacers bound to gap tokens; spacing fixed |
| Stat | test page value in display font at 500 | test page fixed (title/lg, Geist 600) |
| Metadata List | matches | — |
| Citation · Citation Source | title was plain text | inline Link style |
| Docked Panel · Resize Handle | matches | — |

## 4. Rich Text View: what each Markdown part is built from
| Markdown | Component | State |
|---|---|---|
| # … ###### | title/lg, title/md, body/md/strong, body/sm/strong, label/sm, label/sm subtle | ✅ |
| paragraph, **bold**, ~~strike~~ | body/md + weights | ✅ (italic parked) |
| [link] | Link (inline) | ✅ |
| `code` | Inline Code | ✅ (padding: open subject 1) |
| ``` | Code Block | ✅ (layout: open subject 2) |
| > | Blockquote | ✅ |
| - [ ] | Checkbox (Checkbox Group spacing) | ✅ |
| --- | Divider | ✅ |
| ![image] | Image | ✅ |
| table | Table Header Cell + Table Cell (Plain) | ✅ |
| footnote [^1] | Citation + Citation Source | ✅ |
| definition list | Metadata List Plain | ✅ |
| ==highlight== | background/warning/default + text/default | ✅ |
| - / 1. lists | typographic prose lists | ✅ |

## 5. Still open
See `open-subjects.md`.

## 6. Limits to know
- GT Flexa Mono is not installed in Figma, and the test pages have no web font files for it.
- The Components library is not published yet, so Work drawings are hand copies of the real specs.
