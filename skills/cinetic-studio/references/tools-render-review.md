# Render, mix and review tools in full

Rendering and cache recovery, cue/contact/stereo mixing, color proof, script rehearsal, edit map and delivered-file review flags. Core commands are in [tools.md](tools.md).

Run commands in the film project; substitute the absolute path to this skill's `scripts` directory for `<S>` and quote paths with spaces.

## Render and mix

Build a custom `scene(t, frame)` that returns an RGB NumPy array of shape (1080, 1920, 3) and dtype uint8. Render positions at t in seconds. Use frame for stepped data, one-frame impacts, signs and shot choice. For example, `frame >= press_frame` stays constant across every exposure sample. Raster renditions should have proper alpha handling and anti-aliased edges. Keep text sharp on holds.

```python
# Preview a short section. Stop is exclusive and all times remain absolute.
st.render(scene, "contact.mp4", 40, start=330, stop=400, samples=3)
# Schedule more samples on demanding camera moves.
st.render(scene, "picture.mp4", 40, fps=60, cuts=[360, 1590],
          samples=lambda t: 5 if 5.2 < t < 6.7 else 2, threads=4,
          cache="work/parts", chunk=240,
          inputs=[__file__, "fonts/Regular.ttf"], revision="take 1")

hit = st.Cue("audio/latch.wav", 360, 96, 0, .24, -12, "latch", pan=.12)
print(hit.contact())  # Check the sound that will actually play.
st.finish("picture.mp4", "launch.mp4", 40, 60,
          bed=("audio/score.mp3", .08), cues=[hit],
          ducks=[(360, .16, .08, 5)], log="cues.json")
```

This small example demonstrates the calls. Author the score and place the rest of the effects around your film. Use unique names for revisions. `st.expose(scene, frame_number, samples=4)` returns one still. `linear=True` averages the exposure in linear light for bright reflections. `check(frame)` can enforce a memory or interruption policy once per second of footage. Budget a real test before committing. For complex lighting, use the same shutter logic in the project’s GPU renderer.

**Recover expensive shots.** The second call assumes you run the scene from a Python file. List all scene code, data, fonts, textures and shaders under `inputs`. Change `revision` for changes outside those files, such as a seed or imported package update. Use deterministic functions of time, including the sample count. Each 240-frame part takes four seconds on screen at 60 fps. Run the same command after interruption. Intact parts are reused by SHA-256, new parts are encoded individually and the final assembly copies their packets and checks the presentation and decoding timestamps of every packet. A completed destination is protected. Allow room for the parts and assembled picture. Omit `cache`, `chunk`, `inputs` and `revision` together for one continuous encode. Inspect grain and quality on either side of joins, where the encoder restarts.

A `Cue` uses file, zero-based destination frame, **absolute source hit in milliseconds**, trim start and length in seconds, peak dBFS and descriptive action. Optional pan ranges from −1 to 1. `speed` changes pitch and duration together. `reverse=True` reflects the alignment within the trim. `tail` is the release fade in seconds. A duck is a tuple of action frame, lead seconds, recovery seconds and attenuation in dB. Use the same event frame for the picture and the sound.

**Inspect the click.** A take can line up perfectly with the edit while its snap lands a frame late. For example, a release marked at 3 ms can have its main pulse at 26 ms. Check both marks. In `hit.contact()`, `rise_ms` is the first sample within 20 dB of the local peak and `peak_ms` is the largest absolute sample across the two channels. Both are relative to the selected picture contact, in playback order. Positive values are late. `source_ms` locates that peak in the untrimmed source.

For a crisp isolated switch, audition `hit.at_peak()` against the original. It returns a new cue for the mix and the final check. The default window extends 20 ms before and 35 ms after the mark. If the result says `multiple`, narrow it with `before_ms` and `after_ms` to isolate the intended stroke. Widen it for `edge`. Choose by ear for rolls, wood, breaths and swells. Leave room for pre-travel when the key is visibly moving down before it stops. If you add your own filters, use `st.contact(dry, hit_s)` on the edited 48 kHz mono or stereo effect with the mark in playback seconds. Check against the final picture again.

For a score edit, pass a stereo 48 kHz array as the bed. `st.music_cut(file, [(0, first_source_time), (cut_frame, new_source_time)], seconds=40, fps=60)` aligns each source instant to the named destination frame, using an overlap before the new beat. Choose compatible phrases and leave room for the original ending. `st.mix_audio(seconds, fps, bed, cues, ducks)` returns a premix for inspection. `st.finish` measures the premix, performs a second loudness pass and muxes stereo AAC with unchanged picture. Measure again after encoding.

When the master and the effects are yours, compare known recordings against the encoded result. Use the same `Cue` objects as the mix. Keep the original cue sheet.

```python
import json
from pathlib import Path
found = st.sync_cues("launch.mp4", [hit], fps=60)
Path("matches.json").write_text(json.dumps(found, indent=2), encoding="utf8")
```

Pass `matches.json` to `review.py --cues` for the extra timing evidence. The test looks within 85 ms of contact. The delay of a strong match is positive when the take arrives late. Verify both streams start together. For a custom mix, `st.find_hit(program, take, target_s, hit_s)` accepts floating-point stereo samples at 48 kHz and times in seconds. Use the edited take after speed, reversal and filtering. A repeated loop, quiet tail, heavy processing or competing sound can produce weak, ambiguous or incorrect matches. Listen before shifting anything.

### Follow the picture in stereo

For a distinct source moving across the frame, track one physical point or the visible center of a group. Use the final screen projection after the layout and camera moves. Keep separate paths and sounds for two groups moving apart. Leave the score and any unrelated ambience in their own stereo field.

```python
import stage as st

# Absolute picture frame and x in a 1920-pixel composition.
positions = [(350, 958), (355.5, 800), (360, 568), (365, 522)]
dry = st.Cue("audio/latch.wav", 360, 96, 0, .24, -12, "Selection lands")
moving = dry.follow(positions, width=1920, reach=.6)
sound, contact_seconds = moving.sound(fps=60)
```

`follow` returns a copy. The path replaces fixed pan. `reach` sets the strongest balance at either edge, from 0 to 1. Offscreen positions stop at the edge. Frames must strictly increase. The balance interpolates between the supplied positions and holds the first and last outside that interval. Sample fast turns at subframes. Keep each trajectory inside its own continuous shot.

`mix_audio`, `finish` and `sync_cues` use the project rate. Pass that same `fps` to `sound`, `contact` and `at_peak` for isolated checks. The curve follows the edited contact, including a reverse, a rate change or a take trimmed at the start of the film. On a centered mono take the sum of channel powers stays constant. A stereo recording retains its existing left and right content. For a wide recording listen before moving it further. Compare the result in mono and at low volume.

## Check color on a short proof

Use a few representative frames and the **same pipeline** as the final movie, including its muxer. Compare a dark neutral, a pale background and the brightest brand color to your source. On a limited Rec.709 H.264 export with one video track, run

```text
python <S>/review.py proof.mp4 --color-only
```

This reads the stream and tries to separate the MP4 color box from the first AVC header. It writes no files. The expected primaries, transfer and matrix codes are all 1, with a full-range flag of 0. In particular, two unspecified codes (2, 2, 1) can hide behind a correct merged stream report. Check any partial results yourself. FFmpeg builds without `trace_headers` or individual box traces may expose only the combined tags. The full `--web` review makes the same comparison on the final export.

For full-range RGB pixels already prepared for Rec.709 display, the stage uses this FFmpeg output filter. It converts the pixels first, then marks the frames leaving the filter. Carry the same values through the encoder and inspect the muxed file.

```text
-vf "scale=in_range=full:out_color_matrix=bt709:out_range=tv,format=yuv420p,setsar=1,setparams=range=tv:color_primaries=bt709:color_trc=bt709:colorspace=bt709" -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv
```

Convert linear light, HDR, wide gamut or footage in another transfer function appropriately upstream. Tagging alone leaves the underlying values untouched. If a probe disagrees, check how the pixels were made before deciding whether a remux is sufficient.

## Review a delivered file

### Read the script on its own

A launch can pass a technical review while the viewer still has no idea what the product does. Before rendering, separate the actual advertising language from the editor’s descriptions and UI labels. Add `line` to any beat that introduces a visible editorial phrase, including a product demonstration or an effect. Use the actual words. Add a short optional `role` such as “promise”, “exception” or “proof”. Keep `label` as the editor's description. Set `readable` to the first legible frame for that phrase. Set `read_until` to the first frame where that read no longer holds, even if it continues into the next action. Use the actual position of the final change, not the end of the animation curve.

A short plan at 60 fps could look like this.

```json
[
  {"frame":0,"kind":"copy","label":"A selection expands","line":"Keep the last take","role":"promise","readable":40,"read_until":142,"carry":"the highlighted take"},
  {"frame":99,"kind":"action","label":"The edit closes the earlier gap","feature":"Trim","readable":122},
  {"frame":145,"kind":"effect","label":"Two waveforms meet","line":"Even the breath","role":"detail","readable":163,"read_until":236,"carry":"the quiet waveform"},
  {"frame":240,"kind":"brand","label":"The mark locks","readable":261}
]
```

```sh
python <S>/review.py --plan edit.json --seconds 6 --fps 60
```

Use the actual duration of the planned movie. This prints JSON without requiring a movie, an encoder or a network. In the `script` section, read only the lines in sequence. Check how early the purpose becomes clear. Look at the gaps. Which are useful demonstrations? Which are miniature stories about the example? Overlapping intervals count once in `clear_frames`. A dense phrase can generate a timing question based on space-separated words. It cannot determine reading difficulty in every language. No score here can establish quality.

### Play the words before there is a movie

Rehearse with the map alone by adding `--html --out work/rehearsal`. Open the resulting `index.html` in a modern browser. Space plays or pauses on the main view. The arrows step a frame and Shift with an arrow steps a second. Choose a line to jump to its first clear frame. The repeat control isolates that read. Overlaps appear together. Empty intervals stay empty during playback. Green spans mark the union of clear intervals. The right edge of a line in the list shows its time in view. Drag the timeline to pause at a specific frame. Select the time display to keep that exact position in the address. For example, `index.html#film-2@87` opens the second script at frame 87. The link needs the same rehearsal file. A local score must be selected again after reopening.

For several ideas on a common timeline, repeat `--plan` and optionally supply one `--name` per map. Compare the same moment in each treatment by choosing the film name under **Compare timing**. Click a colored strip to try a different position. Shared lines of at least three tokens are listed for comparison. Case and punctuation are ignored. Read the opening of each film as well. A change of nouns can conceal the same script.

```sh
python <S>/review.py --plan a.json --name "Take one" --plan b.json --name "Take two" --fps 60 --seconds 45 --html --out work/read
```

**Add audio** auditions a local track against the words. It plays from zero and stops at the shorter ending. Choose a file for each film. The file stays local and is forgotten when the page closes. Rehearsal type is neutral and fitted to the screen. Check real clarity and contrast in the exported picture. Keep the output directory dedicated to this comparison.

For a real export, run the usual movie review with `--launch --edit edit.json --html`. The **Script** tab lets you isolate each marked phrase and loop its exact clear interval. **Words only** hides the picture and rehearses just those phrases at their actual times in neutral type. Turn it off to test the true font, occlusion and contrast. The script always describes cut A. In **Script**, select a line and open **Frames**. Each row of `words-*.png` shows the preceding frame, first clear frame, midpoint, last clear frame and following frame, in that order. At either end of the movie the nearest picture repeats. Select a cell to see the actual picture in cut A. Check each whole line, especially when an incoming word crosses the previous one. If a column is already blurred or a descender is still hidden, correct the interval or the motion. These sheets use the intervals you supplied. They do not recognize words or judge legibility. The **Reads** tab also includes marked nonverbal actions and results.

**Optional edit map.** Write `edit.json` as an array of the changes a viewer should notice. Add `--edit edit.json` to the review command below. This lets the editor compare a plan directly with images sampled from the actual MP4. Here is a compact example for a short demonstration. Use the real frames of your cut.

```json
[
  {"frame": 0, "kind": "product", "label": "Recognize the session", "sample": 12},
  {"frame": 48, "kind": "action", "label": "Select the second take", "feature": "Takes"},
  {"frame": 112, "kind": "result", "label": "A shorter attack", "sample": 134},
  {"frame": 154, "kind": "action", "label": "Line up the new attack", "feature": "Snap"},
  {"frame": 207, "kind": "result", "label": "Play both tracks together"}
]
```

Begin at zero. Use increasing integer frame numbers. A beat ends just before the next, with the last beat extending to the end of the file. `sample` is an optional absolute frame in that interval. Otherwise the proof shows its middle. The editor assigns a `kind` from `product`, `action`, `result`, `context`, `effect`, `copy` or `brand`. Use `effect` when the demonstration disappears into the effect. A legible working control with a subtle light response still counts as an action. Use `feature` for a recognizable capability whenever useful. Spelling matters. The review counts the first three kinds together and lists stretches away from them. It does not recognize objects or decide which shots work.

With `--html` the **Edit** tab jumps to each beat and loops the chosen interval when loop mode is enabled. **Frames** opens the corresponding sheet, with up to 24 samples per PNG. Check whether each label really describes the image. Change a misplaced sample or fix the shot. Compare `edit-01.png` against `overview.png`. A plan showing only the best frames can hide a long stretch away from the product.


```text
python <S>/review.py launch.mp4 --fps 60 --size 1920x1080 --seconds 40 --max-peak -1 --web --auto --html --cues cues.json --frame 1590 --detail 360 960 540 --width 256 --out proof
```

- Open `proof/index.html` locally. Click a change or cue, step with arrows, zoom, loop or play at quarter speed. The player references the movie by path. Keep their relative locations intact. Browsers can seek imprecisely. Use the exact decoded strips for sign-off.
- **Compare cut** opens a second local movie of the same running time. A is the reviewed export and B is the alternate. The alternate stays in this tab. Choose A or B with the buttons or the letter keys. On pause, compare at the same time. During playback with Loop on, switching replays the loop from its start. Each version plays its own audio. Use the same mix and level for a picture test. Compare with sound muted too. All graphs, timings, frame numbers, edit notes and decoded sheets refer to A. Match the cadence of the two exports to check individual poses. Remove B with × or close the tab.
- `Frames` opens the overview or a sheet at the current position. Pick a sheet and click a tile to jump. With `--detail FRAME X Y`, the native sheet centers a fixed crop on pixel X,Y, clamped to the image boundary. Use `--width` for its width. The scanline PNG stacks the full original row Y over time, six display rows per frame. The first is the earliest. Request several points in one run to share a decoding pass.
- `overview.png` samples the edit across its duration. Each `strip-*.png` shows neighboring frames in reading order. An amber border marks the requested frame. `--radius 12` gives up to 25 pictures per strip. `--at` accepts seconds. A high-resolution single frame can be extracted via FFmpeg with a `select` filter.
- `report.json` lists the exact indices, detected anomalies and technical errors. `delta.csv` pairs visual change and luma with the mono audio peak per frame. For stereo this is the peak of (left + right) / 2 at the file’s sample rate. Opposite channels can cancel. The loudness and true peak readings use the original channels. `--cues` accepts a JSON array or CSV with columns `frame,action`. Contact offsets compare nearby **mix** peaks and whole-frame change. Neither identifies a particular sound. Check the isolated take. Optionally add `evidence,delay_ms,correlation` from source matching. Use `match` with both measurements or `weak` or `ambiguous` with unavailable measurements left blank.
- `--web` optionally checks the specific delivery preset of progressive H.264, yuv420p, limited Rec.709, square pixels, constant cadence and 48 kHz stereo AAC with matching starts. Omit it for other specifications. For RGB delivery to this preset, use an explicit conversion and signal the resulting matrix, range, transfer and primaries. See [the short color check](tools.md#check-color-on-a-short-proof).
- `--minimum 40` tests a lower bound. `--strict-cadence` rejects sustained repeat patterns during clear movement, including common 24, 25, 30 and 50 fps conversions to 60. Very slow movement, blends or a moving overlay can hide duplicates. Review intentional stop motion visually. `--silent` allows an intentional silent cut. `--auto` keeps your chosen strips and looks outside them for additional events. Inspect other listed events explicitly.
- Review suggestions are distinct from technical failures. A low-motion wordmark is expected. An editor needs to decide whether a flash was an intentional cut, a moving object or a corrupt frame. Recheck the whole final mux after any repair.
