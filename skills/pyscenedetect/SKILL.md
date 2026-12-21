# PySceneDetect — Find Cuts / Scene Changes in Video

Use to detect where the cuts are in a video (scene list with start/end times), split a video on its cuts, or grab a frame from each scene. Installed 2026-12-07 in the video venv.

## Where it lives

- Binary: `~/workspace/tools/video/.venv/bin/scenedetect` (version 0.7.4, verified `scenedetect version`)
- Source repo: `~/workspace/tools/video/PySceneDetect/`
- Needs system `ffmpeg` (already installed, 8.1.2) for `split-video`.

## Commands

```bash
# List scenes with start/end times (no files written)
~/workspace/tools/video/.venv/bin/scenedetect -i <video.mp4> detect-content list-scenes

# Split the video into one file per scene
~/workspace/tools/video/.venv/bin/scenedetect -i <video.mp4> detect-content split-video

# Save one frame image per scene
~/workspace/tools/video/.venv/bin/scenedetect -i <video.mp4> detect-content save-images

# Only detect, with a custom threshold (lower = more sensitive)
~/workspace/tools/video/.venv/bin/scenedetect -i <video.mp4> detect-content --threshold 20 list-scenes
```

## Verified 2026-12-07

Test: 4 s clip made of a 2 s violet frame + a 2 s green frame. `detect-content list-scenes` found exactly 2 scenes with the cut at 00:00:02.000.

## Limits

- Detects hard cuts and fades; it can miss soft dissolves and whip-pans (known limitation).
- `split-video` re-encodes by default; for a lossless split, split on the reported times with the ffmpeg-skill `cut.py` instead.
- It analyses decoded frames, so a long 4K file takes a while — use a proxy / lower-res copy for a first pass.
