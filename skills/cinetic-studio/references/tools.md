# Working commands

Run in the film project; `<S>` = this skill's absolute `scripts` path, quote spaced paths. Python 3.10+, FFmpeg (libx264, ffprobe) for index/grids/review; NumPy for timing/renderer/mixer. Project environment; nothing installs in the skill. Brisk start: [effects and pace tools](effects.md) (pace check: NumPy/FFmpeg/ffprobe); NumPy/OpenCV compositor/previews.

Core commands only — worked code/flags/JSON in the detail files at the end; open the named one first. Comparison/study/listening outputs hold real recordings/artwork: keep private. Measurements nominate; verify by ear/eye.

## Find a score and the right take

Cleared files/original recording first. `suggest` searches [70 music selections, 18 artists/ensembles, 57 sound sources](catalog.json) offline with editing idea + source page. Hear ≥2 different contenders over the same shot; confirm current terms; keep file + permission record.

```text
python <S>/sound.py suggest music --prefer "live chamber expressive counterpoint" --shortlist 4
python <S>/sound.py suggest fx --prefer "bristle grain wet" --shortlist 3
python <S>/rhythm.py audio/score.mp3 --bpm 117 --out score
python <S>/rhythm.py audio/latch.wav --fx --frame 360
python <S>/sound.py add music theme --file audio/score.mp3 --credit "Track and artist" --terms "License and link" --source "https://example.org/track" --bpm 117 --zero .08 --tags "pulse"
python <S>/sound.py add fx latch --file audio/latch.wav --credit "Recording and creator" --terms "Recorded for this film" --hit 96 --tags "metal click"
python <S>/sound.py grid music theme --fps 60 --start .08 --seconds 40
python <S>/sound.py verify music
python <S>/sound.py credits music theme --edits "Excerpt edited to picture, faded and mixed with sound effects."
```

`--match` all terms; `--prefer` tag fit; `--shortlist` varied artists/instrumentation. `--used <credits.md>` (repeatable) skips linked source pages, `--avoid "<full name>"` excludes more; mirrors can slip — verify side by side. Compare 2–8: `st.audition([("audio/a.wav",9.5),("audio/b.wav",24.0)],"work/compare.wav",seconds=8)` — private 48 kHz stereo, equal excerpts, constant gains, shared loudness lowered for headroom; align accents to one proof frame.

Index `audio/library.json` preserves entries (`--library` overrides); omit tempo/beat = free timing; `--zero` s, `--hit` ms. `credits` rechecks SHA-256, prints public credit/source/terms/edits only, takes in cut only. CC BY: title/artist/original+license links/edit; re-confirm per destination. Per-source licensing: [tools-sound.md](tools-sound.md#find-a-score-and-the-right-take).

`rhythm.py`: `--start`/`--zero` in source seconds, `--seconds` limits analysis, no `--bpm` = tempo candidates; `map.svg`/`timing.csv` split source vs edit timing. Strong competing phase often = offbeat; count half/double-time; never force free performance onto a pulse. First attack ≠ head silence ≠ largest peak (tick ~11 ms, latch ~96 ms): pick what matches picture; negative placement = trim head at opening.

## Drive a small motion with a recording

From a stem, [single load, damped response](type-and-vfx.md#let-a-sound-move-one-part): `rhythm.decode(path, rate=48000, stereo=True)`; `rhythm.pressure(samples,(low,high))` maps band RMS `floor_db`→`top_db` (default −50→−20 dBFS) to 0–1, a recording band not room pressure. `start` = first sample's edit time; `.at()` takes shutter times/arrays; Hann `window_ms=30` delays ~half its width; `attack_ms=4`, `release_ms=55`. Real onset for contact; this is material after the strike. `.flex(hz=6.5, damping=.62)`: driven oscillator, 400 samples/s, <1 rings, =1 critically damped, signed/overshooting. Frequency well under half film rate; re-measure stretched audio. [tools-sound.md](tools-sound.md#drive-a-small-motion-with-a-recording)

## Listen against one picture

Shortlist with `st.audition`; full mixes with `listen.py` (NumPy, FFmpeg `ebur128`, local only) — open output `index.html`, data in `guide.json`, originals linked in place (same drive).

```text
python <S>/listen.py master.mp4 --cues points.json --out work/guide
python <S>/listen.py master.mp4 --effects effects.wav --cues points.json --out work/foley
python <S>/listen.py mixes/piano.wav mixes/strings.wav --compare --picture cut.mp4 --cues points.json --out work/choices
python <S>/listen.py mixes/final.wav --compare --speaker --fps 60 --out work/translation
```

`--compare`: ≤8 aligned takes, same duration/edit/start; `--picture` one H.264 constant-rate cut from zero. Constant gain per take, loudness down from `--target` (−18 LUFS) for headroom, measured post-encode, audition-only; switch by ear, then **Reveal recording**. `--speaker`: matched mono at 280 Hz/6.4 kHz, no substitute for a device check. 48 kHz WAV best; mono/stereo 0.4–300 s; `--fps` 60 default. `--effects`: one full-length stem per film in order, identical automation/gain/sidechain (check stem sum); **S** toggles **Full mix**/**Effects only**. `--cues`: `[{"frame":149,"action":"First strike","before":1.2,"after":2.4}]`, zero-based, defaults 1.4/2.4 s. Keys/meters: [tools-sound.md](tools-sound.md#listen-against-one-picture).

## Keep the camera and event in agreement

`stage.py` helpers: pixels/radians, poses map local→parent. Graphics APIs: translation, rotation, then scale (point meets scale first). Prefer vectors/native camera for drawing.

```python
import sys; sys.path.insert(0, "<S>")
import stage as st
press = st.frame(12, bpm=117, fps=60)
def camera(t):
    p = st.travel(t, .8, 1.57); z = st.zoom(1, 4, p)
    return st.Pose.focus((1270,680), st.arc(p,(1270,680),(1000,690),(960,540)), z)
```

Anchor labels/points/masks to the same selection (`point`, `child`, `inverse().child` preserves world pose). `Pose.match` maps segment→segment for a cut; `Pose.fit` least-squares translation/rotation/scale from ordered correspondences; `track` through (time, px, px/s) points — inspect overshoot. `st.handoff(out, in, cut)` gives `max_px`/`max_velocity_change`; perfect position can hide an abrupt stop. Code: [tools-camera-type.md](tools-camera-type.md#keep-the-camera-and-event-in-agreement).

### Space moving silhouettes

Project outlines through the camera; measure visible edges, excluding padding/shadows; keep order if paths cross. `st.row_offsets(edges, 24, limits=(80,880))` = screen-px translation each, least squared shift under the gap; `center=` packs equal gaps; blending both in [0,1] preserves the gap. Fresh projections every sample (feedback drifts); top/bottom for vertical; impossible = `ValueError`, recompose or plan crossings with depth order. [tools-camera-type.md](tools-camera-type.md#space-moving-silhouettes)

## Keep type sharp through a camera move

`lettering.py` needs `skia-python` + `uharfbuzz`; local sans TTF/OTF at real weight/coverage, shape runs whole, outline inside its surface transform; multiscript/bidi/fallback/color fonts need a layout engine. Specimen before storyboarding, new PNG each time:

```sh
python <S>/lettering.py --specimen type.png --text "Hi 04:25 AV gq" fonts/Regular.ttf fonts/UI.ttf
```

Blue sans, orange inspect, x omitted/nonzero/`shape` raises; metadata can lie — inspect with real copy, record family/file/license/axes. `caption(file,text,size=62,y=.55)`: 1080-px-short-edge size, ink centered, one line, 10%/9% margins. `shape().place()`; `font_report().axes` ranges fail early if bad; `width` incl. advances, `ink` true bounds, `fits()` asserts, `select`/`clusters` keep spacing. Verify tabular digits/kern; illegible = better shot. Camera: margins first/last/nearest; `st.sample_count(...,spacing=2)` (1 fine). 125 px/frame×.36=45 px: 6 samples 7.5 px spacing, 23 <2 px. Fast frames only, or less exposure; cuts `cut=True`+`render(cuts=)`. [tools-camera-type.md](tools-camera-type.md#keep-type-sharp-through-a-camera-move)

### Stabilize moving thumbnails

Shimmering shrink (rails, small type) vs an area-reduced reference: `st.raster_passes(source_size, size, opacity)` returns ≤2 `(w,h,opacity)` source-over draws, opacities summing to request. Output-px midlines; opaque sources; cached exact sizes area-filtered from original; same bounds, clip once. Transparent: premultiplied shader, composite once. Steep: anisotropic filtering. Live text/controls at final resolution. [tools-camera-type.md](tools-camera-type.md#stabilize-moving-thumbnails)

## Render and mix

`scene(t,frame)` → RGB NumPy (1080,1920,3) uint8; t for positions, frame for stepped/impact/sign/shot choices; proper alpha, anti-aliasing, sharp holds.

```python
st.render(scene, "contact.mp4", 40, start=330, stop=400, samples=3)  # stop exclusive
st.render(scene, "picture.mp4", 40, fps=60, cuts=[360,1590],
          samples=lambda t: 5 if 5.2 < t < 6.7 else 2, threads=4,
          cache="work/parts", chunk=240, inputs=[__file__,"fonts/Regular.ttf"], revision="take 1")
hit = st.Cue("audio/latch.wav", 360, 96, 0, .24, -12, "latch", pan=.12)
print(hit.contact())
st.finish("picture.mp4","launch.mp4",40,60, bed=("audio/score.mp3",.08),
          cues=[hit], ducks=[(360,.16,.08,5)], log="cues.json")
```

Unique revisions; `st.expose` stills, `linear=True` reflections; budget a test. Cache: everything in `inputs`, bump `revision` for outside changes, deterministic incl. samples; reruns reuse intact 240-frame parts, verify timestamps, protect outputs, inspect joins; omit cache/chunk/inputs/revision together for one encode.

`Cue`: file, zero-based frame, **source hit ms**, trim start/length s, peak dBFS, action; `pan`, `speed` (pitch+duration), `reverse`, `tail`. Duck: (frame, lead, recovery, dB). Same frame picture/sound. `contact()`: `rise_ms`/`peak_ms` vs contact (positive late), `source_ms` untrimmed. `at_peak()` for crisp switches (−20/+35 ms; narrow on `multiple`); ears decide rolls/wood/breaths/swells. `music_cut` aligns source→frames; `mix_audio` premix; `finish` loudness + AAC, picture untouched — re-measure encoded. `sync_cues` matches within 85 ms for `review.py --cues`; loops/tails/processing mislead, listen before shifting. [tools-render-review.md](tools-render-review.md#render-and-mix)

### Follow the picture in stereo

Track a point/group center in final projection; separate paths for parting groups; score/ambience own field. `cue.follow(positions, width=1920, reach=.6)`: copy, strictly increasing (frame,x) path replaces pan, reach caps edge balance, ends hold, subframe-sample fast turns, one shot per path. Project `fps` to `sound`/`contact`/`at_peak`; curve follows edited contact; mono power constant, wide stereo keeps content — check mono, low volume. [tools-render-review.md](tools-render-review.md#follow-the-picture-in-stereo)

## Check color on a short proof

Representative frames, **same pipeline incl. muxer**; dark neutral, pale ground, brightest brand vs source. Limited Rec.709 H.264, one track:

```text
python <S>/review.py proof.mp4 --color-only
```

Writes nothing; splits MP4 color box from first AVC header. Codes primaries/transfer/matrix all 1, full-range 0; (2,2,1) hides behind merged reports; no `trace_headers` = combined tags only. `--web` repeats on final. Full-range RGB ready for Rec.709: convert, then tag:

```text
-vf "scale=in_range=full:out_color_matrix=bt709:out_range=tv,format=yuv420p,setsar=1,setparams=range=tv:color_primaries=bt709:color_trc=bt709:colorspace=bt709" -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv
```

Linear/HDR/wide-gamut/other-transfer converts upstream; tagging changes no values. Probe disagreement: check pixel origin before remuxing.

## Review a delivered file

```text
python <S>/review.py launch.mp4 --fps 60 --size 1920x1080 --seconds 40 --max-peak -1 --web --auto --html --cues cues.json --frame 1590 --detail 360 960 540 --width 256 --out proof
```

`proof/index.html`, paths intact; decoded strips sign off. **Compare cut** adds B, data still A. `overview.png`, `strip-*.png`, `--detail/--width` crop, scanline. `report.json` errors; `delta.csv` vs (L+R)/2 peak (cancels; loudness originals). `--cues` JSON/CSV + optional match evidence. `--web` = H.264/yuv420p/limited-709/square/constant/48 kHz AAC preset, else omit. `--minimum/--strict-cadence/--silent/--auto` (inspect extras). Suggestions ≠ failures; recheck mux after repair. [tools-render-review.md](tools-render-review.md#review-a-delivered-file)

### Read the script on its own

Separate ad language from editor/UI labels: `line` actual words, `role` promise/exception/proof, `label` editor note, `readable` first legible frame, `read_until` first failing frame (real change, not curve end); `--launch --edit` adds `carry`/`motion`.

```sh
python <S>/review.py --plan edit.json --seconds 6 --fps 60
```

Real duration; JSON only. Read `script` lines alone: when purpose clears, which gaps demonstrate vs retell. Overlaps count once in `clear_frames`; word counts cannot judge difficulty; no score proves quality. Example: [tools-render-review.md](tools-render-review.md#read-the-script-on-its-own).

### Play the words before there is a movie

`--html --out work/rehearsal`: browser rehearsal (Space, arrows, Shift+arrow, click line → first clear frame, repeat isolates, green clear union, `#film-2@87` deep link). Repeat `--plan/--name` for **Compare timing**; **Add audio** local, forgotten on close; neutral type proves no real legibility. Export review (`--launch --edit --html`): **Script** loops clear intervals, **Words only**, **Frames** before/first/mid/last/after, **Reads** nonverbal — cut A, your intervals, nothing recognized. Edit map kinds product/action/result/context/effect/copy/brand, frames from zero increasing, optional `sample`/`feature`: [tools-render-review.md](tools-render-review.md#play-the-words-before-there-is-a-movie). Compare `edit-01.png` vs `overview.png`.

## Choreograph a line and a change of shape

Launches: [the shot method](launch.md). [motion.py](../scripts/motion.py): exact positions, no house style. Examples: [tools-motion.md](tools-motion.md#choreograph-a-line-and-a-change-of-shape).

### Exchange a word and an image at native scale

Common baseline, ink-centered, middle exchanged on a cut (`motion.exchange(frame,(start,switch,end),old_w,new_w,clearance=14,latch=frame)`, `motion.row([...],960,gap=21,safe=(192,1728))`), outers release. Width-test all frames incl. widest gap; clip in parent only; true projected widths per subframe; gap arrays allowed. RTL shaped visual order, ligatures intact, designed in-language. Real image into returned rect, height from source width.

### Let a line of type travel with the material

Shape, then rigid ink by one pose from the real edge (`Polyline`, `edge.pose(distance,footprint,offset=-20)`): kerning/connections/weight preserved. Output px; short span = small-turn response, word-width = gentle banking. Positive offset down (LTR); open path rejects overrun, `closed=True` wraps, `np.unwrap` angles. `quad_gap` vs controls throughout (0 contact, negative overlap), full shutter, stroke/shadow in; counters need ink checks.

### Change a printed shape into an opening

`motion.contour(a,b,pins=[(0,0),...],spacing=4)`: vertex-index landmarks, first pair seam, auto-close, same coordinates/transforms both sides. Arc-length pairing, winding aligned; holes separate loops + fill rule. Inspect intermediates — area misses self-intersection; folds need new pins, covered cut, or true solid. Outline clips without stretching.

### Lead with the change in material

Real fields (edge distance, arrival order), precomputed. `motion.ridge(arrival,t,softness=1.5,band=2.2)`: coverage + endpoint-vanishing response, subject-confined, float masks, shared units. Cellular: [stage.reveal_mask](../scripts/stage.py). Band = material consequence, not glow. Signature `center_mark` on tight bounds, once, held to close.

### Let the tip leave the mark

`motion.imprint(tips,(w,h),origin=(x,y),samples=2)` solves first contact/sample — same path tool+mask, deformed bristle ends, page coordinates if page moves. Bake; `at(fractional,develop=.4,wet=3)` coverage then decaying wet mask (coverage included), input units. Dense bends, split lifts, coat per imprint, earliest wins. Tight crop: 2/axis ≈63 MiB at 1080p.

## Test the opening without a title or a soundtrack

Pictures only. [study.py](../scripts/study.py): NumPy, FFmpeg/ffprobe, one packet/picture.

```sh
python <S>/study.py launch.mp4 alternate.mp4 --first-look --out work/look
```

`01-open.png` 16 slot-middles, first 6 s (first third if <18 s): name product/promise/audience at phone size, in writing, before `01-rest.png` (25 slots). `times.json` zero-based; holds repeat; unannotated but original. Stills miss words/transfers — confirm at full speed.

## Read every other frame

Presentation-order stream; NumPy/FFmpeg/ffprobe; fresh folder, private sheets.

```sh
python <S>/study.py sample.mp4 --every 2 --out work/survey
python <S>/study.py montage.mp4 --every 2 --panel all --out work/four
python <S>/study.py montage.mp4 --every 1 --panel br --span 70 103 --out work/corner
python <S>/study.py sample.mp4 --every 1 --span 135 145 --ink dark --region .42 .44 .64 .55 --out work/word
```

Left→right/top→bottom; zero-based frames, elapsed s; note first readable/last quiet/first interruption. `--span` half-open; `--every 1` native (≤160→448 px, survey 192). `--panel all|tl|tr|bl|br`. `-check-` candidates only. `sequence.json` motion mean abs. change (first 0). Word: fractional `--region`+margin, `--ink dark|light`; bounds right/bottom-exclusive, center/size whole-view %, `box` null empty, `touches_region` clipping; luma-128 catches similar brightness — verify silhouettes.

## Compare two moments

One event per cut, zero on both clocks.

```sh
python <S>/study.py wide.mp4 narrow.mp4 --pair 75 118 --before .45 --after .75 --out work/entrance
```

Zero-based, fresh folder, same file twice OK, `--sound` private excerpts, `--views br full` panel/full mix. Arrows step, **0** origin; muted, then one soundtrack. **D**+drag reading areas, **D** outside, **D** clear. One movement, ≤6 s. Graph/tiles/audio: [tools-study.md](tools-study.md#compare-two-moments). Copy no reference art.

## Measure a motion reference

[study.py](../scripts/study.py) ≤352 px, one-packet movies; `opencv-python-headless` for tracking (absent: unavailable marked, `--tracking on` requires). Fresh output.

```text
python <S>/study.py reference.mp4 launch.mp4 --out work/movement.json
python <S>/review.py launch.mp4 --web --fps 60 --seconds 45 --edit edit.json --launch --html --out work/launch-review
```

`changes` ≤8, ≥0.6 s apart, ≥22-level pixel change; tenth-second sampling misses transitions — step joins. `scale_runs`/`nearby_reversals`/`tracked_fraction` nominate only. `final_image` uniform-field union estimate (blind to grain/text/compression); `quiet_tail_seconds` last >0.1% change, drift excepted — confirm mark centered to last frame. **Reads** loops intervals; `read_until` first outside frame, total for end hold, after `readable`. Example: [tools-study.md](tools-study.md#measure-a-motion-reference).

## Detail Files

- `~/workspace/custom-skills/cinetic-studio/references/tools-sound.md` — licensing, audition/rhythm, pressure/flex, listen.py guide/cues/keys/meters; open with `muse.read` before sound selection, timing or listening comparison.
- `~/workspace/custom-skills/cinetic-studio/references/tools-camera-type.md` — camera/handoff, silhouette, lettering, sample-count, raster-pass code; open with `muse.read` before camera/spacing/type work.
- `~/workspace/custom-skills/cinetic-studio/references/tools-render-review.md` — cache, Cue/contact/sync/stereo, color, plan/edit JSON, rehearsal/review detail; open with `muse.read` before rendering, mixing or reviewing.
- `~/workspace/custom-skills/cinetic-studio/references/tools-motion.md` — motion.py examples; open with `muse.read` before transitions.
- `~/workspace/custom-skills/cinetic-studio/references/tools-study.md` — full study.py workflows; open with `muse.read` before reference study.
