# Library: type — Type with a texture, playful letters, words in a product

Detail for [library-type.md](library-type.md) — type with a texture, playful letters, and a statement typed into a product. Its shared rules apply to every piece here: common props, statement style, the Never list.

## Type with a texture

### RollType
A line typed in place, character by character at an uneven pace, without a caret; its last digit then rolls like a
counter, one crisp whole step a frame with its neighbours faint above and below, holds the digit before last, and lands
on its value as a cut with a 2-frame settle while a low dash appears after it. A year becoming the next ("Spring
2027"), a version, a count.
```tsx
<RollType text="Spring 2027" from="3" at={T.year} size={160} />
```
- Props: `text`, `at`, `from` (the starting digits of the rolling tail), `per` (frames per typed character, 1.6),
  `rollDur` (frames of the last, slowing step, 5), `whole` (true: whole digits on every frame; false: the old last step
  that travels through fractions of a digit), `size`, `color`, `ghosts` (0.42), `caret`, `x`, `y`, `font`, `weight`,
  `seed`.
- A longer `from` rolls that many tail characters, each on its own, 2 f after the one before; a digit equal to its
  target holds still. Pass only the digits that change: for "5:48" from "5:42", `from="2"` rolls the 8 alone.
- `ghosts` sit 1.08 em above and below the line: with lines stacked closer (a vertical layout, a widget), `ghosts={0}`.
- Numbers: typing gaps of 0.45 to 1.75 of `per`, 1.8x after a space; the roll starts about 2 f after the last typed
  character.
- Caution: never blur the digits, never hold a frame with a digit half-rolled (`whole={false}` only for a roll that
  never rests); a roll of more than 6 steps reads as a slot machine.

### TrackedType
A word bent on a shallow crest, each letter in a thin outlined box that turns with it, its live screen coordinates
printed small above the box, a dot at its centre, and dashed loops with arrowheads running between the letters: the look
of motion tracking laid over type. `glitch` frames slice the letters for one frame each.
```tsx
<TrackedType text="Signal" at={T.word} size={400} glitch={[T.word + 44, T.word + 46]} />
```
- Props: `text`, `at`, `size`, `color`, `box`, `dot`, `path`, `bend` (-130 px at the ends), `dur` (40, the bend relaxing
  from 1.3x), `labels`, `paths` (5), `glitch`, `x`, `y`, `font`, `weight`, `seed`.
- Numbers: one box a frame; loops draw over 8 f, 1 f apart, their dashes crawling 2.2 px a frame.
- Caution: the coordinates are texture, not copy: keep them small and never put a message in them.

### TileWord
A giant word that builds itself out of a lattice: outlined cells (crosses, rings, slashes) sweep in on a tilted,
rippling plane and fill solid into a blocky word; it holds tilted, then a hard cut shows it flat and whole, every tile
with a dot at its centre, creeping. The turn of an argument, full width.
```tsx
<TileWord text="Next" at={T.turn} size={720} cell={28} />
```
- Props: `text`, `at`, `size`, `cell` (24), `color`, `ink` (the dots and grid: the ground), `dur` (14), `hold` (6),
  `leaveAt` (the tiles dissolve over 6 f), `x`, `y`, `font`, `weight` (700), `seed`.
- Numbers: the plane goes from rotateX 58, rotateY -38, rotateZ 26 and 2.3x to 24, -16, 9 and 1.32x (expo out, 14 f);
  cells appear as outlines over the first third and fill left to right; the flat word creeps 3 % over 60 f.
- Caution: one or two short words; give it the whole frame and a dark ground.

### DotWord
A word in dot-matrix, typed in letter by letter (each letter's dots pop in over two frames in a scatter), the dots soft
square LEDs. `glitch` frames slip bands of dot rows sideways for one frame.
```tsx
<DotWord text="slow" at={T.word} size={460} cell={22} glitch={[T.word + 39]} />
```
- Props: `text`, `at`, `per` (3, uneven), `size`, `cell` (22), `color`, `glitch`, `shape` (`square` or `round`), `x`,
  `y`, `font` (geist), `weight`, `seed`.
- Caution: a glitch frame is a seasoning: two in a shot at most, never on every word.

### LightWord
A wall of round lights in saturated colours, bulging like a screen seen through a lens, twinkling on twos; the camera
pulls back from big square pixels to a field of small dots while, on a dark plate in the middle, the label scrambles
through stray glyphs and finds its characters left to right. Then the coloured lights fall away column by column and
the label is redrawn in white lights on black.
```tsx
<LightWord text="2030" at={T.year} resolveAt={T.year + 40} size={260} />
```
- Props: `text`, `at`, `resolveAt` (at + 36), `decode` (24), `size`, `pitch` (34), `hues` (no purple or green in the
  default), `ground`, `bulge` (0.22), `x`, `y`, `font`, `weight`, `seed`.
- Numbers: big pixels at 3.2x the pitch hold 4 f, then pull back over 14 f (in-out); glyphs hold two frames; the fall
  is gravity with up to 4 f of stagger by column, gone in about 7 f.
- Caution: it fills the frame and is loud: a year, a number or one short word, once.

### DotDive
One letter becomes the way in: a small plain letter holds for 3 frames, cuts to the same letter in dot-matrix that grows
toward the lens, tilts back and turns into a deep field of dots the camera flies through. Cut to the next shot on its
last frame.
```tsx
<DotDive char="o" at={T.dive} dur={34} size={460} />
```
- Props: `char`, `at`, `dur` (34), `size`, `cell` (18), `color`, `dim`, `x`, `y`, `font`, `weight`, `seed`.
- Caution: the next shot must start on its last frame (`at + dur`); held longer it is an empty starfield.

## Playful letters

### DropWord
A heavy lowercase word whose letters fall in one at a time from different sides (spinning, blurred by their speed),
land with a squash and a bounce and settle a little crooked, while small characters pop in on and around them and stay
alive (bob, blink, look at the word). From `leaveAt` the letters fall apart, each flying off the frame in its own
direction, while the characters stay. `leave="push"`: the first character runs along the baseline and knocks the letters
away.
```tsx
<DropWord text="blip" at={T.mark} size={600} leaveAt={T.out} />
```
- Props: `text`, `at`, `gap` (6), `size`, `color`, `actors` (`[{ node, color, shape, size }]`, default three), `leaveAt`,
  `leave` (`scatter` or `push`), `x`, `y`, `font`, `weight` (800), `seed`.
- Numbers: a 6 f fall (quadratic), a squash to 0.84 / 1.1 decaying over 3 f, a bounce of 7 % of the size; characters pop
  on their letter's landing (spring); the scatter accelerates over 16 f, starts staggered by up to 4 f.
- Caution: the characters are the product's (pass your own `node`); never invent a mascot for a brand that has none.

### ArcToss
A word tossed in: its letters arrive in a quick wave from left to right, each dropping from above on a curve, turned and
smaller, blurred by its speed, landing with a small overshoot, so for a few frames the word reads as a ribbon unrolling
into place; then it eases back a touch.
```tsx
<ArcToss text="Schedule" at={T.title} size={230} />
```
- Props: `text`, `at`, `lag` (1.2 f between letters), `dur` (9), `size`, `color`, `x`, `y`, `font`, `weight` (600),
  `leaveAt` (the letters fly out up and right, accelerating over 10 f).
- Caution: one word; on a long line the wave takes too long to read.

### BarStack
Three big lines stacked tight and staggered to the right: the first slides in from the left, the others from the right,
and a solid bar wipes in from the right behind one line and runs on past the left edge, so that line reads reversed out
of the bar. Then the lines drift apart in a slow cross-parallax. `leaveAt` carries the block up and out at speed.
```tsx
<BarStack lines={['plan', 'your', 'launch']} at={T.stack} size={270} leaveAt={T.out} />
```
- Props: `lines`, `bar` (1), `at`, `size` (230), `color`, `barColor`, `barInk`, `offsets` (em), `drift` (px per frame),
  `dur` (9), `leaveAt`, `x`, `y`, `font`, `weight` (700).
- Numbers: lines settle in 9 f (expo out), the bar's edge travels for 16 f; drift 12, -10.5, -12 px a frame at first,
  slowing over a second; the exit is 10 f, accelerating.
- Caution: one or two words a line; the bar bleeds off both edges, so nothing else may sit on its row.

## Words inside a product

### HostType
One statement typed into a product's prompt field at a steady, believable pace, while the product around it changes by
hard cut every 4-6 frames: the field stays at the same spot on screen and the text carries on across every cut. Each
host is a whole page (the product's name, a heading, the field with its mode and send button, chips or a sidebar) on a
flat ground, pushed in by its own amount.
```tsx
<HostType text="Anyone can build a shop tonight" at={T.type} hosts={myHosts} />
```
- Props: `text`, `at`, `cps` (characters a frame, 0.62), `every` (5), `hosts` (`[{ ground, card, ink, muted, line,
  accent, accentInk, app, glyph, title, sub, radius, chips, mode, zoom, side }]`), `w` (1240), `size` (54), `x`, `y`,
  `font`, `seed`.
- Numbers: characters every 1/cps frames with 0.8-1.2 of unevenness, 1.5x after a space; each host pushes in 0.4 % a
  frame about the text's first letter, so the typed words never move.
- Caution: the default hosts are invented products; for real products use their real pages and marks (`<Brand>`), never
  a look-alike of a real one.
