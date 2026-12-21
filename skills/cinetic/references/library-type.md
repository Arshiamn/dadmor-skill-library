# Library: type

**What it is for:** making words the event: a statement landing, a line arriving, leaving, changing in place or being marked, words that carry pictures. Reach first for `RiseLine` (the clean default), `InkLine` (a line said word by word on the voice), `WeightLine` (a bold statement), `MarkPhrase` (one phrase marked) and `CutAway` (taking a line apart). Not here: full-frame joins ([turns](library-turns.md)), product UI that types (`PromptAnswer`, `ChatThread` in [ui](library-ui.md)), wordmarks and lockups ([objects](library-objects.md)). Near neighbours elsewhere: `CaretFollow` beside `CaretCam` (camera), `TrackedType` beside `TrackOverlay` (fx), `DotWord` beside `DotScreen` (fx), `PushApart` beside `DotIris` (turn), `InlineChip` beside `ChipBloom` (turn) and `SlotSwap` (object), `PartStack` beside `DealtStack` (object), `CornerLine` beside `CornerHunt` (fx), `BlockOut` beside `StampHop` (turn); which to use when is in [library.md](library.md#near-neighbours-across-categories), and the pieces by job in [library.md](library.md#pick-by-job).

Import them from the kit (`import { WeightLine, BarStack, LightWord } from '../../kit';`). The reel `library-type` shows every piece with its name in the corner; `frames.mjs library --category type` lists them. Pick from the table below, then open the detail file for that piece's example, props, numbers and caution.

Every piece reads the frame itself and takes `at` (its first frame), its content, size (`size` is the font size in px), position (`x`, `y`, the centre; default the frame's centre), colours, a timing control (`dur`, `gap`, `per`, `cps` or `speed`) and a `seed` where there is randomness. Statements are in `fonts.inter`, sentence case, without a full stop unless the sentence needs one; punctuation is never animated and never marked.

Never: letters that start widely spaced and pull together; a line that leaves by fading while it rises (use an exit from [library-type-exits.md](library-type-exits.md) or a hard cut on the beat); a typed line that lands its rest at once; a counter that blurs or smears; a flash or an inverted frame; a label in uppercase mono; an eyebrow line over a statement.

## At a glance

<!-- library:pieces (written by scripts/library-docs.mjs from src/kit/library/catalog/; edit the catalogue, not this table) -->

| Piece | Does | About | Looks like | Reach for it for |
|---|---|---|---|---|
| WeightLine | enter, emphasis | 40 f | words land one or two at a time with weight: big, blurred and warm, dropping to size while the line re-centres | a statement said word by word on the beats; optionally one word set on a block |
| BarStack | enter, exit | 25 f | three big lines slide in staggered, a solid bar wipes behind one so it reads reversed, then they drift apart | a short three-line claim with one word to stress |
| ScaleJump | enter, emphasis | 30 f | one word giant and cropped, pushing in; hard cuts to a middle size, then to line size, the rest of the line joining | size as meaning: one word that should hit before its sentence |
| BlockOut | exit, join | 14 f | the line is replaced by a solid block of its width, which grows to cover the frame or snaps shut to the right | an exit that is also a turn into a shot on the cover colour |
| RiseLine | enter, exit | 20 f | each word rises from behind its own baseline mask; a word can roll to another in place; the mask closes to leave | the clean default entrance for a line; a word swapped in place; a clean exit |
| MarkPhrase | emphasis | 14 f | a flat highlight sweeps behind a phrase (the words turn to its ink as it passes) or an underline draws under it | a line already on screen that needs one phrase marked |
| BlurSweep | enter | 45 f | a line comes into focus left to right, each letter sharpening from a heavy blur inside a soft front | a message, a quote, a line that should feel spoken |
| RollType | enter, emphasis | 30 f | a line typed unevenly in place, then its last digit rolls like a counter in whole steps and lands with a dash | a year becoming the next, a version, a count |
| TrackedType | enter, idle | 40 f | a word on a shallow crest, each letter in a turning outlined box with live coordinates, dashed loops between them | motion tracking laid over type: a technical, analytic voice |
| LightWord | enter, emphasis | 60 f | a bulging wall of coloured lights pulls back while a label decodes in the middle, then falls away to white lights | a year, a number or one short word, once, loud |
| TileWord | enter, emphasis | 30 f | a giant word builds out of a lattice of outlined cells on a tilted plane, then cuts flat, every tile dotted | the turn of an argument, full width, one or two short words |
| DotWord | enter | 20 f | a word in dot-matrix typed letter by letter, the dots soft square LEDs; glitch frames slip rows sideways | a short word with a digital, signal-like voice |
| DotDive | join, exit | 34 f | one plain letter cuts to dot-matrix, grows toward the lens and becomes a deep field of dots the camera flies through | a letter as the way into the next shot |
| HostType | build, enter | 60 f | one statement typed into a prompt field while the product around it changes by hard cut every few frames | a statement that is also the product in use, across many hosts |
| DropWord | enter, exit | 40 f | heavy lowercase letters fall in one by one, squash and bounce, small characters pop in around them; they scatter | a playful brand word with characters of its own |
| ArcToss | enter, exit | 20 f | a word tossed in: letters drop on curves in a quick wave, a ribbon unrolling into place, then ease back | one word that should arrive lightly, a title |
| PushApart | exit, join | 28 f | the gap in a short line prises open while a dot grows in it, then a cut to the object whole, the halves sliding off | a line that gives way to the product's icon, character or device |
| InkLine | enter, build | 45 f | a centred line built word by word: each word cuts on in a tint (grey, a hue path, warm light) and inks while the line re-centres, most of the move on the arrival frame | the voice-over line: a statement said word by word on the voice or the beat |
| ScrambleType | enter, emphasis | 20 f | wrong glyphs change every few frames and lock into the word letter by letter, optionally inside corner brackets that roll it to the next word | a word that is computed, decoded or chosen: a status, a label, a step name |
| FaceCycle | enter, emphasis | 30 f | each new word of a caption arrives in a pixel face, cuts to a bold italic, then lands in the sans; one word may flip back to the italic | a caption with a playful maker voice beside pictures or products |
| CornerLine | enter, build | 40 f | a line built word by word inside four small corner marks that jump outward as it widens; the marks arrive as doubled dashes that collapse to squares | one framed statement: a tagline, a definition, the line the film is about |
| CutAway | exit | 4 f | a held line loses whole words by cut from its end (re-centring) or from its start (the rest in place), a step every frame or two | a line taken apart so the next phrase can take its spot |
| GradientPass | enter, emphasis | 60 f | a colour gradient clipped to the glyphs passes along the line: letters appear at a soft front in amber, run through orange to brick and settle to the ink behind a slower front | a closing line or a title that should feel lit as it is said |
| TypeHead | enter | 30 f | a line typed letter by letter whose newest letters (or the word being typed) are in an accent that cools to the ink, a coloured head running with the caret | a query, a name or a title being typed, outside or inside a product |
| CaretFollow | enter | 60 f | a prompt typed at a giant size after two caret blinks, centred while it fits; then the camera holds the caret in short smeared jumps so the start of the line leaves the frame | the one prompt or question a film is about, said big |
| InlineChip | emphasis | 30 f | a rounded picture opens inside a sentence from a sliver to its width, pushing the words apart; its picture swaps every few frames and it can grow | a sentence that names something worth seeing: the photos, the product, the people |
| EchoStack | emphasis, exit | 40 f | one word repeated into a stack of whole, dimmer echoes (rows above and below, a copy sliding out to each side); labels pop beside it; then the echoes clear and the whole word steps closer by cuts until a letter fragment fills the frame | a word that means growth or quantity, said once and loud, leading into the next scene |
| TagSlap | emphasis | 40 f | small tilted label tags slap across a big word one after another, each opening from its centre in three frames | attributes of one thing (what a studio makes, what a product does) laid on it |
| GatherLine | enter | 30 f | the words or letters of a line sit scattered across the frame and drift, then gather into one set line on a single frame or by a short slide | a line that comes together: sorting, collecting, a scattered idea made one |
| LightStreak | enter, exit | 8 f | a caption born from a horizontal streak of light: streak lines, the word doubled and smeared sideways, then sharp; it dies back into the streak | a caption over footage or a dark scene that should feel broadcast or remembered |
| ClipExit | exit, join | 8 f | an object slides across a held line and the letters are cut at its leading edge, so the line disappears behind it | a line that hands the frame to the product: its icon, a window, a card the story goes into |
| SplitWord | enter, emphasis | 12 f | a big word split around a picture: the halves slide out from behind it, inner letters tucked under its edges, while the picture smears and swaps | a word whose subject is a picture: places, people, work being shown |
| HingeWord | enter, emphasis | 10 f | a word flips up from lying flat on its baseline, rising and darkening to ink; to swap, it steps back toward grey, tips back and the next one flips up | one word in a slot beside a picture or a device that changes two or three times |
| StepWhip | enter | 30 f | each word cuts on inside its own slot, shifted right and cropped, and jumps left in halving steps on a 12 fps clock until it sits; no word is drawn away from its place, the line never re-centres and its spacing breathes | a hand-made, stepped voice for a short line said in phrases |
| PartStack | emphasis | 24 f | two words of a held line part to open a slot and small pictures cut on into it one after another, overlapping in a loose cluster | a line about people, places or things that should be seen: the pictures arrive inside the sentence |
| SlideOff | exit | 10 f | a held line slides off sideways, accelerating and smearing more as it goes, cut on the move; two lines can shear apart | an exit into a shot that starts moving the same way |
| EatSquares | exit, join | 18 f | a name is eaten from the left a glyph a frame while a row of solid squares grows in its place, each from a speck, until only the squares remain | a name that becomes a mark or a grid made of squares |
| OutlineFill | enter | 90 f | a title writes itself as a thin double contour (drawn outside the letters, never the inner contours of the font) glyph by glyph at a hand pace, then fills left to right, each glyph blooming in from a blur while its contour fades | a title or a name that should feel drawn before it is set |
| WordTicker | enter, build | 40 f | each new word slides in from the right and pushes the line left, the oldest words dropping off; now and then a glowing block flashes over a word | a sentence said fast as a running ticker, keeping only its last words |
| RandomFill | enter | 10 f | a short line appears letter by letter in a shuffled order, the newest letters in a tint | a status or a label that comes up as if computed |
| LetterRewrite | emphasis | 24 f | a word is rewritten in place: its letters go from the end one by one, then the new word rises in letter by letter, the line re-centring | one word becoming another (a state, a version, a name) |
| TokenBlocks | enter | 30 f | code grows as blocks becoming words: each token appears as a tinted box its own width, then its text cuts on inside and the box clears | code or a query being written by the product |
| GiantTruck | enter, join | 30 f | a cut to a giant line cropped by the frame, already moving: the camera trucks along it, fast and smeared at first, settling on its last word | a claim read as it passes, big, after a cut |

<!-- /library:pieces -->

## Where each piece is described

- Lines that land, size as meaning — `WeightLine`, `RiseLine`, `MarkPhrase`, `BlurSweep`, `ScaleJump`, `GiantTruck`: [library-type-lines.md](library-type-lines.md)
- Type with a texture, playful letters, words in a product — `RollType`, `TrackedType`, `TileWord`, `DotWord`, `LightWord`, `DotDive`, `DropWord`, `ArcToss`, `BarStack`, `HostType`: [library-type-texture.md](library-type-texture.md)
- Exits — `PushApart`, `BlockOut`, `CutAway`, `SlideOff`, `EatSquares`, `ClipExit`: [library-type-exits.md](library-type-exits.md)
- Voice lines and captions — `InkLine`, `CornerLine`, `FaceCycle`, `TypeHead`, `CaretFollow`, `LightStreak`, `StepWhip`, `WordTicker`, `TokenBlocks`: [library-type-voice.md](library-type-voice.md)
- Words with a treatment, words and pictures — `OutlineFill`, `RandomFill`, `LetterRewrite`, `ScrambleType`, `GradientPass`, `TagSlap`, `EchoStack`, `InlineChip`, `PartStack`, `SplitWord`, `HingeWord`, `GatherLine`: [library-type-treatment.md](library-type-treatment.md)

## In the reel

Every piece's frames in the reel (`--film library-type`), and the one command that shows just that piece: its frames in one still (run it in a film project; `render --film library-type --range a-b` for the piece in motion).

<!-- library:reel (written by scripts/library-docs.mjs from src/kit/library/catalog/; edit the catalogue, not this table) -->

| Piece | Reel | Frames | Strip of just this piece |
|---|---|---|---|
| WeightLine | `library-type` | 0-89 | `node scripts/frames.mjs library --strip WeightLine` |
| BarStack | `library-type` | 90-169 | `node scripts/frames.mjs library --strip BarStack` |
| ScaleJump | `library-type` | 170-249 | `node scripts/frames.mjs library --strip ScaleJump` |
| BlockOut | `library-type` | 250-295 | `node scripts/frames.mjs library --strip BlockOut` |
| RiseLine | `library-type` | 296-387 | `node scripts/frames.mjs library --strip RiseLine` |
| MarkPhrase | `library-type` | 388-471 | `node scripts/frames.mjs library --strip MarkPhrase` |
| BlurSweep | `library-type` | 472-541 | `node scripts/frames.mjs library --strip BlurSweep` |
| RollType | `library-type` | 542-603 | `node scripts/frames.mjs library --strip RollType` |
| TrackedType | `library-type` | 604-673 | `node scripts/frames.mjs library --strip TrackedType` |
| LightWord | `library-type` | 674-753 | `node scripts/frames.mjs library --strip LightWord` |
| TileWord | `library-type` | 754-823 | `node scripts/frames.mjs library --strip TileWord` |
| DotWord | `library-type` | 824-893 | `node scripts/frames.mjs library --strip DotWord` |
| DotDive | `library-type` | 894-938 | `node scripts/frames.mjs library --strip DotDive` |
| HostType | `library-type` | 939-1038 | `node scripts/frames.mjs library --strip HostType` |
| DropWord | `library-type` | 1039-1134 | `node scripts/frames.mjs library --strip DropWord` |
| ArcToss | `library-type` | 1135-1204 | `node scripts/frames.mjs library --strip ArcToss` |
| PushApart | `library-type` | 1205-1280 | `node scripts/frames.mjs library --strip PushApart` |
| InkLine | `library-type` | 1281-1520 | `node scripts/frames.mjs library --strip InkLine` |
| ScrambleType | `library-type` | 1521-1604 | `node scripts/frames.mjs library --strip ScrambleType` |
| FaceCycle | `library-type` | 1605-1668 | `node scripts/frames.mjs library --strip FaceCycle` |
| CornerLine | `library-type` | 1669-1738 | `node scripts/frames.mjs library --strip CornerLine` |
| CutAway | `library-type` | 1739-1778 | `node scripts/frames.mjs library --strip CutAway` |
| GradientPass | `library-type` | 1779-1862 | `node scripts/frames.mjs library --strip GradientPass` |
| TypeHead | `library-type` | 1863-1918 | `node scripts/frames.mjs library --strip TypeHead` |
| CaretFollow | `library-type` | 1919-2008 | `node scripts/frames.mjs library --strip CaretFollow` |
| InlineChip | `library-type` | 2009-2092 | `node scripts/frames.mjs library --strip InlineChip` |
| EchoStack | `library-type` | 2093-2135 | `node scripts/frames.mjs library --strip EchoStack` |
| TagSlap | `library-type` | 2136-2199 | `node scripts/frames.mjs library --strip TagSlap` |
| GatherLine | `library-type` | 2200-2255 | `node scripts/frames.mjs library --strip GatherLine` |
| LightStreak | `library-type` | 2256-2315 | `node scripts/frames.mjs library --strip LightStreak` |
| ClipExit | `library-type` | 2316-2365 | `node scripts/frames.mjs library --strip ClipExit` |
| SplitWord | `library-type` | 2366-2425 | `node scripts/frames.mjs library --strip SplitWord` |
| HingeWord | `library-type` | 2426-2501 | `node scripts/frames.mjs library --strip HingeWord` |
| StepWhip | `library-type` | 2502-2561 | `node scripts/frames.mjs library --strip StepWhip` |
| PartStack | `library-type` | 2562-2611 | `node scripts/frames.mjs library --strip PartStack` |
| SlideOff | `library-type` | 2612-2643 | `node scripts/frames.mjs library --strip SlideOff` |
| EatSquares | `library-type` | 2644-2687 | `node scripts/frames.mjs library --strip EatSquares` |
| OutlineFill | `library-type` | 2688-2787 | `node scripts/frames.mjs library --strip OutlineFill` |
| WordTicker | `library-type` | 2788-2847 | `node scripts/frames.mjs library --strip WordTicker` |
| RandomFill | `library-type` | 2848-2883 | `node scripts/frames.mjs library --strip RandomFill` |
| LetterRewrite | `library-type` | 2884-2933 | `node scripts/frames.mjs library --strip LetterRewrite` |
| TokenBlocks | `library-type` | 2934-2983 | `node scripts/frames.mjs library --strip TokenBlocks` |
| GiantTruck | `library-type` | 2984-3033 | `node scripts/frames.mjs library --strip GiantTruck` |

<!-- /library:reel -->

## Detail Files

- `~/workspace/custom-skills/cinetic/references/library-type-lines.md` — lines that land and size as meaning, each piece in full (example, props, numbers, caution). Open with `muse.read` when a statement must land, a phrase is marked, or size carries the meaning.
- `~/workspace/custom-skills/cinetic/references/library-type-texture.md` — type with a texture, playful letters and words in a product, each piece in full. Open with `muse.read` for textured or playful type, or a statement typed into a product.
- `~/workspace/custom-skills/cinetic/references/library-type-exits.md` — exits, each piece in full. Open with `muse.read` when a held line must leave or hand the frame on.
- `~/workspace/custom-skills/cinetic/references/library-type-voice.md` — voice lines and captions, each piece in full. Open with `muse.read` for a voice-over line, a caption or a typed line.
- `~/workspace/custom-skills/cinetic/references/library-type-treatment.md` — words with a treatment and words with pictures, each piece in full. Open with `muse.read` for a treated word, a sentence carrying pictures, or a line that gathers.
