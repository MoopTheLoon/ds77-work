# Real screens rebuilt with DS:77 — what was invented, what's missing (21 Dec 2026)

Test: three real products rebuilt on the coded test pages (https://claude.ai/artifact/C6ordhnf1eGj2chXyiu5db), tabs **Moop Studio** (www.moop.studio) and **Apps** (Flick · Inbox, Flick · Flick, Ritual · Habits, Ritual · One habit). Built on `ds77.css` from `main` (20 Dec) and the test page's own component CSS.

"Invented" = a choice made without a DS:77 rule or component: someone building a real product would have to guess too. Each one is a question to answer, not a decision.

---

## 1. moop.studio

### Invented
| What | What I did | Why it's a guess |
|---|---|---|
| Page width and side margins | content max 1264 (79rem), side padding 64, sections 64 apart | Layout (009) covers app frames; no rule for marketing pages, section spacing or a narrower reading width |
| Tinted bands (hero, "Let's talk!") | `background/brand/default` (grade 10) as a full-width band | No tinted page / section surface. The site's lavender is ~grade 5: closer would need a `brand/subtle` fill |
| Big headline | `display/sm` 48/56, last words in `text/brand/default` | No rule for an emphasised word in a headline |
| Eyebrows ("Lead design systems designer…", "About", "Let's talk!") | `code` mono style in brand colour, sentence case | No eyebrow / overline style. The site uses all caps, which 006 forbids |
| Service numbers 01–04 | mono, `body/md`, brand colour | Same: no style for it |
| Stats (5 / 100+ / 200+ / 900+) | `neutral/subtle` tile, mono numbers `heading/sm`, mono `body/xs` label | **Stat** isn't built (033 lists it as missing) |
| Project list (More work) | picture + title + text, no card shell, state layer on the picture | No "media item" / project card pattern; Card (033) always has a surface |
| Screenshots | `neutral/subtle` + icon, ratio 1264 / 817 | Image ratios (033) don't include this one; real pictures couldn't load |
| Client logos | names as text | No Logo / logo strip component |
| Header | sticky white bar, Avatar Small + name in the display font, Contact = Button Solid Neutral Large | No Top Bar / site header (roadmap) |
| Footer | name left, three Links Subtle right | No footer pattern |
| Availability | Status Dot Success + bold part + subtle part in one line | Status Dot (046) has one label, no rich text rule |
| "Book a 30-min call" | Button Solid Brand Large Round with an icon at both ends (calendar + `arrow_outward`) | No rule on an icon at both ends, or on an "opens another site" icon |
| "Download CV" on the band | Button Outline Neutral with a `surface/raised` fill (local override) | Outline is see-through: on a tinted band it looks weak. No "on tinted surface" rule |
| Skill tags | category Tag, Blue accent | Colour picked to match the site; Tags have no meaning, so any hue works |

### Missing from DS:77
- **Site header / Top Bar** and **footer** (patterns).
- **Stat** (number + label, optional trend).
- **Eyebrow / overline** text style (or a rule: use `label/sm` + colour).
- **Tinted section surface**: a lighter brand fill than `background/brand/default` (foundation: needs Augustin).
- **Marketing layout rules**: content width, section spacing, bands.
- **Logo strip** and **media item / project card** patterns.
- **GT Flexa / GT Flexa Mono** can't load in tests (licence): display text falls back to Geist and looks lighter.

---

## 2. Flick (Inbox + Flick view)

### Invented
| What | What I did | Why it's a guess |
|---|---|---|
| Bottom navigation | floating pill on `surface/overlay` + overlay shadow, 3 items 64 tall (icon 24 + `label/sm`), current = selected tint, Badge dot on Inbox; add button = Icon Button Solid Brand Round XL (64) beside it | **Bottom Bar** isn't built (roadmap); no FAB rule either |
| Article rows | meta line (unread dot, 16 px source square, source · author · time in `body/xs`), title `body/md` strong, 2-line summary `body/sm`, Tags, 64 px thumbnail radius md, 1 px dividers, state layer on hover | **List Item** isn't built |
| Source icon | 16 px square, radius xs, one letter on `neutral/solid` | No favicon / source icon component |
| Topic filters | Filter Chips with a Neutral count Badge inside, in a scrolling row with a fade at the end | 028 allows a badge in a chip, but no rule for a scrolling chip row |
| Bundle card | Card with three 40 px thumbnails overlapping by 12 with a 2 px cut | No image stack (Avatar Group is for people) |
| Unread | Status Dot Brand in the meta line + a Brand solid "Unread" Tag in the Flick view | Category Tags have no solid style (024: soft only); Status Tag is for statuses with a fixed icon |
| "Worth reading" / "Trending" | Orange category Tag / Red dotted Tag | Colours picked by me |
| AI note ("Directly applicable to…") | `auto_awesome` icon + text in `discovery` colours | No AI component (see the AI components project) |
| Keep / More | Icon Button Default Neutral Round Large with a label under it | No "labelled icon button" |
| Article pictures | decorative shapes in accent solids | Placeholder, not a DS rule |
| Titles | Geist / GT Flexa | The app used a serif; DS:77 has no serif family |
| Brand | DS:77 violet | Flick's orange would be its own brand: the token build only makes the default brand |

### Missing from DS:77
- **Bottom Bar** (+ where the main add button goes: FAB or bar item).
- **List Item** with leading / trailing slots and a two-line clamp.
- **Labelled Icon Button** (icon + label under it).
- **Image stack**.
- **AI marker / insight** line (ties to the AI components work).
- **A second brand in code** (orange) and a **serif** option in the Brand layer (006: families per brand).

---

## 3. Ritual (Habits + One habit)

### Invented
| What | What I did | Why it's a guess |
|---|---|---|
| Mobile header | title `heading/md` + count in `text/subtlest`, Icon Buttons Subtle (Neutral filter, Brand add); back = Button Subtle Small with `chevron_left` | No **Top App Bar** (title, back, actions) |
| Habit rows | raised rows (radius lg, padding 12, 8 apart), Icon Tile Small, title + subtitle, trailing check button or ring | **List Item** again; rows as raised cards is my choice |
| Done / not done | Icon Button Round: Outline Neutral empty → Solid Brand with a check | Toggle buttons (014) are Neutral only; no "completion" control |
| Counted habits (1/4, 0/3) | Progress Ring 32 with the value written inside in **10 px** | Ring with a value label isn't defined, and **10 px breaks the 12 px minimum (006)**: needs a rule (bigger ring or label outside) |
| Overdue ("Was due 9 days ago") | subtitle in `text/danger/default` | No rule for a late / overdue state |
| Time-of-day headings | `label/sm` subtle, like a Menu section heading | No list section heading |
| Done today | Progress Bar Medium with a label | OK (036), only the label text is mine |
| Stats | 2 × 2 `neutral/subtle` tiles, number `title/lg` | **Stat** again |
| History | 7-column month grid, days 40 round, done = habit colour solid (`accent/pink/solid`) + on-solid text, today = 2 px accent ring, other months `text/subtlest` | **Calendar** isn't built (also needed for the Date Picker) |
| "To do today" | raised row: ring 40 + text + Button Solid Brand Small Round "Mark done" | No pattern |

### Missing from DS:77
- **Top App Bar** (mobile header) and **Bottom Bar**.
- **List Item** + **list section heading**.
- **Calendar / month grid** (selected, today, out-of-month, marked days).
- **Stat**.
- **Progress Ring with a value inside**, with sizes that keep text ≥ 12.
- **Completion control** (check button that turns brand when done), or a rule to use Checkbox Large.
- **Overdue / late** text rule.
- From the app ideas: swipe to mark done (see the swipe-to-act inspiration in `backlog.md`), widgets.

---

## Missing across all three (most needed first)
1. **List Item** (Flick, Ritual): leading / trailing slots, clamp, dividers, states.
2. **Bottom Bar** + **Top App Bar** / site header (all three).
3. **Stat** (all three).
4. **Calendar** (Ritual, Date Picker).
5. **Eyebrow / overline** style and **headline emphasis** rule (moop.studio, Flick).
6. **Tinted section surface** lighter than `brand/default` (moop.studio): foundation.
7. **Labelled Icon Button**, **image stack**, **AI marker**, **completion control**.
8. **Brands in code** (orange Flick, serif titles): the Brand layer exists in decisions, not in the token build.
9. **Value inside a Progress Ring** without going under 12 px.
