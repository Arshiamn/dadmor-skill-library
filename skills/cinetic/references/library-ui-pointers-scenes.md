# Library: product UI — Inputs, pointers, scenes and joins

Detail for [library-ui.md](library-ui.md) — a caret, a file, an extruded cursor, a cooling log, skeleton bars, and the scenes that assemble, launch, swap or clear. Its design bar and shared parts apply to every piece here.

## Inputs and pointers

### DotCaret

A dot hovering over a browser toolbar drops into the address field and stretches into the caret; the placeholder and tab
icon go, the field widens and the view pushes in; then a query types in fresh ink.
```tsx
<DotCaret L={lookLight('#2B5BFF', '#F0F0F0')} at={T.search} dropAt={10} text="brand assets from the spring shoot" typeAt={30} />
```
- Numbers: the drop 3 f ease-in, stretching 2.2 times tall; the caret thins to 2.5 px in 3 f; the field widens 1.7
  times over 6 f from +3 f; the bar pushes 1 to 1.15 over 8 f.
- Caution: the dot should come from the shot before (a full stop, a ball, a cursor).

### FileDrop

The pointer brings a file in from the lower right on a decelerating arc; the file hangs from its tip and swings as a
damped pendulum, then drops into the composer's attachment slot; the send button cuts on and the box grows taller.
```tsx
<FileDrop L={lookLight('#C4623E', '#F3F1EC')} at={T.attach} file={{ name: 'Lease agreement.pdf', size: '2.4 MB · 18 pages' }} greeting="What should we look at?" />
```
- Numbers: travel 9 f on the pointer's arc, settle 6 f; the swing's period 12 f, about 30 degrees in flight, settled in
  20 f; drop 5 f (scale 1 to 0.9); send button and growth 8 f later (22 % upward in 4 f).
- Caution: one file with a real name.

### Cursor3D

A chunky extruded arrowhead (satin top, a darker side wall, a contact shadow tinted to the ground) that glides onto its
target, presses into its wall and rests with a slow tilt. Takes the same `keys` and `clicks` as `Pointer`.
```tsx
<Cursor3D keys={[{ f: 10, x: 1300, y: 1070 }, { f: 30, x: 1080, y: 730 }]} clicks={[34]} color="#9FB0F7" ground="#33407A" />
```
- Numbers: press 3 f in, 6 f back: scale 0.9, the wall to 0.55 of its depth, the shadow's offset halved; wall 13 % of
  its size; shadow (+0.11, +0.2) of its size; idle tilt 4 degrees; size 5.5 % of the frame height.
- Caution: one per film, for a soft three-dimensional look; the target changes state on the press.

### RowCool

A progress log under a shimmering header: rows step on one at a time (an outline icon on a thin rule, a verb, a grey
line of detail); each verb lands in its icon's colour and cools to the ink, and each arrival nudges the block up.
```tsx
<RowCool L={lookLight('#2B5BFF', '#EEF0F3')} at={T.work} card rows={[{ icon: 'Search', color: '#2B6BE8', verb: 'Searching', detail: '42 shots across three shoot days' }, ...]} />
```
- Numbers: arrivals every 10, 8, 12, 10, 9, 8 f; a row fades in over 8 f (exponential out); the verb holds its colour
  3 f and cools over 9 f; the block stays centred, so it glides up half a row per arrival (critically damped from rest,
  half-way in 3 f); on its `card` the new row is revealed by the card's growing edge; the shimmer crosses in 24 f.
- Caution: one colour per kind of step, four to seven rows. Put it on its own `card` (it grows with the log): a fixed
  card drawn round it sits empty while the first rows arrive.

### SkeletonSweep

Tinted skeleton bars, measured to the text that will replace them, cascade in one row a frame; a warm band then sweeps
across, warming the bars ahead of it and turning them into the text behind it.
```tsx
<SkeletonSweep L={lookLight('#E07A2E', '#FFFFFF')} at={T.answer} lines={[{ text: 'Brief: spring campaign', scale: 1.3, weight: 640 }, { text: '...', bullet: true }]} />
```
- Numbers: a row a frame, each widening 0.2 to 1 in 3 f; the sweep at rows + 8 f (rows + 1 f for one or two lines, so
  a lone bar never holds), 14 f ease-in-out; bars warm within 0.3 of the block ahead of the band.
- `plate` (true: the look's surface; or a colour): a card behind the block, padded one text size, that opens with the
  first bar and grows down with the rows, never standing empty. With a plate of your own (a notice's box), start `at`
  on its first frame, not when it has finished growing.
- Caution: never leave the bars standing as content. It is a loading state for a drafted answer, not a way to set a
  claim: a single bar on a plate reads as an empty slab with a loading bar; set a claim with a type piece.

## Scenes and joins

### BentoFly

On a cut, photo tiles, solid tiles, discs and a pill arrive from every side already moving and brake into a bento grid.
```tsx
<BentoFly L={lookLight('#1E3A5F', '#F4F1EA')} at={T.world} cols={4} rows={3} tiles={[{ c: 0, r: 0, cw: 2, kind: 'photo', src: 'img/...', from: 'left' }, ...]} />
```
- Numbers: 70 % of the travel done on the first frame (less for late tiles), the rest in 12 f expo-out; delays 0-7 f;
  radius 20 % of a tile's height; gutter 1.4 % of the frame width.
- Caution: put the cut on its first frame; real pictures; one or two solid tiles.

### SendLaunch

The send button is pressed and lifts away up and to the right while the composer falls out of the bottom of the frame;
on the cut a small spark of square pixels glows low on a dark ground and leads the next window in from the lower right.
```tsx
<SendLaunch L={lookDark('#E8E8EA', '#0F0F10')} at={T.send} prompt="Build a booking app for a climbing gym" window={<AppPane ... />} winW={1190} winH={756} />
```
- Numbers: press 3 f; the button rises 0.27 of the frame over 8 f (ease-in); the composer falls from +2 f over 6 f with
  a 20 px smear; the cut at +8 f; the spark's light fades in 9 f, its squares fall out by +20 f; the window enters at
  +11 f, 70 % in by +17 f, settled at +24 f, a 30 px horizontal smear clearing.
- Caution: the window is the answer to the prompt, in the same product chrome.

### BackdropSwap

A phone holds its place at the centre while the pictures behind it hard-cut every five frames; the phone shifts a few
pixels and a degree with each (so both sides of every cut move), and its shadow falls on every one.
```tsx
<BackdropSwap at={T.world} every={5} backdrops={[{ src: 'img/...' }, { color: '#1E4E8C' }, ...]}><Wallet /></BackdropSwap>
```
- Numbers: exactly `every` frames each; at most 0.4 % of the frame, 1.5 degrees and 2 % of scale per backdrop.
- Caution: backdrops that share a colour with the screen; at most eight.

### FloodAway

The cards round a line flood one by one with a saturated colour, keeping their shape and corners, then blow away
outward at once, the outer ones first, turning edge-on as they go. It clears the frame and leaves the line.
```tsx
<FloodAway cards={[{ node: <Notice ... style={{ width: '100%', height: '100%' }} />, x: 0.17, y: 0.2, w: 0.29, h: 0.13, rot: -3 }, ...]} at={T.clear} color="#2F45D0" radius={31.5 / 140} />
```
- Numbers: a card floods in 3 f (its own corners, a lit top edge, no defocus), 1-3 f apart; from `blowAt` (6 f) outer
  cards first, 1 f apart, never before a card has flooded, 12 f quadratic ease-in (moving from the first frame), 0.28
  of the frame width outward, turning 80 degrees, a motion blur of at most 4 px; no card holds flooded more than 8 f.
- Caution: the cards must already be there; the line stays sharp; each node fills its w x h box and `radius` matches
  its corner, or the flood will not cover the card exactly.
