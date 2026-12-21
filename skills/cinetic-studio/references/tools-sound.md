# Sound tools in full

Finding a score and take, driving motion from a recording, and listening against one picture. Core commands are in [tools.md](tools.md); open this for flags, licensing specifics, audition/listen parameters and cue format.

Run commands in the film project; substitute the absolute path to this skill's `scripts` directory for `<S>` and quote paths with spaces.

## Find a score and the right take

Start with cleared files in the project or an original recording. For a new brief, `suggest` searches [70 music selections by 18 artists or ensembles and 57 sound sources](catalog.json) offline. Each result includes an editing idea and public source page. Listen to at least two musically different contenders over the same moving shot. Compare their rests, the character of the attacks and the strength of the ending. Confirm the individual recording’s current terms and keep the original file and permission record in the working project.

To compare two to eight local recordings, call `st.audition([("audio/a.wav", 9.5), ("audio/b.wav", 24.0)], "work/compare.wav", seconds=8)` with `stage` imported as `st` (see [tools-camera-type.md](tools-camera-type.md#keep-the-camera-and-event-in-agreement)). Each pair is a source and start time in seconds. Choose starts so that the main accent falls on the same frame of the proof. The private 48 kHz stereo WAV contains equal-length excerpts separated by half a second. Each excerpt gets a constant gain, short edge fades and the same loudness target. The target drops for all excerpts when one needs extra peak headroom. The returned list includes `at_s` for the start of each excerpt, measured levels and gains. Check playback yourself. Remove the comparison from any shared package.

Use `--match` to require all search terms. Use `--prefer` for a space-separated set of desired tags. A candidate that fits more of those tags rises in the list. With `--shortlist` the best match leads, then tag fit, different artists and different instrumentation all matter. Audition the actual recordings against the same few seconds of motion at equal perceived level.

For a series, use `--used` once per local UTF-8 credit sheet or sound library. It skips source pages linked in that file and never follows a link. This helps a second agent avoid reusing a recording that appeared under a different cue name. A shared album or genre page can exclude several tracks. A mirrored page, a different URL or a credit without a source link can miss one. Use `--avoid` once per additional title or artist, spelling the full name. Verify the final selections and their credits side by side.

Some [Loyalty Freak Music](https://loyaltyfreakmusic.com/) entries link to albums. Find the named track and confirm the license supplied with that release. For [BigSoundBank](https://bigsoundbank.com/licenses.html) use the recording page’s author credit. A collection can include work by several recordists.

The examples use local filenames. Replace them, the credits and the measured times with your recordings. For a CC BY track include the track title, artist, original link and license link and describe the edit.

```text
python <S>/sound.py suggest music --prefer "live chamber expressive counterpoint" --shortlist 4
python <S>/sound.py suggest music --prefer "harp winds cinematic" --shortlist 4
python <S>/sound.py suggest fx --prefer "bristle grain wet" --shortlist 3
python <S>/sound.py suggest music --match "synth pulse"
python <S>/sound.py suggest music --avoid "Origami" --avoid "Cold Funk" --shortlist 4
python <S>/sound.py suggest music --match "breakbeat" --shortlist 2
python <S>/sound.py suggest music --prefer "plucked mechanical" --used earlier/credits.md --shortlist 3
python <S>/sound.py suggest fx --prefer "air bird fabric" --shortlist 3
python <S>/sound.py suggest music --match "guitar brass"
python <S>/sound.py suggest music "So Good"
python <S>/sound.py suggest fx --match paper
python <S>/sound.py suggest fx --match mechanical --shortlist 3
python <S>/rhythm.py audio/score.mp3 --bpm 117 --out score
python <S>/rhythm.py audio/latch.wav --fx --frame 360
python <S>/sound.py add music theme --file audio/score.mp3 --credit "Track and artist" --terms "License and link" --source "https://example.org/track" --bpm 117 --zero .08 --tags "pulse"
python <S>/sound.py add fx latch --file audio/latch.wav --credit "Recording and creator" --terms "Recorded for this film" --hit 96 --tags "metal click"
python <S>/sound.py list fx --match click
python <S>/sound.py grid music theme --fps 60 --start .08 --seconds 40
python <S>/sound.py grid fx latch --frame 360
python <S>/sound.py verify music
python <S>/sound.py credits music theme --edits "Excerpt edited to picture, faded and mixed with sound effects."
```

The local index at `audio/library.json` keeps existing entries intact. Omit the tempo and beat for free timing. `--zero` uses seconds and `--hit` uses milliseconds. Use `--library` to choose another project index. `credits` rechecks SHA-256 first and prints only your public credit, optional source page, terms and edits. Keep private details and signed URLs out of those fields. Include just the takes in the cut. For [Scott Buckley](https://www.scottbuckley.com.au/library/using-this-music/) and [Kevin MacLeod](https://incompetech.com/music/royalty-free/licenses/) use the applicable credit form with a source and license link and describe changes in the public video description. Confirm the rights again for each destination.

Use `rhythm.py` on any decodable local excerpt. The optional `--start` is the in-point in **source seconds**. Use `--seconds` to limit the analyzed duration. `--zero` marks a confirmed beat in source seconds even when analyzing a later excerpt. Omit `--bpm` for several tempo candidates. `map.svg` and `timing.csv` separate the timing of the source from edit time, frames, nearby attack offsets, level and relative bass. Compare actual musical phrases against the grid. A strong competing phase often means an offbeat. Count half-time and double-time possibilities. Do not force a free performance onto an inaccurate pulse.

For effects, the first audible attack of the chosen sound may differ from both silence at the head and the largest peak. A single gear recording can contain an initial tick around 11 ms and a stronger latch around 96 ms. Select the one that matches the picture. Keep the lead-in that makes the impact convincing. A negative placement means trim the corresponding head if the action is at the opening. Use `--start` and `--seconds` to isolate one of several actions. The reported times are candidates. A moving air effect often reads best at its body peak.

## Drive a small motion with a recording

Use [a single load and a damped response](type-and-vfx.md#let-a-sound-move-one-part) for secondary motion. Start with a stem. `rhythm.decode(path, rate=48000, stereo=True)` keeps both channels on stereo or one on mono. `rhythm.pressure(samples, (low_hz, high_hz))` takes 48 kHz float PCM, averages channel powers after the transform, then maps the band's RMS from `floor_db` to `top_db` (default −50 to −20 dBFS) onto 0–1. Choose thresholds by ear and by inspecting the loudest and quietest intended events. This measures a band of the recording, not calibrated sound pressure in a room.

Set `start` to the edit time of the first sample. Times passed to `.at(seconds)` may be single shutter times or arrays in any order. A trailing Hann window (`window_ms=30`) adds about half its width in delay. A longer window separates nearby tones better. Leave several frequency bins in the band, each spaced 1000 / window_ms Hz. The attack and release time constants are `attack_ms=4` and `release_ms=55`. Use the actual onset for the primary contact. This later response models the material moving after the strike.

`.flex(hz=6.5, damping=.62)` returns a sampler in the same time units. It solves a driven linear oscillator for the piecewise linear load at 400 samples per second. Damping below 1 lets it ring. At 1 it returns critically damped. The output is signed and can overshoot. Keep natural frequencies comfortably below half the film rate and test the actual shutter. A time-stretched recording needs a new measurement.

## Listen against one picture

For a quick shortlist, try `st.audition` above. For complete mixes use `listen.py` with NumPy and FFmpeg including the `ebur128` filter. These are local files only. In each new output directory open `index.html` in a browser with support for the media. `guide.json` has the measurements and the recorded names.

```text
python <S>/listen.py master.mp4 --cues points.json --out work/guide
python <S>/listen.py master.mp4 --effects effects.wav --cues points.json --out work/foley
python <S>/listen.py mixes/piano.wav mixes/strings.wav --compare --picture cut.mp4 --cues points.json --out work/choices
python <S>/listen.py mixes/final.wav --compare --speaker --fps 60 --out work/translation
```

A guide links to the originals in place. Keep them on the same drive as the guide. It accepts one or more local films or recordings. To compare aligned takes use `--compare` and up to eight inputs with the same duration, edit and start. Add `--picture` for one local H.264 constant-rate cut beginning at zero. Its image replaces any pictures on the takes. Original media stays untouched. Private comparison copies hold the actual recordings and, if supplied, a copy of the picture. Keep those files out of a public release.

- To hear a sound in context, export a full-length stereo PCM effects stem from time zero with the same automation, processing and master gain as the complete mix. Preserve any sidechain response from the music. Check the stem sum against the original before encoding. With `--effects` supply one such file per H.264 film in the same order. The guide makes one private MP4 per stem, copying the picture and encoding the stem to AAC without a gain change. It checks duration to a frame. The waveform and meters follow the selected version. Loop the most important action and press **S** to switch between **Full mix** and **Effects only** at the same time. Keep these copies private.
- Prepare aligned 48 kHz WAV mixes for the strongest results. The tool supports mono and stereo from 0.4 to 300 seconds. It reads a movie’s frame rate, and uses `--fps` (default 60) for an audio timeline. A guide depends on native browser playback. In comparison mode the tool writes 48 kHz stereo WAV or, with picture, MP4 with AAC. Camera movement starts at the same frame on each take.
- Each comparison take gets one constant gain. The common loudness is adjusted down from `--target` (default −18 LUFS) if any take needs headroom. It measures the copies after encoding. Normalization is for audition only. Switch by ear, then use **Reveal recording** to see the name, original measured level and gain. The letters follow input order. Changing takes reopens media at the same timestamp and can pause briefly for decoding.
- `--speaker` adds a separately level-matched version for each take. The channels are averaged and filtered at 280 Hz and 6.4 kHz. Listen for lost pitches, phase cancellation, thin impacts, shrill attacks and competing midrange. This rough test cannot simulate the loudspeaker, room, codec or playback level of a particular phone. Check a device as well when available.
- Use `--cues` with the action list from an edit. A minimal list is `[{"frame": 149, "action": "First strike", "note": "Hear the room after the last tick.", "before": 1.2, "after": 2.4}]`. Zero-based frames, times in seconds. The note and lead-in and tail are optional. The lead-in defaults to 1.4 seconds, the tail to 2.4. Choose marks for the most important phrases. The list applies to every item, so keep frames within the shortest one.
- Pick a cue to hear its lead-in. **Loop cue** repeats the window. Space plays or pauses, brackets change takes, L loops, M mutes. Arrows move by seconds and comma or period step the paused picture. Use a frame or sample inspection tool for precision. Browser loops and seeks have scheduling error.
- The waveform shows compressed sample peaks, with relative spectral energy below 180 Hz in blue and above 2.5 kHz in warm tones. Open **Mix & controls** to read integrated loudness, true peak and the worst 100 ms drop on mono fold-down relative to average channel power, ignoring quiet regions. A wide recording can show a large drop. Listen at that time and check whether any important element disappears. Check the original before turning any part up.

With live music, locate the recording by performer, movement and source. For [Musopen’s compilation](https://archive.org/details/musopen-lossless-dvd) verify the particular file, including the movement and ensemble. The [Open Goldberg Variations](https://archive.org/details/OpenGoldbergVariations) are one specific recording. On [Freesound](https://freesound.org/) inspect the item’s own license and use permitted audio from that item. Some downloads require an account. Write down any edits even when credit is voluntary.
