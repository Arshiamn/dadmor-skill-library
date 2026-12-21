# Library: product UI

**What it is for:** the product at work, designed like a shipped product: typing, sending, a list, a card opening, a
state change, a pointer action, many things at once, integrations. Reach first for `Pointer` (any press or drag),
`PromptAnswer` (an assistant asked and answering), `RowExpand` (an item opening into its detail), `ActionMorph` (the one
action of a scene) and `NoticePile` (it keeps coming). Not here: other companies' real screens
([hosts](library-hosts.md)), joins out of a press other than `SendLaunch` (`WindowOpen`, `GrowIris` in
[turns](library-turns.md)), the product's mark ([objects](library-objects.md)). Near neighbours elsewhere: `ActionMorph`
beside `MorphBox` (fx) and `CollapsePill` (turn), `SelectFrame` and `HandleGather` beside `CornerHunt` (fx) and
`CornerLine` (type); inside the category, `TaskRun` beside `RowCool`; see
[library.md](library.md#near-neighbours-across-categories) and [the product at
work](library.md#showing-the-product-at-work).

These are finished animations for product interface in a film. Import them from the kit
(`import { RowExpand, Pointer, lookLight } from '../../kit';`). The reel `library-ui` shows every piece with its name:
render it to see them move. Pick from the table below, then open the detail file at the end for that piece's example,
props, numbers and caution.

## At a glance

<!-- library:pieces (written by scripts/library-docs.mjs from src/kit/library/catalog/; edit the catalogue, not this table) -->

| Piece | Does | About | Looks like | Reach for it for |
|---|---|---|---|---|
| NoticePile | build | 90 f | one notice lands alone and is held, then more, faster and faster, in a pile with depth; it can fold back | the "it keeps coming" beat: orders, messages or sign-ups arriving faster and faster |
| CardFan | enter, exit | 80 f | a card lands by shrinking and fans its siblings out from behind it, holds, folds them back and leaves upward | the "it is connected to the rest" beat: one card shown among its siblings |
| BannerPop | enter | 54 f | a banner grows out of its icon, a badge pops, title and body arrive by word, a sheen crosses it once | one notification that matters |
| RowExpand | emphasis, build | 80 f | an inbox row opens in place into its message: the same avatar, sender and subject travel to the header | one item in a list that opens into its detail |
| PickList | emphasis | 70 f | a command palette: a query typed, the list travels in one move until the target row sits in the band, Enter | finding one thing among many |
| BoardDrag | build | 80 f | a project board; the pointer lifts one card, carries it along an arc and drops it into another column | work moving forward on a board |
| StepList | build, emphasis | 70 f | a stepped list carousel: the active label big beside an icon tile, neighbours fading by distance, steps accelerating | the "every format, every kind" beat: a long list of kinds said one after another |
| TaskRun | build | 80 f | rows join a card one by one with a spinner that closes to a check as the next arrives, the cadence accelerating | an agent or a setup working through its steps |
| ActionMorph | emphasis, build | 100 f | a button becomes its own progress bar and closes into a check, the done label sliding out beside it | the one action of a scene: publish, send, deploy |
| Pointer | emphasis | 40 f | a pointer that looks right: arcing, decelerating travel, a lifting shadow, a squash press and a soft ring | any press, drag or hover in a product scene |
| PromptAnswer | build | 150 f | a prompt typed and sent, the text travels to its bubble, an answer card grows out of the composer word by word | an assistant asked and answering |
| ChatThread | build | 180 f | a chat in its window: typing dots widen into messages, a reply typed and sent from the composer, Read settles | a conversation between two people |
| SettingsCard | build | 130 f | a settings card driven by a pointer: a toggle, a segment and a slider changed one after another | configuring the product, one control at a time |
| ToggleSwitch | emphasis | 9 f | a switch whose knob travels with a stretch and a small overshoot while the track takes the accent | a setting turned on or off |
| ValueSlider | emphasis | 24 f | a slider thumb follows eased keys, swelling with a soft accent halo while dragged, its value in a pill | a value dragged to a new setting |
| CalendarWave | build | 60 f | a week fills in a wave: events appear as pale ghosts crossing the week diagonally, then take their colour | a schedule that fills itself |
| PhoneDrop | enter, build, exit | 140 f | a phone drops in with weight, a notice settles, the camera pushes into its reply field, a reply is sent, it leaves | a message received and answered on a phone |
| SelectFrame | emphasis | 18 f | a 2 px accent selection frame dragged open from its top-left corner, handles popping on one after another | a thing on a canvas being selected |
| HubPill | build | 75 f | words append into a hub pill that widens to fit and inks in from colour; each word brings a tool tile with a connector dot; the tiles fly out past the camera | integrations said as a line ("it connects to the tools you use"), one tool tile a word |
| GhostFill | build | 60 f | ghost slots round a mark take their colours one app tile at a time, scattered, faster and faster, label pills popping beside a few | the "a whole set of tools in one place" beat: a registry, a suite, templates |
| FeedRush | emphasis | 80 f | a comment feed fills row by row, rushes into a vertical smear while a reading counter races, then brakes and lands on one highlighted row | the "it read all of it and found the one that matters" beat |
| StatCount | enter, emphasis | 60 f | glass stat cards cut on blank over a picture, their figures appear and count up in whole numbers, each at its own rate | the cost or the scale of a problem, told in figures |
| HandleGather | emphasis | 26 f | a word types in fresh ink while small squares hop in from round the frame and lock as the handles of its selection box | a name or a title being picked out on a canvas: the opening of a design or agent tool |
| DotCaret | enter | 40 f | a dot drops into a browser address field and stretches into the caret; the placeholder goes, the field widens, the view pushes in | a search or a request starting: the moment before typing |
| ChipRoll | emphasis | 45 f | an app chip inside a sentence rolls like a slot reel to the next tool, its neighbours faint above and below, the line closing up | the "it works with all of these" beat, said inside one line |
| LinkPanel | build | 70 f | a column of sources joined to the rows of a panel by bracket connectors, light pulses run along them, each row lights as its pulse arrives and settles, the totals count up | the "everything flows into one place" beat: tracking, syncing, sources feeding one result |
| BentoFly | enter | 20 f | on a cut, photo tiles, solid tiles, discs and a pill arrive from every side already moving and brake into a bento grid | a world or a set of stories assembling at once: the open of a section |
| SendLaunch | join | 24 f | the send button lifts away and the composer falls out of frame; on the cut a small spark of pixels on a dark ground leads the app window in with a smear | a prompt sent and the product starting to work: from the request to the result |
| FileDrop | build | 40 f | the pointer carries a file in on an arc, the file swinging from its tip like a pendulum, drops it into the composer, the send button appears | a document handed to the product: a contract, a brief, a spreadsheet |
| Cursor3D | emphasis | 20 f | a chunky extruded arrowhead cursor with a satin top, a side wall and a soft shadow glides onto a button, presses and rests with a slow tilt | a press in a soft, three-dimensional product world |
| BackdropSwap | emphasis | 35 f | a phone holds its place at the centre while the pictures behind it hard-cut every five frames, the phone shifting a few pixels with each | the "wherever you are" beat: one product in many places |
| FloodAway | exit | 30 f | the cards round a line flood one by one with a saturated colour, keeping their shape and corners, then blow away outward, the outer ones first, turning edge-on | clearing a frame of clutter to leave one line: "too much of this", then the answer |
| StickyType | emphasis | 16 f | a sticky label appears as a square, stretches while its words type into it and draws a connector to what it annotates | a comment or a note pinned on a design, a page, a plan |
| RowCool | build | 60 f | a progress log under a shimmering header: each row lands with its verb in its icon's colour, cools to the ink as the next arrives, the block nudging up | an agent working through its steps, with each step's kind visible |
| SkeletonSweep | build | 34 f | tinted skeleton bars cascade in a row a frame, then a warm band sweeps across and turns them into the real text behind it | an answer or a document being written in one go |

<!-- /library:pieces -->

## The design bar

Product UI in a film reads as real only when it is detailed: a generic white card with two grey lines reads as cheap.
Every piece here is built that way, and anything you add beside them should be too.

- Context: the focal component sits in its app (a window with a title bar and sidebar, a palette, a phone, a panel with
  a header and a composer), not alone on the ground.
- Density inside the focal component: avatars, names, timestamps, states and counts, small icons, hairline dividers,
  keyboard hints, hover and focus states. Believable data (real names, amounts, file names, times), different in
  every row.
- Type hierarchy: one title weight (600-660), body 400-560, muted secondary lines; primary UI text 30 px or more at
  1080p, secondary lines 24 px or more.
- Surfaces: one family (`surfaceStyle(L, level, radius)`: a hairline, a lit top edge, a layered shadow tinted to the
  ground, one light from above); radii in one scale per piece; even padding all round; pills padded (a quarter of the
  text size top and bottom, 0.7 at the sides: use `Pill`).
- Nothing cut: rows and labels are sized for their text, scrolling lists soften only at the card's edges.
- Logos: every piece that shows an app takes `mark` (a React node, for example a `<Brand>`); without one it draws a
  neutral glyph tile. Never draw a look-alike of a real product's mark.
- Real third-party screens (GitHub, VS Code, Figma, Slack, a mail app): show either the product's mark alone (`<Brand>`,
  `<BrandTile>`) or a faithful, detailed rebuild of its real screen, its own layout, colours, icons and wording, with
  the film's content in it. Start from the [host screens](library-hosts.md) (`GitHubPullRequest`, `GitHubIssueColumn`,
  `VSCodeWindow`); for a host they lack, rebuild it from a current screenshot of the real product, element by element.
  Never a rough mock (a grey box with the host's name, a title bar and two lines).

Never: a screen shake or a flash on a press, a card that leaves by fading while it rises, a thing that suddenly turns
the accent colour, a colour or light-dark switch with no reason, a faint gradient ground or wallpaper, a button only
partly highlighted, a line that lands the rest of its words at once while typing.

Every piece takes a look `L` (`lookLight(accent, ground)` or `lookDark(accent, ground)`), `at` (its first frame), its
content and `speed` (1 is the measured timing; it reaches the pointer, caret and checks inside). Times inside a piece
are relative to `at`. All are deterministic from the frame.

## In the reel

Every piece's frames in the reel (`--film library-ui`), and the one command that shows just that piece: its frames in
one still (run it in a film project; `render --film library-ui --range a-b` for the piece in motion).

<!-- library:reel (written by scripts/library-docs.mjs from src/kit/library/catalog/; edit the catalogue, not this table) -->

| Piece | Reel | Frames | Strip of just this piece |
|---|---|---|---|
| NoticePile | `library-ui` | 0-169 | `node scripts/frames.mjs library --strip NoticePile` |
| CardFan | `library-ui` | 170-281 | `node scripts/frames.mjs library --strip CardFan` |
| BannerPop | `library-ui` | 282-365 | `node scripts/frames.mjs library --strip BannerPop` |
| RowExpand | `library-ui` | 366-521 | `node scripts/frames.mjs library --strip RowExpand` |
| PickList | `library-ui` | 522-633 | `node scripts/frames.mjs library --strip PickList` |
| BoardDrag | `library-ui` | 634-765 | `node scripts/frames.mjs library --strip BoardDrag` |
| StepList | `library-ui` | 766-855 | `node scripts/frames.mjs library --strip StepList` |
| TaskRun | `library-ui` | 856-955 | `node scripts/frames.mjs library --strip TaskRun` |
| ActionMorph | `library-ui` | 956-1105 | `node scripts/frames.mjs library --strip ActionMorph` |
| Pointer (in ActionMorph) | `library-ui` | 994-1062 | `node scripts/frames.mjs library --strip Pointer` |
| PromptAnswer | `library-ui` | 1106-1295 | `node scripts/frames.mjs library --strip PromptAnswer` |
| ChatThread | `library-ui` | 1296-1495 | `node scripts/frames.mjs library --strip ChatThread` |
| SettingsCard | `library-ui` | 1496-1645 | `node scripts/frames.mjs library --strip SettingsCard` |
| ToggleSwitch (in SettingsCard) | `library-ui` | 1530-1560 | `node scripts/frames.mjs library --strip ToggleSwitch` |
| ValueSlider (in SettingsCard) | `library-ui` | 1590-1630 | `node scripts/frames.mjs library --strip ValueSlider` |
| CalendarWave | `library-ui` | 1646-1745 | `node scripts/frames.mjs library --strip CalendarWave` |
| PhoneDrop | `library-ui` | 1746-1895 | `node scripts/frames.mjs library --strip PhoneDrop` |
| SelectFrame | `library-ui` | 1896-1955 | `node scripts/frames.mjs library --strip SelectFrame` |
| HubPill | `library-ui` | 1956-2045 | `node scripts/frames.mjs library --strip HubPill` |
| GhostFill | `library-ui` | 2046-2135 | `node scripts/frames.mjs library --strip GhostFill` |
| FeedRush | `library-ui` | 2136-2265 | `node scripts/frames.mjs library --strip FeedRush` |
| StatCount | `library-ui` | 2266-2345 | `node scripts/frames.mjs library --strip StatCount` |
| HandleGather | `library-ui` | 2346-2395 | `node scripts/frames.mjs library --strip HandleGather` |
| DotCaret | `library-ui` | 2396-2485 | `node scripts/frames.mjs library --strip DotCaret` |
| ChipRoll | `library-ui` | 2486-2555 | `node scripts/frames.mjs library --strip ChipRoll` |
| LinkPanel | `library-ui` | 2556-2655 | `node scripts/frames.mjs library --strip LinkPanel` |
| BentoFly | `library-ui` | 2656-2695 | `node scripts/frames.mjs library --strip BentoFly` |
| SendLaunch | `library-ui` | 2696-2755 | `node scripts/frames.mjs library --strip SendLaunch` |
| FileDrop | `library-ui` | 2756-2825 | `node scripts/frames.mjs library --strip FileDrop` |
| Cursor3D | `library-ui` | 2826-2895 | `node scripts/frames.mjs library --strip Cursor3D` |
| BackdropSwap | `library-ui` | 2896-2945 | `node scripts/frames.mjs library --strip BackdropSwap` |
| FloodAway | `library-ui` | 2946-3005 | `node scripts/frames.mjs library --strip FloodAway` |
| StickyType | `library-ui` | 3006-3050 | `node scripts/frames.mjs library --strip StickyType` |
| RowCool | `library-ui` | 3051-3135 | `node scripts/frames.mjs library --strip RowCool` |
| SkeletonSweep | `library-ui` | 3136-3185 | `node scripts/frames.mjs library --strip SkeletonSweep` |

<!-- /library:reel -->

## Detail Files

- `~/workspace/custom-skills/cinetic/references/library-ui-shared.md` — surfaces and small parts, `Pointer` (keys, press, exit, touch) and `Caret`/`InkTyped`/`InkWords`, in full. Open with `muse.read` before any press, drag, hover or typing in a product scene, or when building UI beside the library pieces.
- `~/workspace/custom-skills/cinetic/references/library-ui-stacks-lists.md` — `NoticePile`, `CardFan`, `BannerPop`, `RowExpand`, `PickList`, `BoardDrag`, `StepList`, `TaskRun` and `CalendarWave`, each in full (example, props, numbers, caution). Open with `muse.read` for notices stacking, an item opening, finding one row, work moving on a board, a stepped list, a task run or a week filling.
- `~/workspace/custom-skills/cinetic/references/library-ui-input-state.md` — `PromptAnswer`, `ChatThread`, `ActionMorph`, `SettingsCard` with `ToggleSwitch`/`ValueSlider`/`SelectFrame`, and `PhoneDrop`, each in full. Open with `muse.read` for an assistant answering, a conversation, the one action of a scene, configuring the product, or a message answered on a phone.
- `~/workspace/custom-skills/cinetic/references/library-ui-feeds-sentence.md` — `FeedRush`, `GhostFill`, `LinkPanel`, `StatCount`, `HubPill`, `ChipRoll`, `StickyType` and `HandleGather`, each in full. Open with `muse.read` for a feed read down to one row, a set of tools filling in, sources flowing into a panel, figures counting, or integrations and notes said inside a line.
- `~/workspace/custom-skills/cinetic/references/library-ui-pointers-scenes.md` — `DotCaret`, `FileDrop`, `Cursor3D`, `RowCool`, `SkeletonSweep`, `BentoFly`, `SendLaunch`, `BackdropSwap` and `FloodAway`, each in full. Open with `muse.read` for a search starting, a file handed over, a press in a soft 3D world, an agent's progress log, an answer being written, or a scene assembling, launching, swapping backdrops or clearing.
