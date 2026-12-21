# Library: product UI — Stacks, lists and grids

Detail for [library-ui.md](library-ui.md) — notices and cards that stack, and lists, boards and weeks that open, travel or fill. Its design bar and shared parts apply to every piece here.

## Stacks

### NoticePile

One notice lands alone and is held, then a second, then faster and faster in a pile with depth; optionally the pile
folds back into one with two lips. For "it keeps coming" (orders, messages, sign-ups).
```tsx
<NoticePile L={lookDark('#FF7A3D', '#0E0F13')} items={orders} at={T.pile} hold={40} collapseAt={128} y={300} w={1080} size={40} />
```
- Numbers: the first lands by shrinking 1.30 to 1.0 over 12 f with blur 28 to 0; each later one rises 120 px into the
  front slot along 59, 76, 87, 93, 96, 98, 100 % (6 f) from scale 0.95 and 6 px blur; older ones step back a slot:
  scale 1, 0.943, 0.894, 0.849, 0.807, blur 0, 1.2, 2, 2.8, 5, dimmer, and lower by a step that shows each one's whole
  text (title and body) below the one in front, only its top padding under it. Gaps after the first: hold, 18, 11, 8,
  6, 5, 4, 4, 3. Collapse: back to front, 2 f apart, 9 f ease-in each.
- `stack="lips"`: a tight pile instead, each one behind showing only a rim of its card, no text. `pitch` sets the step
  in px (never so that a text line is half hidden).
- Caution: hold the first one 30-45 f; keep every item's text real and different.

### CardFan

A card lands by shrinking and fans its siblings out from behind it, holds, folds them back and leaves upward. For "it
is connected to the rest".
```tsx
<CardFan at={T.fan} w={1000} h={204} lift={0.46} cards={[<Notice ... />, <Notice ... />, <Notice ... />]} fanAt={26} foldAt={72} exitAt={86} />
```
- Numbers: landing as NoticePile's first, gliding 340 px in from the left on an exponential tail (half-life 3.5 f), out
  of a focus blur of `blur` px (12) that halves every 2.5 f (sharp in about 8 f, never a smear); each card behind slides
  out 8 f, 4 f apart, up `lift` of the card's height and left 0.07 of its width, the group turning `turn` degrees (1.5;
  0 keeps it square to the frame); fold 9 f ease-in; exit up, each step 1.5x the last (12 f), with a vertical smear.
- Caution: short titles on the cards behind; their bodies stay hidden.

### BannerPop

A banner grows out of its icon: a blurred pill with only the glyph (or `n.mark`) widens to the right in 4 f as it
sharpens, a badge pops, the title and body arrive by word (each word rises 0.3 em into place in its own ink: no blur
and no colour smear; `born="#hex"` brings back words born in a colour that de-blur), the banner rises 56 px and a
sheen crosses it once. Placed by transform.
```tsx
<BannerPop L={lookDark('#5B86FF', '#111216')} at={T.banner} n={{ title: 'Assistant', body: 'Want me to test a lower price this week?', time: 'now', icon: 'Tag' }} w={1340} size={42} />
```
- Numbers: width 0.15, 0.3, 0.62, 0.9, 1 on frames 0-4, blur 8 to 0; badge at +3 f; words every 2 f from +4 f; rise
  56 px on an exponential tail (half-life 4 f); sheen at `sheenAt` (44 f), 10 f.
- `leaveAt` and `leaveTo` (`'right'`, `'left'`, `'up'`): it leaves whole, accelerating over 14 f (each step 1.3x the
  last), fully clear of the frame on its last drawn frame, never fading and never removed mid-flight. Sideways when a line sits above it: `<BannerPop ... leaveAt={T.cue + 50} leaveTo="left" />`.
- `badge` defaults to notification red: set it in an invented palette.
- Caution: one line of body; for more, open it (RowExpand).

## Lists and grids

### RowExpand

An inbox in its window (folders and labels in the sidebar, a list header with a count and search) whose row opens in
place into the message: a pointer arcs onto the row, the whole row takes the hover fill, the press dips it 1 %, and the
row's own box grows into the message card over the list; the avatar, sender, time and subject are the same objects and
travel to the header, the unread dot clears, then the body blocks and the action bar (Reply with its key hint) rise in.
The pointer moves on to Reply and hovers it. `closeAt` folds it back.
```tsx
<RowExpand L={lookLight('#2B5BFF', '#E9EBEF')} rows={mail} index={1} at={T.inbox} openAt={46} closeAt={124} toLine="to me · Tuesday 14 May" detail={[<Para />, <LineItems />, <Attachment />]} w={1680} h={900} size={31} mark={<Brand ... />} />
```
- Rows: `{ from, color, time, subject, preview, unread, tag: { label, color }, attach, mark }`; 4 rows at size 31 in a 900 px
  pane. `mark` draws a logo or icon in the avatar's place (a company's mark, an app tile), in the row and in the opened
  header.
- `rowExpandGeometry({ index, x, y, w, h, size }, frameW, frameH)` returns the closed `row` box, the opened `card` box
  and the `reply` button's centre in frame px, for a pointer or a turn of your own (`pointer={false}` hides the built-in
  one): `const g = rowExpandGeometry({ index: 1, w: 1680, h: 900, size: 31 }, 1920, 1080);`
- Numbers: hover fill 4 f from 12 f before the open; press 2 f before; open 20 f along `cubic-bezier(0.3, 0, 0.1, 1)`
  (position, size, radius 0.5 to 0.95 of the size, shadow level 1 to 6); subject grows 1.45x; detail blocks rise 18 px,
  3 f apart, from +10 f; pointer on Reply at +48 f; close 18 f.
- Caution: give the message real content (an amount, line items, an attachment); keep previews short enough for one line.

### PickList

A command palette: a query typed at a believable pace, and from the first key the list travels in one decelerating move
until the `target` row sits in the fixed highlight band (which spans the whole row); on landing the band rings, the row
shows its Enter hint, the palette pushes in 3 %, then the footer's Enter key presses and a check pops.
```tsx
<PickList L={lookLight('#2B5BFF', '#E9EBEF')} rows={people} target={11} query="lea" at={T.pick} dur={36} w={1320} size={30} />
```
- Rows: `{ name, role, color, presence, status: { label, color }, trail }`.
- Numbers: typing at 8 characters a second from +12 f; travel `dur` along `cubic-bezier(0.25, 0.6, 0.1, 1)` from the
  first key + 2 f, rows blurred at most 1.6 px while fast; ring 2 px over 8 f plus a second ring 14 px out fading; push
  1 to 1.03 over 24 f; Enter at `pickAt` (16 f) after landing.
- Caution: 12 rows or more so the travel reads as a search; the query should match the target's name.

### BoardDrag

A project board in its window; the pointer picks up one card and drops it in another column. The card lifts (scale
1.04, tilt 2.5 degrees, top shadow), its column closes the gap, it rides the pointer along an arc, the target column
opens a dashed placeholder and the cards below step down, and on release it settles into the slot while both column
counts change.
```tsx
<BoardDrag L={lookLight('#E8572A', '#ECEBE8')} columns={columns} from={[0, 0]} to={[1, 0]} at={T.board} pressAt={42} dur={30} w={1680} h={900} size={30} />
```
- Cards: `{ id, title, tag: { label, color }, who, whoColor, due, comments, checks }`; three per column at most (four
  after the drop) at size 30 in 900 px.
- Numbers: hover 4 f from 10 f before the press; lift 8 f; gap closes 10 f from +4 f; drag `dur` along
  `cubic-bezier(0.4, 0, 0.15, 1)`; placeholder opens 10 f from 45 % of the drag; settle 10 f.
- Caution: keep titles to one line at the column's width.

### StepList

A stepped list carousel: a tile with four accent star ticks shows the active item's icon; beside it the active label is
big in the ink and its neighbours fade by distance. Steps accelerate. For "every format, every kind".
```tsx
<StepList L={lookLight('#E8572A', '#F4F4F2')} items={[{ label: 'Video', icon: 'Video' }, ...]} at={T.formats} every={[10, 8, 7, 6, 5, 5, 4, 4, 4]} size={84} />
```
- Numbers: each step one pitch (1.25 of the size) on an exponential arrival (half-life 1.1 f: 70 % in 2 f, the tail
  running on through the hold); the icon swaps by cut; neighbours at 55, 28, 10 %, blended by distance, with up to
  1.4 px blur.
- Caution: 8 items or more, short labels; under 4 f a step the labels stop being readable.

### TaskRun

Rows join a card one by one with a stepping spinner; when the next arrives the previous closes (spinner to a check that
pops, the label to the done word, the title to the ink); the cadence accelerates, the card scrolls once full, the header
(with `mark`, or a glyph tile in the accent with `icon`; with neither the title stands alone) counts "n of N". The card
grows with its rows from its top edge (`grow`, default true), so it never opens as a half-empty slab.
```tsx
<TaskRun L={lookDark('#4F7BFF', '#0B0C10')} at={T.build} title="Setting up your store" working="Setting up" done="Created" doneAt={78} tasks={tasks} w={1180} size={38} />
```
- Numbers: gaps 12, 11, 10, 8, 6, 5, 4, 3, 3; a row fades and rises 20 px in 4 f while the card grows a row height on a
  settle (half-life 3 f); a closing row shows its check already drawing on its first frame (no bare dot), then the done
  word and the ink cross in over 4 f; scroll one row in 6 f.
- Caution: leave 10 f after `doneAt` before cutting.

### CalendarWave

A week fills in a wave: a calendar card (mark, month, Today, a Day / Week / Month switch, day heads, hour lines, a now
line across today); each event appears as a pale ghost of its colour in a wave crossing the week diagonally, then takes
its tint, colour bar, title and time.
```tsx
<CalendarWave L={lookLight('#2B5BFF', '#E9EBEF')} events={[{ day: 0, start: 9, len: 1, title: 'Stand-up', color: '#3D6BFF' }, ...]} at={T.week} wave={24} w={1680} h={900} size={33} />
```
- Numbers: event start `at + (distance ^ 0.85) * wave`; ghost scale 0.92 to 1 in 5 f, colour and text 6 f, 5 f later;
  the now line draws across today in 10 f after the wave.
- Caution: one-hour blocks hold a title and a time at size 33 in 900 px; no purple or green unless they are the
  product's own colours.
