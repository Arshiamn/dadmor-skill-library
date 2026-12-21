# claude-shorts — Long Video to Vertical Shorts

Use to turn a long video (talk, podcast, screen recording) into vertical 9:16 shorts for Reels/TikTok/Shorts, with animated captions. The agent (Muse) plays the orchestrator role that Claude Code plays upstream.

## Where it lives

- Repo: `~/workspace/tools/video/claude-shorts/` (SKILL.md, scripts/, remotion/, references/)
- Transcription engine: faster-whisper (installed in `~/workspace/tools/video/.venv/` — see `whisper-transcribe`)
- Rendering: Remotion (Node.js, `remotion/` dir) — needs `npm install` inside `remotion/` before first render.
- FFmpeg: system `ffmpeg` 8.1.2 (already installed).

## Pipeline (10 steps — interactive, present candidates and get approval before rendering)

1. Preflight: `bash scripts/preflight.sh <input> [output-dir]` + `bash scripts/detect_gpu.sh`
2. Transcribe: `python3 scripts/transcribe.py <input> --output $TMP/transcript.json` (faster-whisper, word timestamps)
3. Detect content type: `python3 scripts/detect_content.py <input> --output $TMP/content_type.json` (talking-head / screen / podcast)
4. Analyze: read the transcript + `references/scoring-rubric.md`, score 8–12 candidate segments (15–55 s) on hook, coherence, emotion, value density, payoff.
5. Present the candidates in a table; ask the user which segments, which caption style (bold/bounce/clean), which platform.
6. Approve: write `approved_segments.json`, allow timecode tweaks.
7. Snap boundaries: `python3 scripts/snap_boundaries.py --segments ... --transcript ... --input-video ...` (word-boundary + silence snapping).
8. Prepare: extract clips with `ffmpeg -c copy`, compute reframe with `scripts/compute_reframe.py`.
9. Render: `node remotion/render.mjs --segments ... --style ...` (1080x1920, animated captions).
10. Export: `bash scripts/export.sh --platform youtube|tiktok|instagram|all`, then `bash scripts/validate.sh`.

Full step detail: `~/workspace/tools/video/claude-shorts/SKILL.md`.

## Limits (this VM)

- No GPU: transcription uses CPU faster-whisper (fine, just slower); set the model to `small` or `tiny` — the default `large-v3` (3 GB) is too big for this VM's RAM.
- Remotion render needs `npm install` in `remotion/` and a headless Chrome; not yet verified end-to-end here — run a one-segment test before promising a full batch.
- The pipeline is interactive by design: never auto-render without the user picking segments.
- `mediapipe` (face/cursor tracking) is NOT installed — install it only if cursor tracking is needed.
