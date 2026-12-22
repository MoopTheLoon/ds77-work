# 062 — Calendar: past days

**Approved:** 22 Dec 2026 by Augustin (19:21, option B on the test page). Closes Work 120. Replaces 113 P1; 113 P2 stays.

## Decided
- **Past days you can pick** (reports): `text/subtlest`, with hover. 6.5:1 in light, 8.1:1 in dark (AA).
- **Past days you can't pick** (delivery, booking): `text/disabled` + line through. No change.
- **Days of other months are hidden.** Grey only ever means "past".
- **Always 6 rows,** so the calendar never changes height from one month to the next.

## Rejected
- `text/disabled` for days you can pick: 3.2:1, below AA, and looks like "can't be picked".
- Keeping other-month days in the same grey as past days.

## Known
- A day of the next month can't be clicked directly: use the arrow. On the keyboard, arrow keys still cross months.
- Some months leave one or two empty rows at the bottom.
