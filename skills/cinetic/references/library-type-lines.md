# Library: type — Lines that land, size as meaning

Detail for [library-type.md](library-type.md) — statements landing word by word, a phrase marked, and size used as meaning. Its shared rules apply to every piece here: common props, statement style, the Never list.

## Lines that land

### WeightLine
Words arrive one or two at a time and land with weight: the first comes in at twice its size, blurred and in a born
colour, and drops to size in 8 frames; each word that joins comes in a little larger, sharpens and cools to the line's
colour, while the line re-centres. Optionally one word sits on a solid block that wipes in behind it. For a statement
that should feel said, word by word, on the music's beats.
```tsx
<WeightLine text="Every invoice sent tonight" times={[T.a, T.b, T.b, T.c]} size={130} color={INK} born={ACCENT}
  block={{ index: 3, color: INK, ink: '#fff', at: T.c + 16 }} />
```
- Props: `text`, `at`, `gap` (9) or `times` (words that share a frame land together), `size`, `color`, `born`, `land`
  (2), `blur` (18), `dur` (8), `recentre` (9), `block` `{ index, color, ink, at, dur }`, `leaveAt` (gone from this frame), `leave` (8: the roll out before it; 0 a cut), `x`, `y`,
  `font`, `weight` (600).
- Numbers: the size decays like a fall-off, about 2.0, 1.65, 1.43, 1.3, 1.17, 1.09, 1.04, 1.0 over 8 frames; blur 18 px
  to 0 over the same frames; the colour cools over the next 10 frames; joining words start at 1.18x, pinned at their left
  edge; the block wipes from the left in 8 frames (expo out) and the word turns to the block's ink exactly where it has
  passed; each re-centre glides from rest (critically damped, half-way at a third of `recentre`); with `leaveAt` the
  line rolls up out of its line box in the `leave` frames before it (default 8, exponential in, no fade; 0: a cut).
- `useWeightLineBlock(props, index?, frame?)` returns the block's box (centre `x`, `y`, `w`, `h`, `r` 0) for the same
  props as the line, so a turn grows out of it without copying its numbers:
  `const box = useWeightLineBlock(line); <GrowIris x={box.x} y={box.y} ... />` (the block is `size * 1.14` tall, its top
  `0.88 size` above the baseline, padded `0.16 size` each side).
- Caution: two words per beat at most; a block on more than one word per film stops meaning anything.

### RiseLine
The clean masked rise: each word rises into place from behind its own baseline mask, no fade and no tilt, 3 frames
after the one before. `swap` replaces one word in place (it rolls up out of its mask with the new word a line below it,
the line re-centring), `leaveAt` closes the mask: the words sink back behind their baseline, the last word first.
```tsx
<RiseLine text="Made for designers" at={T.line} swap={{ at: T.swap, index: 2, word: 'founders' }} swapColor={ACCENT} leaveAt={T.out} size={130} />
```
- Props: `text`, `at`, `gap` (3), `dur` (14), `swap` `{ at, index, word }`, `swapColor`, `born`, `leaveAt`, `maxWidth`, `size`,
  `color`, `x`, `y`, `font`, `weight` (550).
- `maxWidth` (px) wraps the statement onto centred lines one line box apart, the words rising in reading order across
  them: one placement for a statement in a 1080-wide frame, not one RiseLine a line.
  `<RiseLine text="Your route, in photos" maxWidth={900} size={118} at={T.route} />`
- Numbers: rise 14 f on a true exponential (rate 3: a soft landing); the swap roll 12 f in-out with the re-centre 12 f
  in-out from 2 f later, placed by transform; the sink 9 f exponential in, 1 f between words; `born` colours each word
  as it rises and cools it to `color` over 10 f from half-way through its rise.
- Caution: the mask is the line box (line height 1.25): keep other things clear of the line's own box or they get cut.

### MarkPhrase
A line that is already there gets marked: a flat highlight sweeps in behind a phrase from the left and the words turn
to its ink exactly where it has passed; an underline draws itself under a phrase from the left, round-ended. A mark
never covers punctuation.
```tsx
<MarkPhrase text="Reviews take minutes, not days" at={T.line} size={110} marks={[
  { from: 2, to: 2, at: T.mark, kind: 'highlight', color: INK, ink: '#fff' },
  { from: 3, to: 4, at: T.under, kind: 'underline', color: ACCENT },
]} />
```
- Props: `text`, `at` (the line cuts on: put a `RiseLine` before it, same size and weight, for an entrance), `marks`
  `[{ from, to, at, kind, color, ink, dur }]`, `size`, `color`, `x`, `y`, `font`, `weight` (550).
- Numbers: highlight 12 f in-out, padded 0.09 em, 1.12 em tall from 0.9 em above the baseline; underline 14 f in-out,
  0.07 em thick, 0.13 em under the baseline.
- Caution: at most two marks in a line, and colour emphasis in at most two statements of a film.

### BlurSweep
A line that comes into focus from left to right: a soft front a few letters wide in which each letter sharpens from a
heavy blur. Calm, for a message, a quote, a line that should feel spoken.
```tsx
<BlurSweep text="See you at the studio at nine?" at={T.msg} speed={0.8} soft={7} size={96} />
```
- Props: `text`, `at`, `speed` (letters per frame, 0.8), `soft` (7), `blur` (14), `size`, `color`, `x`, `y`, `font`,
  `weight`, `style`.
- Caution: one per film; it is slow by nature (a 30-letter line takes about 45 frames).

## Size as meaning

### ScaleJump
One word giant, filling the frame edge to edge and cropped by the bottom edge, pushing in and rising for 9 frames; a hard
cut to the same word at a middle size for 2 frames; a cut again to it at line size; then the rest of the line joins
word by word, the line moving to its new centre on each word.
```tsx
<ScaleJump text="Shipping every week" at={T.jump} times={[T.every, T.week]} size={150} />
```
- Props: `text` (the first word jumps), `at`, `big` (3.9), `mid` (1.7), `hold` (9), `midFor` (2), `times`, `recentre`
  (9: a glide from rest; 0: a jump), `idle` (true), `size`, `color`, `x`, `y`, `font`, `weight` (600).
- Numbers: the giant scales 1 to 1.12 on an exponential push still moving on the cut (half-life 4 f) while its centre
  rises from 0.38 to 0.15 of its own size below the frame's centre; the line's first word is 0.26 of the giant; the line
  glides to each new centre from rest (`recentre`, default 9 f; 0: a jump) and the finished line keeps a slow idle
  (`idle`, drift 4 px, push 0.5 % a second).
- Caution: the giant word must be short (one word up to about 9 letters) or it reads as noise, not a word.

### GiantTruck
A cut to a giant line, cropped by the frame and already moving: the camera trucks along it right to left, fast and
smeared at first, slowing until its last word sits in the frame.
```tsx
<GiantTruck text="Plan any trip" at={T.claim} />
```
- Props: `text`, `at`, `start` (0.15 of the width: the line's left edge on the cut), `v0` (0.1 of the width a frame),
  `decay` (0.86 a frame), `drift` (0.022), `size` (62 % of the height), `color`, `leaveAt`, `y`, `font`, `weight` (600).
- Numbers: cap height about 45 % of the frame; the speed falls from 10 % to about 2.5 % of the width a frame by 10 f; the
  smear 0.12 of the speed in px, up to 2 % of the width.
- Caution: three to six short words, one idea; hold on the last word.
