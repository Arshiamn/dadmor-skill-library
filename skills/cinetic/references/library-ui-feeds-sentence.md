# Library: product UI — Feeds, fills, links and pieces of a sentence

Detail for [library-ui.md](library-ui.md) — feeds that rush to one row, slots and panels that fill, figures that count, and integrations or notes said inside a line. Its design bar and shared parts apply to every piece here.

## Feeds, fills and links

### FeedRush

A comment feed in its panel (title, a "reading" counter with a spinner) fills one row at a time, then scrolls faster and
faster into a vertical smear while the counter races, brakes hard and lands with one row highlighted in the middle.
For "it read all of it and found the one that matters".
```tsx
<FeedRush L={lookLight('#2B5BFF', '#E9EBEF')} rows={feed} target={9} at={T.feed} intro={3} every={8} dur={54} pass={24} total={3412} />
```
- Rows: `{ name, color, time, text }`; 12 or more, all different; `target` is the one it lands on.
- Numbers: intro rows every 8 f (fade-up 6 f, 6 px blur to 0); the rush (54 f, 24 rows) accelerates over its first
  quarter, cruises a fifth at about a row a frame, brakes over the rest; vertical smear 0.11 of the speed in px (at
  most 34 px); the counter is geometric with the travel; the highlight fills over the last 8 f; a 2 % push after
  landing.
- Caution: the landed row's text must be short enough to read whole; the counter is a whole number on every frame.

### GhostFill

Ghost slots round a mark (a shade darker than the ground, fading towards the field's edge) take their colours one app
tile at a time, scattered, the interval shrinking; label pills pop beside a few. For "a whole set of tools in one
place".
```tsx
<GhostFill L={lookLight('#2B5BFF', '#F7F5F0')} at={T.suite} items={[{ c: 0, r: -2, icon: 'Music', colors: [...] }, ...]} cols={5} rows={3} center={<Mark />} labels={[{ item: 2, text: 'Beat sync', f: 52 }]} />
```
- Numbers: a tile from a pale tint to full colour, critically damped (half-way in 2.5 f, settled by about 10 f; scale
  0.94 to 1); the field keeps a slow push and drift from `at` (`idle`, 0.8 % a second); intervals 6, 5, 5, 4, 4, 3, 3, 2, 2, 2, 1 f;
  ghosts 4 % darker than the ground, radius 28 %; tiles 6.2 % of the frame height, pitch 1.42 of a tile.
- Caution: 12-20 filled of 50-70 slots; real tools (`mark`) or distinct glyphs with one colour pair each.

### LinkPanel

Sources stand in a column and the panel rises with its rows waiting (names, blank figures); a bracket connector joins
each source to its row, light pulses run along them, each row lights in the accent as its first pulse arrives, its
figures land and it settles to the surface, and the totals count up in steps.
For "everything flows into one place".
```tsx
<LinkPanel L={lookDark('#3D8BFF', '#08090C')} at={T.links} sources={[{ title, thumb, chip: '1,204 clicks', row: { label, meta, value } }, ...]} totals={[{ label: 'Revenue', from: 3330, step: 37, steps: 9, prefix: '$' }, ...]} />
```
- Numbers: sources drop in with blur on an exponential arrival (half-life 2 f); each connector comes in whole, node to row with a port at each end, over
  6 f, 2 f apart, from +8 f, following the panel as it settles (no end ever in mid-air); pulses 12 f source to row,
  3 f apart, every 24 f, from +10 f; rows light at +22 f, 3 f apart, lit 6 f then settle over 10 f; totals step every
  3 f.
- Caution: three to five sources; the totals must agree with the rows.

### StatCount

Glass stat cards cut on blank over a picture; the figure appears three frames later and counts up in whole numbers at
a steady rate; smaller cards join round it, each at its own rate. For the cost or the scale of a problem.
```tsx
<StatCount L={lookLight('#1F8A8A', '#E9EBEF')} at={T.cost} cards={[{ label: 'Onboarding cost', sub: 'Last month', from: 10, to: 1240, rate: 27, prefix: '$', pill: { label: 'Paid' }, f: 0, cx: 0.24, cy: 0.66, w: 0.21 }, ...]} />
```
- Numbers: a card arrives in 3 f (blur 10 to 0, scale 1.05 to 1); figure at +3 f, `rate` units a frame to `to`; pill at
  +12 f; later cards 11 f and 7 f after; glass: white at 74 % with a 22 px backdrop blur, a 1 px white rim, an accent
  bloom in the lower left; radius 9 % of the card's height.
- Caution: over a picture or a scene; different rates per card.

## Pieces of a sentence

### HubPill

Words append into a hub pill that widens to fit them, each word inking in through a short colour walk; with each word a
tool tile pops in round the pill with a coloured dot under it, and the same dot lands on the pill's edge; at `flyAt` the
tiles fly out past the camera. For integrations said as a line.
```tsx
<HubPill L={lookLight('#1D1F24', '#F6F4EF')} at={T.hub} words={['Works', 'inside', 'your', 'stack']} tiles={[{ mark: <Brand name="figma" size={62} />, dot: '#F2B33D', dx: -0.31, dy: -0.21, word: 0 }, ...]} flyAt={62} />
```
- Numbers: words every 12, 14, 9 f; the pill steps to its new width in 3 f; the walk gold, rose, coral, sage, blue, navy,
  ink at 2 f a step; tiles pop 0.6 to 1 in 3 f, 0.11 of the frame height, radius 22 %; fly-out 12 f ease-in to 1.35.
- Caution: three to five words; the tiles are the tools' real marks.

### ChipRoll

An app chip (mark and name) inside a sentence rolls vertically like a slot reel; the next chip peeks below at 30 %, the
reel creeps, then steps, faster each time; the chip's width follows its name and the line closes up.
```tsx
<ChipRoll L={lookLight('#2B5BFF', '#F0F0F0')} at={T.roll} before="find every" after="file you made" chips={[{ name: 'Figma', mark: <Brand name="figma" size={40} /> }, ...]} steps={[22, 34]} stepDur={[6, 4]} size={64} />
```
- Numbers: pitch 1.1 em; neighbours 30 % with 2 px blur; a creep of 0.15 pitch before the first step; steps 6 then 4 f
  ease-in-out.
- Caution: one-word names, three or four chips.

### StickyType

A sticky label appears as a small square and stretches as its words type into it, while a connector draws to what it
annotates.
```tsx
<StickyType L={L} text="Make the title shorter" at={T.note} x={1160} y={150} to={{ x: 1200, y: 335 }} color="#FFD8BC" ink="#4A2A14" />
```
- Numbers: the square pops in 2 f; letters from +3 f at 1.3 a frame, the label's edge two frames behind the text;
  connector 5 f from +2 f, straight unless `bow`; label 1.9 times the text size tall, radius 18 %.
- Caution: three or four words; a colour that means a note in the product, never a random yellow.

### HandleGather

A word types in fresh ink while four small squares appear scattered round the frame, hop every two frames, close in late and
lock as the handles of a selection box round it; the box takes a pale fill.
```tsx
<HandleGather L={lookLight('#2B5BFF', '#FFFFFF')} text="Your release notes" at={T.select} size={56} />
```
- Numbers: letters 1 a frame from +2 f, cooling from the accent over 4 f; squares appear at +0, +2, +4, +5 f and lock at
  +14 to +20 f; fill at +23 f; squares 0.9 % of the frame height; box padding 0.35 by 0.25 em.
- Caution: one short word or name.
