# Library: product UI — Input and state

Detail for [library-ui.md](library-ui.md) — a prompt answered, a chat, the one action of a scene, settings driven by a pointer, and a phone answering a message. Its design bar and shared parts apply to every piece here.

## Input and state

### PromptAnswer

A prompt typed in a two-row composer (tools pill, model pill, microphone, send), a pointer that arcs onto send while
the last words land, a press the send disc answers, the text travels out of the composer into its own neutral bubble,
and an answer card grows out of the composer: the assistant's mark with a shimmering status, the answer by word, a
result row (a file and two actions), and the status settling to the time it took.
```tsx
<PromptAnswer L={lookLight('#E8572A', '#EFEDEA')} at={T.prompt} prompt="Draft a launch note for Friday" answer="Field kit 2 ships Friday: ..." status="Writing" y={850} w={1360} size={34} mark={<Brand ... />} />
```
- Numbers: typing from +8 f at `cps` (17); press `pressDelay` (12) f after the last key; pointer from 24 f before the
  end of typing; text to bubble 16 f along `cubic-bezier(0.3, 0, 0.1, 1)`; card grows 16 f from +10 f; status 34 f;
  words every 2 f; the result row rises 12 f after the words.
- Caution: the prompt fits the composer on one line; two or three lines of answer.

### ChatThread

A chat in its window: a header (avatar with presence, name, "Active now", call icons, `mark`), a day divider, the thread
and a composer. A received message is announced by typing dots in a bubble that then widens into the message, its words
washing in; a sent message is typed into the composer, the send disc lights and presses, and the text travels out of
the field into its bubble at the right; "Read" settles under the last. Messages with a negative `f` are history.
```tsx
<ChatThread L={lookLight('#2B7BFF', '#E9EBEF')} at={T.chat} macro={1.9} msgs={[{ f: -60, text: 'Did the samples arrive?' }, { f: 26, text: 'Are you free tomorrow at ten?', typing: 22 }, { f: 92, text: 'Yes, works for me', me: true }]} />
```
- Numbers: dots bubble unfolds 7 f (blur 7 to 0), dots bounce on a 20 f cycle; widening into the message 9 f; ghost and
  ink washes 10 f each from +2 f and +6 f; composer typing at 15 characters a second, ending 10 f before the send; the
  sent text travels 14 f; the thread rises 10 f per message; macro pull-back 22 f in log-space.
- `push={{ at, to, dur, back }}` pushes in on the composer while someone types: from `at` (relative to the piece's
  `at`) the view scales 1 to `to` over `dur` (24) frames, ease in-out in log-space, and eases back from `back`.
  `<ChatThread ... push={{ at: 60, to: 1.3, back: 96 }} />`
- `fit` (default true): the window is never taller than the whole thread needs (header, day line, every message,
  "Read", composer), so `h` is a most and three or four messages get a short window, not an empty third over them;
  `fit={false}` keeps exactly `h`.
- Caution: one line per message; three to six messages.

### ActionMorph

A button that becomes its own progress bar and closes into a check: the pointer's arrival darkens the whole pill
(`hoverAt`), the press dips it, it widens into a bar whose colour eases to a pale track of the same hue (a deep one on a
dark look) while the fill, the accent at full strength, grows from the left, the live status in two inks cut at the
fill's edge; then it contracts into a disc, a check draws and the done label slides out beside it. The progress reads
on any accent, a light yellow too.
```tsx
<ActionMorph L={lookLight('#2B5BFF', '#E9EBEF')} label="Publish" working="Publishing" doneLabel="Live on field.studio" at={T.publish} pressAt={64} hoverAt={55} dur={44} size={40} w={400} trackW={1100} />
```
- Numbers: hover 4 f, the pill 10 % darker; dip 4 % over 3 f; widen 14 f (`cubic-bezier(0.3, 0, 0.1, 1)`); progress
  `dur` frames with small holds; contract 12 f; check 7 f; done label 14 f.
- The working label stands alone ("Creating link"); `percent` adds the running figure ("Creating link 76%"), only when the number is the point.
- Caution: put it at the foot of a real card (what is being published) and drive it with a `Pointer` click on
  `at + pressAt`.

### SettingsCard, ToggleSwitch, ValueSlider, SelectFrame

`<SettingsCard L rows at title sub mark>` a settings card driven by a pointer: rows of icon tile, title, description and
a control (`{ kind: 'toggle', on, clickAt }`, `{ kind: 'segment', options, active, to, clickAt }`, `{ kind: 'slider',
keys, format }`); the pointer visits the controls in time order and presses each, and drags the slider's thumb along its
track (a straight move). `<ToggleSwitch L onAt offAt size />` the knob travels with a stretch (30 % wider mid-way, 9 f,
a small overshoot), the track takes the accent over 6 f (its state). `<ValueSlider L keys w size format pill />` the
thumb follows eased keys, swelling 10 % with a soft accent halo while dragged. `<SelectFrame L at left top w h tag />`
a 2 px accent frame dragged open from its top-left corner (12 f), handles popping on 2 f apart.
- Caution: one control changes at a time; everything else in the card holds its state (the card keeps a slow idle).

### PhoneDrop

A phone drops in with weight onto a lock screen (status icons, date, time, two older notices as lips, torch and camera,
home bar), a new notice slides in blurred and settles on top, the camera pushes into its reply field where a reply is
typed and sent, pulls back, and the phone leaves upward accelerating.
```tsx
<PhoneDrop L={lookLight('#2B5BFF', '#E6E8EC')} at={T.phone} n={{ title: 'Rosa Diaz', body: 'Can we move it to tomorrow?', time: 'now', letter: 'R' }} reply="Sure, see you at ten" w={480} />
```
- Numbers: drop 18 f along `cubic-bezier(0.15, 0.7, 0.1, 1)` from 12 degrees back; notice 8 f from +20 f, blur 10 to 0;
  push x2 over 22 f from +36 f (`cubic-bezier(0.6, 0, 0.1, 1)`); typing from +56 f; send 10 f after the last key; back
  at +100 f (16 f); leave at +122 f, each step 1.45x the last.
- Caution: `screen` is the wallpaper: a solid colour or a real picture, never a faint gradient.
