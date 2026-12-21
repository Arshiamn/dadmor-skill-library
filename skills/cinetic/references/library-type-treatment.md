# Library: type — Words with a treatment, words and pictures

Detail for [library-type.md](library-type.md) — treated words, sentences that carry pictures, and a line that gathers. Its shared rules apply to every piece here: common props, statement style, the Never list.

## Words with a treatment

### OutlineFill
A title that is drawn before it is set: its glyphs write themselves one after another as a thin double contour, at an
uneven hand pace; then they fill from left to right, each glyph blooming in from a blur while its contour fades.
```tsx
<OutlineFill text="Field notes" at={T.title} size={240} color={ACCENT} ground={PAPER} />
```
- Props: `text`, `at`, `fillAt` (default 12 f after the last glyph is drawn), `gapMin` (3), `gapMax` (9), `fillEvery`
  (2), `size` (220), `color` (the fill), `line` (the contour), `ground` (must be the flat ground behind it), `leaveAt`,
  `x`, `y`, `font`, `weight` (700), `seed`. `drawTimes` gives the frame each glyph starts.
- Numbers: each glyph's contour draws in 4 f from its foot up; two lines about 0.018 em thick, 0.022 em apart, both
  outside the letter (strokes painted under a fill of the ground, so a variable font's overlapping inner contours
  never show, and touching glyphs share one outline); the fill one
  glyph every 2 f, each 5 f from a 0.06 em blur, the contour fading over the same frames.
- Caution: one per film, a title or a name in a heavy face; a ten-letter word takes 2-3 s to draw.

### RandomFill
A short line that comes up as if computed: its letters appear in a shuffled order across its whole length, two or three
a frame, the newest ones in a tint for 2 frames.
```tsx
<RandomFill text="Syncing your calendars" at={T.status} size={70} />
```
- Props: `text`, `at`, `rate` (2.5 letters a frame), `hold` (2), `tint`, `size` (64), `color`, `leaveAt`, `x`, `y`,
  `font`, `weight`, `seed`.
- Numbers: a 20-letter status is whole in about 8 f; no letter moves.
- Caution: up to about 30 letters; longer lines read as noise before they read as words.

### LetterRewrite
One word rewritten into the next in place: its letters go from the end, one every 2 frames, then the new word's letters
rise in from just under the baseline one by one, the line re-centring on every letter.
```tsx
<LetterRewrite from="Draft" to="Final" at={T.swap} size={150} />
```
- Props: `from`, `to`, `at`, `out` (2), `per` (2.5), `keep` (letters of a common start that stay), `size` (120),
  `color`, `toColor`, `leaveAt`, `x`, `y`, `font`, `weight`.
- Numbers: each new letter rises 0.12 em over 4 f (ease-out); the line re-centres by cut.
- Caution: short words where the change of word is the point; not for a sentence.

### ScrambleType
A decode: wrong glyphs change every few frames and lock into the real letters one by one, one or two of the wrong ones
in the accent, a soft glow behind while it scrambles. With `brackets` two corner brackets frame it and resize to the
word; `swaps` roll it to the next word inside them (the old word up and out, the new one up from below, both with a
vertical blur); `closeAt` shrinks the brackets' legs and dims the word.
```tsx
<ScrambleType text="Draft" at={T.step} brackets swaps={[{ at: T.s2, text: 'Review', size: 132 }]} closeAt={T.end} />
<ScrambleType text="Routing" at={T.label} step={1} per={1} lockAfter={2} order="left" glow={false} size={40} />
```
- Props: `text`, `at`, `step` (3), `lockAfter` (8), `per` (3), `order` (`random`, `left`), `grow` (build the string
  from the left, a glyph every n frames), `size` (90), `color`, `accent`, `glow`, `brackets`, `bracketColor`, `swaps`
  (up to three, `{ at, text, size }`), `closeAt`, `leaveAt`, `x`, `y`, `font`, `weight`, `seed`. `scrambleAt` gives the
  string at a frame.
- Numbers: glyphs every 3 f; the first two letters lock after 8 f, then one every 3 f; the roll 7 f, 70 % in the first
  3 f; brackets' legs 0.5 em, padding 0.42 em round the cap band; the close 6 f to 25 %.
- Caution: short words and labels (up to about 12 letters); a long line of noise reads as a fault.

### GradientPass
A colour gradient clipped to the glyphs passes along a line: letters appear at a soft leading edge in the first colour,
run through the colours, and a second, slower front turns them to the ink. With `from` the line is already there and
the fronts recolour it (a coloured title swept to white).
```tsx
<GradientPass text="Keep every idea without losing the thread" at={T.close} size={78} />
```
- Props: `text`, `at`, `speed` (1.4 letters a frame), `inkAfter` (18; -1 keeps the colours), `inkSpeed` (0.8), `stops`
  (`PASS_STOPS`: amber, orange, ember, brick), `soft` (3 letters), `slide` (0.4 em), `from`, `size` (96), `color`,
  `leaveAt`, `x`, `y`, `font`, `weight`.
- Numbers: a 40-letter line is revealed in about 28 f and inked by about 70 f; the ink front eases out at the end.
- Caution: one per film, on a closing line or a title; it needs a calm ground to read; keep the stops saturated (a
  pastel pink-to-blue wash reads cheap).

### TagSlap
Small tilted label tags slap across a big word one after another, each opening from its centre in three frames with its
text cropped by the opening edges.
```tsx
<TagSlap tags={[{ text: 'Launch films', at: T.a, x: 0.34, y: 0.44 }, { text: 'Product demos', at: T.b, x: 0.6, y: 0.58, rot: 2 }]} />
```
- Props: `tags` (`[{ text, at, x, y, rot }]`, places as shares of the frame), `color`, `ink`, `size` (0.075 of the
  height), `arrow`, `leaveAt`, `font`, `weight`.
- Numbers: 40 %, 75 %, 100 % of the width on the first three frames, no ease; tilted -3 to 3 degrees; a tag every 15-20 f.
- Caution: two or three tags, each a real attribute of what it sits on; sentence case, never uppercase mono.

### EchoStack
One word repeated into a stack of echoes: whole copies in rows above and below and a whole copy sliding out from behind
it to each side, every echo dimmer than the word, so the stack reads as depth and never as overprinted fragments; small
labels pop beside the upper and lower rows; then the echoes clear and the word, always whole, steps closer by cuts
until a fragment of one letter fills the frame (the way into the next scene).
```tsx
<EchoStack text="Growing" at={T.grow} labels={['team of four', 'first hundred users']} zoomAt={T.grow + 33} ground={DARK} />
```
- Props: `text`, `at`, `labels`, `labelsAt`, `zoomAt`, `size` (150), `color`, `ground` (must be the real ground),
  `leaveAt`, `x`, `y`, `font`, `weight` (600).
- Numbers: rows at 1.0 em (whole words, never cut through); the side copies a word and 0.3 em out, sliding over 3 f;
  rows +-2 at +4 f; tones: the word full, its sides and the near rows 40 %, the far rows 18 %; labels in pairs every
  3 f at 2.4 % of the frame's height; the zoom 1.7x, then 2.7x 3 f later (each held to 90 % of the frame's width, the word never cropped), then a 14x
  fragment from 5 f.
- Caution: one short word in a heavy sans on a flat ground; at most six short labels.

## Words and pictures

### InlineChip
A rounded picture opens inside a sentence between two words, from a sliver to its width, pushing the words apart while
the line stays centred; its picture changes every few frames and it can grow later, the picture taking over.
```tsx
<InlineChip text="We map the coast from above every morning" after={3} at={T.chip} pictures={['img/a.jpg', 'img/b.jpg']} every={12} />
```
- Props: `text`, `after` (the word before the chip), `at`, `open` (4), `w` (1.4 em), `h` (0.8 em), `pictures` (files
  under `public/` or nodes), `every` (11) or `times`, `grow` `{ at, dur, w, h }`, `words` (a frame per word), `size`,
  `color`, `chip`, `leaveAt`, `x`, `y`, `font`, `weight`.
- Numbers: opens in 4 f ease-out from 0.08 em; radius 22 % of its height; swaps by cut. For a picture that reads as
  one, set it about 2 x 1 em (the reel: `w={2.1} h={1.0}`, growing to 3.4 x 1.7 em); the default is a small inline mark.
- Caution: the chip shows what the sentence names, never a decoration; one chip a line.

### PartStack
Two words of a held line part to open a slot and small pictures cut on into it one after another, overlapping in a
loose cluster: the people, places or things the line is about arrive inside the sentence.
```tsx
<PartStack text="Every coast matters" after={0} at={T.part} pictures={['img/a.jpg', 'img/b.jpg', 'img/c.jpg']} />
```
- Props: `text`, `after` (the word before the slot), `at`, `pictures` (files under `public/` or nodes), `every` (2.5),
  `gap` (2.6 em), `size` (90), `color`, `edge`, `leaveAt`, `x`, `y`, `font` (the sans), `weight` (500), `seed`.
- Numbers: the words part 2.6 em in 9 f (expo out), the left word taking 45 % of it; the first picture 2 f in, then one
  every 2-3 f; tiles 1 x 1.15 em with a light edge, reaching above and below the words, the cluster centred in the slot
  0.15 em clear of each word; once full the slot narrows 0.2 em over 10 f.
- Caution: four to seven real pictures of the subject; never icons or grey blanks.

### SplitWord
A big word split in two around a picture: the halves cut on either side of it, the left first, their inner letters
tucked under its edges, while the picture smears vertically and swaps to the next one (`slide`: the halves slide out
from behind it instead).
```tsx
<SplitWord text="Mapping" split={3} at={T.word} pictures={['img/a.jpg', 'img/b.jpg']} swaps={[T.word + 30]} size={210} />
```
- Props: `text`, `split` (letters in the left half), `at`, `stagger` (5), `slide`, `pictures`, `swaps`, `w` (1.3 em), `h` (1 em),
  `size` (190), `color`, `leaveAt`, `x`, `y`, `font`, `weight` (600).
- Numbers: the right half 5 f after the left, each tucked 0.12 em under the picture; the picture smears 5 f before a
  swap and 1 f after.
- Caution: one word of 6-10 letters, split where both halves read; the picture is the word's subject.

### HingeWord
A word in a slot that arrives hinged on its baseline, flipping up from lying flat while it rises a little and darkens
from grey to ink; to swap, it steps back toward the grey it came from, tips back and rises out while the next word
flips up. `heat` gives that step a colour path instead, only when the colour means something.
```tsx
<HingeWord words={['Coastlines', 'Harbours', 'Islands']} times={[T.a, T.b, T.c]} x={940} size={84} />
```
- Props: `words`, `times`, `heat` (none: back toward `grey`; or paths used in turn, such as `HEAT_GOLD`, `HEAT_ROSE`), `size` (72), `color`, `grey`, `align`
  (`left`), `leaveAt`, `x`, `y`, `font`, `weight`.
- Numbers: 70 to 0 degrees over 7 f (expo out), rising 0.35 em; the step back 9 f, five steps, one every 2 f; out over 3 f to -60
  degrees.
- Caution: one word in a slot, not a whole line.

### GatherLine
The words (or letters) of a line sit scattered across the frame and drift slowly, then gather into one set line: on a
single frame, or by a short ease-in slide.
```tsx
<GatherLine text="Every note finds its place" at={T.a} gatherAt={T.a + 26} size={84} />
```
- Props: `text`, `at`, `gatherAt`, `by` (`word`, `letter`), `mode` (`snap`, `slide`), `dur` (4), `spread` (`[0.5,
  0.32]`), `drift` (4 px a frame at 1080 p), `colors` (scattered pieces shuffle colours every 3 f), `size`, `color`,
  `leaveAt`, `x`, `y`, `font`, `weight`, `seed`.
- Numbers: each piece in its own cell of a grid over the spread (never on another), drifting 3-5 px a frame along one
  shared current for 15-25 f; the snap is one frame; the slide 4 f ease-in.
- Caution: the scattered pieces are already the line's size and face, or the snap reads as a jump.
