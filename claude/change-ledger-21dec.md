# Change ledger, 21 Dec (night + morning)

Every change since the night session, checked in every place it lives. Checked 21 Dec, 12:00.

**How it was checked**
- **Figma ↔ contract:** every component listed was re-extracted from Figma and compared with its contract. Result: 0 token differences. The only differences are example content inside slots (never in contracts), plus the known Calendar Day note.
- **Test page:** loaded in light and dark, all 60 blocks render, 0 script errors.
- **Roadmap sheet, decision docs, Work pages, PRs:** read and updated.

| # | Change | Figma Components | Contract | Test page | Decision | Roadmap | Work page |
|---|---|---|---|---|---|---|---|
| 1 | Layouts navigation (Nav, Rail, Bottom Bar, Page Header, Top Bar, Docked Panel) | ✅ | ✅ | ✅ (Rail logo + badge, Side Nav Reports + Help added 21 Dec) | 055 | Done | ✅ 091–095 |
| 2 | Button State Loading | ✅ | ✅ | ✅ | 056, 057 | Done | — |
| 3 | Number Input, Dates, Combobox, List, Table, text content | ✅ | ✅ | ✅ | 056 | Done | ✅ 104–109 |
| 4 | Stat, Metadata List, Citation | ✅ | ✅ | ✅ (Stat value = title/lg) | 057 | Done | ✅ 110 |
| 5 | Headings 8 below | ✅ | ✅ | ✅ | 057 | — | ✅ 112 |
| 6 | Past days P1 / P2 | ✅ (examples redone, Disabled struck, Past bound to Day) | ✅ (+ SemiBold note) | ✅ | 057 | update pending (subject 4) | ✅ 113 · ⏳ 120 |
| 7 | Code Block: no outline, no line numbers, S1 colours | ✅ | ✅ | ✅ | 057 | update pending (subject 2) | ⏳ 114 |
| 8 | Data Table B3 + Table Row Selected Hovered | ✅ | ✅ | ✅ | 057 | Done | ✅ 116 |
| 9 | List Item Level 2 + all 107 examples on the test page | ✅ | ✅ | ✅ | 057 | Done | ✅ 107 |
| 10 | Rich Text View (118) | ✅ | ✅ | ✅ | 057 | Done | ✅ 118 |
| 11 | Timestamp formats, Citation Source title = link | ✅ | ✅ | ✅ | 057 | — | — |
| 12 | Rich Text Editor + Comment Box | ✅ (old layout) | ✅ | ✅ (old layout) | 057 | update pending (subject 5) | ✅ 111 · ⏳ 119 |
| 13 | Combobox: menu D1, one line at rest, F2, chevron on line 1 | description + chevron (PR #82 on hold) | ✅ | ✅ (chips back to Figma's 32) | 057 | update pending (subject 3) | ⏳ 117 · ⏳ 121 |
| 14a | ⌘K keys 10 px from the edge (Top Bar search) | — | — | ✅ | — | — | — |
| 14b | Test page: Moop Studio / Apps tabs hidden (kept) | — | — | ✅ | — | — | — |
| 14c | List reorder handle sat low (it picked up the Bottom Sheet handle's padding). Fixed 14:40. Figma List has no drag handle yet | — | — | ✅ | — | — | — |
| 14 | Bottom Bar animation | — (code only) | — | ✅ | — | — | — |
| 15 | Footnotes: same Citation, no ↩ | ✅ (Figma never had ↩) | ✅ | ✅ | 057 | — | ⏳ 115 (subject 1) |
| 17 | Small markers (22 Dec, 059 replaces 058): Inline Code same size as the text, Citation Number 12/16, Source 14/20 or 12/16 | ✅ (font to switch by hand) | ✅ | ✅ | 059 | update pending until checked | ✅ 115 |
| 18 | Code Block (22 Dec, 060): one block, Copy always visible, 4 around, radius lg | ✅ (font to switch by hand) | ✅ | ✅ | 060 | update pending until checked | ✅ 114 |
| 16 | AI components on the roadmap (14 rows) | — | — | — | — | To do | — |

## Found during the rewind (fixed)
- **The test page broke at 11:30.** Removing the "Sent:" line left a stray comma in the script, so the components page didn't run. Fixed at 12:00. Cause: the error check searched for "error" while the checker prints "ERR", so it could never fail. The check now counts page errors and empty blocks.
- **Decision gap:** 110, 112, 113, 107 Level 2, 111, 116, 118 and the review calls were written nowhere. Now in decision 057.
- **Test page ahead of Figma:** Combobox chips were 24 on the page, 32 in Figma (24 isn't decided). Page put back to Figma.
- **Roadmap:** Citation, Comment Box, Date Picker, Menu and Rich Text Editor moved to "Done, update pending" where a subject is open.
- **ds77-work:** the sync PR #3 (055, 056) was never merged. Merged with 057, the open-subjects list and this ledger.

## Second pass (14:40): Augustin's night messages one by one
Every message from 02:48 to 11:54 was checked against the docs. Four were missing and are now written: task-list spacing and code font (057), year / month jump + native picker (057 Parked, backlog), AI components research from the Sanofi page (open subjects, Next). Test-page-only fixes (⌘K, hidden tabs) added above.

## Not Claude's to fix
- **Branch `morning-review-21dec`:** stale, safe to delete (Claude can't delete branches here).
- **PR #82:** hold until subject 3 decides the chevron.
