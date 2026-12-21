# Library: type — Exits

Detail for [library-type.md](library-type.md) — clean ways for a held line to leave or hand the frame on. Its shared rules apply to every piece here: common props, statement style, the Never list.

## Exits

### PushApart
An exit made by what arrives: the gap between the two halves of a short line prises open while a dot grows in it and the
camera creeps in, then a cut in: the object whole in the middle with a small settle, the halves pushed to the frame's
edges, out of focus, sliding off.
```tsx
<PushApart left="Meet" right="Pico" from={T.line} at={T.push} objSize={420} size={130} node={<AppIcon size={420} ... />} />
```
- Props: `left`, `right`, `from` (the line cuts on), `at` (the push starts), `node` (drawn at `objSize`), `objSize` (420),
  `dur` (16), `size`, `color`, `x`, `y`, `font`, `weight`.
- Numbers: phase one 16 f: the camera 1 to 1.3x, the dot 1.5 % to 16 % of the object (log space); on the cut the camera
  is 1.75x, about 40 % of each half shows at the edges, blurred 9 px, sliding off over 12 f.
- Caution: the object must be worth the frame (the product's icon, its character, its device); a generic shape wastes the
  move.

### BlockOut
An exit that is also a turn: on `at` the line is replaced by a solid block of its own width, as if the words were
selected; two frames later the block grows to cover the whole frame (the next shot starts on its colour) or snaps shut to
the right.
```tsx
<BlockOut text="Done in seconds" from={T.line} at={T.out} block={INK} cover={NIGHT} size={130} />
```
- Props: `text`, `from`, `at`, `mode` (`cover` or `collapse`), `block`, `cover`, `dur` (12 cover, 7 collapse), `size`,
  `color`, `x`, `y`, `font`, `weight`.
- Numbers: the block is the line's ink width plus 0.06 em a side and 0.86 em tall from the cap line; the cover grows in
  log space (in-out, 12 f) from the block's box to the frame.
- Caution: the next shot must start on exactly the cover's colour, or the turn reads as a colour jump.

The mask that closes is `RiseLine`'s `leaveAt`; the hard cut on the beat is `WeightLine`'s `leaveAt` (or the end of a
Sequence).

### CutAway
A held line taken apart by cut: from `at` it loses whole words from its end, two a frame, the rest re-centring on every
step, or from its start, one every two frames, the rest staying where it was. The next phrase then cuts on alone.
```tsx
<CutAway text="Your files sit in six different apps" at={T.out} />
<CutAway text="Get data from anywhere" at={T.out} from="start" per={2} />
```
- Props: `text`, `at`, `per` (1), `step` (2 from the end, 1 from the start), `from` (`end`, `start`), `size`, `color`,
  `x`, `y`, `font`, `weight`.
- Numbers: a five-word line is gone in 3 frames from the end; from the start a word every 2-3 frames, nothing moves.
- Caution: a hard cut is still the default exit; use this when the taking apart is the point.

### SlideOff
A held line leaves sideways at speed: it creeps, then accelerates (each frame's step 1.3 times the last) and smears more as it
goes, and the cut comes while it moves. Two lines can shear apart, the first to the left and the second to the right.
```tsx
<SlideOff lines={['Plan less', 'ship more']} at={T.out} dur={14} dir="shear" size={150} />
```
- Props: `lines` (one or two), `at`, `dur` (14), `dir` (`left`, `right`, `shear`), `leaveAt` (default `at + dur`),
  `size`, `color`, `x`, `y`, `font`, `weight` (600).
- Numbers: 45 % of the width over 14 f; the smear 0.15 of the speed in px, up to 0.35 em on the last frames.
- Caution: an exit at speed belongs where the next shot starts moving the same way; before a still shot it stumbles.

### EatSquares
A name eaten from the left, a glyph a frame, while a row of solid squares grows in its place, each from a speck to full
size, until only the squares remain: the word becomes a mark or the start of a grid.
```tsx
<EatSquares text="Gridwork Studio" at={T.eat} size={96} color={ACCENT} />
```
- Props: `text`, `at`, `per` (1), `count` (4), `size`, `color`, `square`, `leaveAt`, `x`, `y`, `font`, `weight`.
- Numbers: a square starts when the eaten front passes its place and grows 22, 50, 80, 100 % over 4 f; squares 0.62
  em, 0.45 em apart, the row centred where the word was.
- Caution: the squares must lead somewhere (a mark, a grid of results).

### ClipExit
An object slides across a held line and the letters are cut at its leading edge: the line goes behind the thing the
film shows next. Sideways, the object and the line travel toward each other (the line slides into the icon while the
icon moves over it); from below, a window rises over a heading and cuts it at its top edge.
```tsx
<ClipExit text="Your team in one view" at={T.out} w={150} h={150} node={<AppIcon size={150} ... />} />
```
- Props: `text`, `at`, `dur` (2 frames a word sideways, 6 from below), `from` (`left`, `right`, `below`), `node`, `w`,
  `h`, `meet` (0.5), `rest` (from below: where the object stops), `objectAt`, `size`, `color`, `x`, `y`, `font`,
  `weight`, `idle` (true).
- Numbers: sideways a critically damped push from rest that lands on its last frame (half-way at 30 % of the time);
  the object starts a quarter em clear of the line's first letter (show it from the start with `objectAt`); from below
  6 f ease-in; the object then keeps a slow idle (`idle`).
- Caution: the object must be what the film shows next; a plain shape crossing the line reads as a wipe.
