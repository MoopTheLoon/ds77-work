# 083 — Table and Pagination: what was missing

**25 Dec 2026, decided by Augustin**, from his Sanofi table and pagination. Completes 056 and 043. Drawn with our own parts.

## Table
- **Title and description:** a Section Header above the table, not inside.
- **Filters line** under the toolbar: active filters as Chips, Clear all.
- **Column title:** a click sorts (Type Sort) or opens a menu: sort, move, hide (Type Menu). One type per table. A second line is possible, for a unit.
- **Columns menu** (Table Columns Menu + Table Column Item): search, a handle and a Switch per column, hidden columns below a line. The first column is locked. Changes apply right away.
- **Dragging a column:** the original stays in its place, a copy of the whole row follows the mouse, a line shows where it lands. Escape cancels. Keyboard: up and down arrows on the handle.
- **Groups:** Table Group Row (grey, name, "3 rows"). Rows inside look normal. Column widths never change.
- **Row that opens:** cell Collapsed / Expanded + Table Details Row.
- **First column as a title:** cell Row Title, grey, for comparing (plans, versions). Not for groups.
- **Selection:** "2 of 60 selected" + Select all 60.
- **Footer:** range, Rows per page, page list.

## Pagination
- **Size:** Small 32 (tables, panels), Medium 40 (websites, phones).
- **Page List:** "Page 3 of 12" with a Select to jump.
- **Previous Next:** two buttons with words, for a blog or a guide.

## Later
Search words in bold, edit in a cell, disabled row.

## Rejected
- Search under each column title, star, dragging rows, striped rows, vertical lines, a third row height, cards on phones (we have List Items).
- First and Last buttons, neutral colour for the current page.
- Moving the row itself while dragging: you lose where it came from.
