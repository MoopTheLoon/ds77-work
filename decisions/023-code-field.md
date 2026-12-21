# 023 · Code Field (one-time code)

Date: 10 Dec 2026 · Status: decided, built in Figma (Components → Code Field) · Options: Work 030
**Amended:** 13 Dec 2026 (Work "039") — digits follow the field text rule: 14 / 14 / 16 (was 14 / 16 / 18).

## Decisions
- **Look: boxes (A), one box per digit.** Grouping is optional, with a dash.
- **One real input in code.** `type="text"`, `inputmode="numeric"`, `autocomplete="one-time-code"`, `maxlength` = length. The boxes are only drawn over it, so paste, SMS autofill, password managers and screen readers work. Never one input per digit.
- **Length and grouping by slot:**
  - The `Boxes` slot takes `Code Box` and `Code Separator`. You add as many as the code needs; it starts with 6.
  - This follows our "repeated items = slot" rule. There's no Length or Grouped property.
  - Both items have no dot in their name, so they can be picked from other files.
- **Sizes = field sizes, box = square control size:** Small 32 · Medium 40 · Large 48. **Large is the default**, because these codes are mostly typed on phones (and a one-code page is "the page's only job", 017). No Extra Large.
- **Digits = the field text rule (amended 13 Dec):** 14 (`body/sm`) in Small and Medium, 16 (`body/md`) in Large, regular weight, like every field. Bold title or heading styles looked too heavy. Tabular figures in code.
- **States:**
  - Code Field: Rest · Focused · Error · Disabled · Read-only. Same tokens as Text Field.
  - Code Box: the same states plus Hovered, because hover happens on one box. `Show Caret` is for the empty focused box.
- **Error:** every box gets the danger border, plus a message in Help Text.
- **Separator:** dash 8 × 2, `background/neutral/bold` (3:1), same gap as the boxes (`space/gap/xs`).
- **Recipe:** fields. Label Row and Help Text are reused; only the middle part (the boxes) is new.

## Rejected
- B as a separate look: grouping is just a Separator in the slot.
- C, one plain field (GOV.UK): simplest, but it's just a Text Field and gives no box look.
- Length as a property (4 · 6 · 8): a slot is more flexible and follows our rule.
- Title or heading text styles: too bold.
- Digits one step above the field rule (14 / 16 / 18, until 13 Dec): no reason to differ from other fields.

## Sources
- web.dev / Chrome: one input with `autocomplete="one-time-code"`; draw segments with CSS if needed.
- GOV.UK "Confirm a phone number": one input, wider letter spacing.
- Tabler, shadcn: boxes drawn over one input.
