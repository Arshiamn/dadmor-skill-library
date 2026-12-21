# Study tools in full

study.py opening test, frame sheets, pair comparison and motion measurement. Core commands are in [tools.md](tools.md).

Run commands in the film project; substitute the absolute path to this skill's `scripts` directory for `<S>` and quote paths with spaces.

## Test the opening without a title or a soundtrack

Ask what a viewer can tell from the pictures alone. For a first impression, withhold the brief and even the filename. The [study utility](../scripts/study.py) needs Python 3.10+, NumPy and FFmpeg including ffprobe. Use local films with one timestamped packet per picture.

```sh
python <S>/study.py launch.mp4 alternate.mp4 --first-look --out work/look
```

Start with `01-open.png`. Its sixteen pictures divide the first six seconds into equal slots and show the middle of each. For films under 18 seconds the opening takes the first third. At the size of a phone, can you name the product, its promise and who might care? Write that answer down before looking at `01-rest.png`. The second grid samples the remainder in 25 slots. Does the example reinforce the promise? How does it end? Compare another film in the same order. Look for an advertising line that only makes sense if you have already seen the brief.

The numbers follow input order. `times.json` lists the zero-based frames and actual presentation times in each grid. Long holds can repeat. The grids add no filenames or annotations to the pictures. They still show the original footage. Keep them private. Sparse stills can miss a critical word or a smooth transfer. Check any concern in continuous playback at full speed before changing the edit.

## Read every other frame

Use this for a detailed motion study of a supplied film or an export of your own. The input is an existing local movie. The utility streams pictures in presentation order. It needs NumPy, FFmpeg and ffprobe. Use a fresh folder each time. **Keep the sheets private.** They include source artwork.

```sh
python <S>/study.py sample.mp4 --every 2 --out work/survey
python <S>/study.py montage.mp4 --every 2 --panel all --out work/four
python <S>/study.py montage.mp4 --every 1 --panel br --span 70 103 --out work/corner
python <S>/study.py sample.mp4 --every 1 --span 135 145 --ink dark --region .42 .44 .64 .55 --out work/word
```

Start from an overview or a normal-speed viewing. Choose the most useful second and ask what a viewer has already seen in the preceding one. Read a sheet left to right, then top to bottom. The number under each frame is its zero-based position in the original. The reading on the right is elapsed time in seconds. Make a note of each line's first readable frame, last quiet frame and first interruption. Follow the subject through the same interval. If the words hardly move, pay attention to the space around them.

- `--every 2` shows frame zero and every second picture. `--span 70 103` starts at frame 70 and stops just before 103. `--every 1` gives every native presentation. Use it through the transfer itself. With a span of at most 160 pictures the long side can reach 448 pixels. The wider survey uses up to 192. Consecutive frames can be identical. Always compare elapsed time when the two films run at different rates.
- `--panel all` treats equal quarters independently. You can also choose `tl`, `tr`, `bl` or `br` for top left, top right, bottom left or bottom right. Each panel keeps the original frame numbers and clock. Check where each clip actually loops.
- `-check-` sheets add the last frame if needed and possible one-frame changes that fell between samples. These are candidates where two adjacent image differences are large and the pictures on either side are more alike. A tiny change in one corner or a fast moving edge can escape the test. Always inspect the actual joins.
- `sequence.json` lists the sheets and positions for each input in order. Within each view, `frames` and `extra` give the source numbers in the regular and check sheets. `motion` gives the mean absolute change across the three preview channels since the previous native picture. Times and motion both start at the requested first frame. The first difference is zero. A sequence of cuts, a camera move and an exposure change can produce similar readings.

To measure a **single isolated word**, choose a short interval. Give `--region` as fractional left, top, right and bottom edges relative to the chosen view. Give the letters a little room on every side. Use `--ink dark` for dark type on a light field or `--ink light` for the reverse. This uses up to 448 pixels on the long side and measures every position in the interval, even when only some are printed. Inspect `ink` in `sequence.json`. Its first row corresponds to `first`. The bounding edges are preview pixels, with right and bottom exclusive. The center and size are percentages of the **whole view**. `box` is null for an empty selection. Check any `touches_region` result for clipping.

The estimate uses a luma threshold at 128 out of 255. It includes anything else of similar brightness in the selected area. A colored edge, soft focus, an added descender or another word can shift the measured center. Verify the silhouettes on the sheet. Use an actual glyph edge to judge baseline drift. For example, if the x center goes from about 52.6 to 51.3 to 50.7 percent over three pictures and height barely changes, try one full-size group with a short horizontal settle. Check the surrounding motion before committing to that interpretation.

## Compare two moments

Pick one visible event in each cut. When does a letter first clear the incoming picture? When does the tip meet the paper? Put that event at zero on both clocks. You can compare two experiments on the same brief, two passages in one film, or your proof against an admired transition.

```sh
python <S>/study.py wide.mp4 narrow.mp4 --pair 75 118 --before .45 --after .75 --out work/entrance
```

Here frame 75 in `wide.mp4` and frame 118 in `narrow.mp4` are aligned. Both are zero-based. Use a new folder for each run. You can pass the same file twice. Supply `--sound` to include private stereo excerpts from the first audio track, when present. Source files stay in place. The command creates local copies of selected pictures and optionally sound, so keep its output out of source control and published work.

For a four-up reel, add `--views br full` to take the bottom right example from the first film and the full image from the second. Use `tl`, `tr`, `bl`, `br` or `full` on either side. Each side keeps its source frame numbers. Audio still belongs to the whole reel.

Open `work/entrance/index.html` and use the arrows. Press **0** to return to the shared instant. Try muted, then with one soundtrack at a time. Look for an anticipation that begins late, a change of direction during the cut, a premature wobble or a reaction that stops too early. If both shots work on their own, try changing their order. A good transition can depend on what the audience has already learned.

**Compare the words to their surroundings.** Press **D** and drag over each image to mark two independent reading areas. Include the space the words need throughout the gesture. The graphs now show the share of pixels that changed inside each box. Press **D** again to compare what changed *around* them. A third press restores the unmarked images. Watch the scale at the right of the legend. Soon after an entrance, the line can stay almost still while the frame around it changes rapidly. Step through the source frames to identify what you could actually read.

For example, one edit lets the noun move before the illustration arrives. A later cut keeps the word still and moves the image through it. Align on the first frame where you can identify the subject. Step back to see what prepared your eye. Count the milliseconds for each letter to clear the picture. Choose a version based on legibility and the intended surprise. Copy none of the reference artwork.

- The timeline covers the overlap of both excerpts. It steps whenever either file presents a new picture. A slower or variable-rate source can hold while the other advances. Events within two microseconds can share a step when both pictures are retained. The PNG sheets show the pairs in reading order. An amber border marks the origin. `pair.json` records relative times, frame numbers, sheet positions and measurements.
- The graph and optional dot use adjacent native presentations, reduced to at most 544 pixels on the long side. Longer passages use smaller images to bound memory. The two rows of the graph share one scale. A pixel counts when any 8-bit channel changes by at least 22 levels. The dot shows the center of the changed pixels. A dissolve or two opposing motions can put it far from the subject. Check the actual moving edge in the original file.
- The boxes snap to a six-pixel grid at preview size. Each percentage uses the actual pixel count in its region, including partial cells on an edge. A box in a fixed position will also count a change of background. These values do not identify letters or measure their speed. In `pair.json` each source track has a `tiles` map by frame number. Decode a value from base64 as one unsigned byte per cell in row-major order. Missing entries mean no measured change. A held step adds none.
- The audio reading is the peak for each interval, including times when the image holds. Looping is a listening aid. A browser can skip pictures, and the track can lag behind the screen. Use [the review workflow](tools.md#review-a-delivered-file) for sound measurements and full-size details.
- Limit the comparison to one movement. The utility accepts up to six seconds and can ask for a smaller window to limit memory. It needs FFmpeg, ffprobe and NumPy. Optical tracking is optional for general study and unused here.

## Measure a motion reference

The optional [study utility](../scripts/study.py) streams frames at a maximum of 352 pixels on the long side. It reads presentation timestamps from local movies with one packet per picture. Provide Python 3.10+, NumPy and FFmpeg including ffprobe. For optical tracking also install `opencv-python-headless` in the project environment. When absent, automatic mode skips tracking and marks the result as unavailable. `--tracking on` requires it. Use a new path for the output.

```text
python <S>/study.py reference.mp4 launch.mp4 --out work/movement.json
python <S>/review.py launch.mp4 --web --fps 60 --seconds 45 --edit edit.json --launch --html --out work/launch-review
```

- `changes` lists up to eight high-change frames at least 0.6 seconds apart. Inspect nearby frames with `--frame`. Measurements every tenth of a second compare to the closest available picture. A pixel counts when any decoded channel changes by at least 22 levels. The short interval can miss a whole transition. Step through selected joins at source cadence.
- `scale_runs` lists several consecutive tenth-second intervals where a broad set of tracked points grows or shrinks in one direction. Each interval must show a change above 1.4 percent with a cumulative log-scale magnitude of at least 0.073. `nearby_reversals` lists opposite directions within 1.5 seconds, including changes on different sides of a cut. A moving object may trigger this. Textureless backgrounds or a sharp cut can defeat point tracking. `tracked_fraction` shows how often a fit was available. Treat every candidate as an invitation to look.
- `final_image` estimates the visible union on a uniform field. Offsets are percentages of full width and height, positive to the right and down. This estimate cannot recognize brand artwork or account for grain, text, compression and optical alignment. `quiet_tail_seconds` measures from the last adjacent change covering more than 0.1 percent of preview pixels. Confirm the full-size mark stays centered through the last frame. A gentle drift can fall below the threshold.
- With `--launch --edit`, optional string fields `carry` and `motion` describe the visible connection and the dominant movement. Set `readable` to the absolute frame where a new detail first becomes clear within that beat. The Edit tab displays these notes and review questions for repeated pushes and pulls (`push`, `pull` or `zoom`), an unclear connection, a short read or the last mark. Review the images. These are observations you supply.
- In the **Reads** tab, choose a row and enable Loop to test just the interval where you can read the words or recognize the result. The green line shows the stated interval. Slow down to verify both edges, then check the time at full speed. By default it ends at the next beat. If the words become hard to read early or stay clear through the next action, supply `read_until`, the first frame outside that clear interval. For a hold to the end use the total frame count. It must come after `readable`. Separate intervals may overlap. The **Edit** tab still loops the underlying action.

A compact example at 60 fps follows. Extend the map to the actual edit. Only use `readable` when the material has a clear point of arrival.

```json
[
  {"frame":0,"kind":"result","label":"A print comes off the press","motion":"feed"},
  {"frame":52,"kind":"copy","label":"Words make room","carry":"the printed image","motion":"reflow","readable":69,"read_until":123},
  {"frame":90,"kind":"effect","label":"The print takes the middle position","motion":"exchange","carry":"upper edge of the print"},
  {"frame":128,"kind":"action","label":"Adjust the crease","motion":"fold","feature":"Score"},
  {"frame":194,"kind":"brand","label":"The crease lands inside the mark","readable":224}
]
```

In this example, the picture moves in at frame 90. Both words are already clear at frame 69. The picture only covers them at frame 123. Check frames 69 through 122 as one 0.90 s interval, including the 33 frames when both actions share the stage. If the picture breaks the reading order earlier, move `read_until` back to the first interruption.
