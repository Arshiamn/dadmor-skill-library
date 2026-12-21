---
name: claude-motion-design
description: "Make motion-design videos in pure code: HTML + Playwright + ffmpeg. No After Effects, no Remotion licence. Every frame is computed from a seek(t) function, rendered frame by frame, blended for motion blur, and cut to the beat of the music. Use when the user wants a launch video, a branded Reel/short, or a remake of a reference video — all built and rendered in code. Based on the howseen-ai/claude-motion-design skill (MIT)."
---

# Claude Motion Design

A skill for making motion-design videos **in pure code**: HTML + Playwright + ffmpeg. No After Effects, no Remotion licence, no editing app. Every frame is computed from time, rendered frame by frame, blended for motion blur, and cut to the beat of the music. Every sound effect lands on its measured peak.

## Why code instead of an editor

- **Deterministic:** the whole film is one `seek(t)` function. Same input, same frames, every time. Fix one scene without touching the rest.
- **Free:** Chromium, ffmpeg, Python. No licence, no subscription.
- **Beat-synced by construction:** scenes sit on a beat map, the music drop aligns to the key visual moment, SFX are placed by peak.
- **Iterable by an AI:** "make the transitions faster", "change the music", "add a 3D cube on the drop" are just code changes.

## Install

```bash
# 1. Copy the skill into the agent's skills folder
mkdir -p ~/.claude/skills && cp -r skill/motion-design ~/.claude/skills/
# (source repo: https://github.com/howseen-ai/claude-motion-design)

# 2. Python deps
pip install playwright imageio-ffmpeg numpy pillow && python -m playwright install chromium
```

In this VM, Playwright + Chromium and ffmpeg are already present (the `ffmpeg-skill` exists), so step 2 is mostly a check, not a fresh install.

## Workflow

1. **Brief first:** a director's brief (named reference style, timed states, layer list, sound plan) + a sourced `facts.md` before any code. Illustrative data is labelled "Example data" on screen.
2. **Beat map:** find the real drop by band energy (never trust an auto beat grid); start the song so the drop hits the key frame.
3. **Stills first:** render 4 stills and get them approved before the full render.
4. **Full render:** Playwright screenshots (fonts ready, Web Animations paused, 2 rAF after each `seek`), a fast 540p `draft` before the master, N subframes per frame blended for motion blur (never across a hard cut).
5. **Pop scan + audio:** check for pops and one-frame flashes, loop-seam check; place each SFX by its measured peak; two-pass loudnorm to -14 LUFS.
6. **Mux:** `ffmpeg -i out/video.mp4 -i out/audio.wav -map 0:v -map 1:a -c:v libx264 -crf 16 -c:a aac -shortest out/final.mp4`

## Engine rules

- `seek(t)` only — no CSS transitions, no timers. Closed-form springs, a camera keyed in log space, shared-element handoffs, masked word-by-word text.
- Assets from free sources only (Mixkit music/SFX/video, Pexels, Unsplash, svgl logos, simple-icons).
- **Remake mode:** a frame-locked 1:1 remake of any launch video for your brand (extracts frames, detects cuts, writes a shot-by-shot spec, rebuilds it with your palette). Never reuse the reference's music, voice, or people photos.

## Limits

- This makes **videos**, not websites. It is the right tool for the dadmor Instagram Reel / launch video, not for the dadmor site itself.
- The repo was not cloned here. Install it from https://github.com/howseen-ai/claude-motion-design (copy `skill/motion-design/`); the worked example lives in `examples/howseen-launch/`.
- Rendering a full video is slow (frame-by-frame screenshots). Budget time: a 24 s, 60 fps master is thousands of frames. Use the 540p `draft` first.

## See also

- `ffmpeg-skill` — the ffmpeg toolbox already in this workspace (42 tools, offline).
- `motion-design` — timing/easing/choreography principles (the "why" behind the moves).
- `motion-site` — building a web page with studio-grade scroll motion (not video).
- `papercraft` — a paper-diorama 3D style that can also render Reels (its `capture.py` uses the same Playwright + ffmpeg path).
