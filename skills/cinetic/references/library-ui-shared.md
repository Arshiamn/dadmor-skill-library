# Library: product UI — Shared parts

Detail for [library-ui.md](library-ui.md) — the surfaces, small parts, pointer and typing primitives every UI piece is built from. Its design bar applies to anything built with them.

## Shared parts

### Surfaces and small parts

`surfaceStyle(L, level, radius)`; `<AppPane L w h title mark icon sidebar sideW right size>` a desktop window (three
neutral dots, the mark and name, a node at the right, an optional sidebar; children fill the content area, `paneBar(size)`
is the bar's height); `<PaneSidebar L items active heading more>`; `<SearchField L w placeholder hint>`; `<Pill L label
color icon size>` a padded tag; `<KeyHint L k size>` a key cap; `<Face name color size>` a neutral letter avatar and
`<Presence L color size>` its dot; `<MarkSlot mark icon colors size>` the passed logo or a glyph tile; `<Notice L n w
size>` a notification card (`n = { title, body, time, app, icon | letter, colors, mark }`).

### Pointer

A pointer that looks right: a macOS-proportioned arrow (straight left edge, notch, tail) in near-black with a lit top,
a white outline a tenth of its height, a two-layer shadow that drifts away while it travels and closes when it lands, a
lean into fast horizontal travel, a 2 px idle drift at rest, a squash press and a soft ring.
```tsx
<Pointer keys={[{ f: 8, x: 1500, y: 1000 }, { f: 30, x: 990, y: 560 }]} clicks={[32]} size={66} ring="#9DB6FF" exitAt={60} />
```
- `keys` are `{ f, x, y, curve, bow }` (x, y = the tip); between keys it arcs (`bow`, 0.14 of the distance, at most
  120 px; a key's own `bow: 0` makes the move into it straight, for a drag along a track) and decelerates long onto the
  target (`cubic-bezier(0.3, 0.05, 0.12, 1)`). `pointerAt(frame, keys)` gives its position, for a thing it carries.
- Numbers: press in 3 f to 0.84, springs back over 7 f with a small overshoot; the ring grows from 0.25 to 1.5 of its
  size in 20 f, fading, 1 to 5 px blur. `pressOf(frame, clicks)` gives the press (0-1) for the target to answer with.
- Exit: from `exitAt` it slides down-right (520, 380 px) on an ease-in and fades, gone after `exitDur` frames (14). It
  is still on screen for most of that: set `exitAt` `exitDur` frames before the next scene arrives, or shorten
  `exitDur` (`exitAt={T.tap} exitDur={8}`).
- `touch`: a finger on a touch screen instead of the arrow: a soft round contact dot `size` across, translucent so the
  label under it still reads, centred on the point (`keys` give its centre). It shows faintly while it travels (the
  finger above the glass), settles as it lands, deepens and shrinks 14 % as it presses, the ring blooms from it, and on
  `exitAt` it lifts (grows a little and fades where it is). `<Pointer touch keys={...} clicks={[T.tap]} size={84} />`
- Which form: the arrow for a desktop app or a web page under a mouse; `hand` only for a link under a mouse; `touch` on
  any phone or tablet screen (an arrow or a hand on a phone reads as fake and covers the label it taps).
- Caution: the target must answer the press (a hover fill before it, a dip, a state change); keep it 56-80 px tall.

### Caret, InkTyped, InkWords

`<Caret color height typing since />` a bar, solid while typing, blinking every 15 f when idle. `<InkTyped text times
color born />` typed characters on their key frames (`typingTimes(text, start, fps, cps, seed)`, never with a burst),
each born in the accent and cooling to the ink over 6 f. `<InkWords text start every color born />` words every 2 f,
born at 45 % in the accent with 3 px blur, settling in 5 f (streamed answers).
