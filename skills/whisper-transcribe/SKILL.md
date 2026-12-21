# Whisper Transcription (openai-whisper + faster-whisper)

Use for transcribing audio/video to text, including Persian (fa). Two engines live in the same venv; pick by speed vs fidelity.

## Where it lives

- Venv: `~/workspace/tools/video/.venv/bin/`
- Source repos: `~/workspace/tools/video/whisper/` (openai-whisper) — CLI only, no model download in repo.
- Models are downloaded on first use to `~/.cache/whisper/` (openai-whisper) and `~/.cache/huggingface/hub/` (faster-whisper).

## openai-whisper (accurate, slower)

```bash
~/workspace/tools/video/.venv/bin/whisper <audio-or-video> --model tiny --language fa --output_dir <dir> --output_format txt
```

- Installed 2026-12-07: openai-whisper + torch 2.15.0+cpu (CPU-only, no GPU on this VM).
- `--model tiny` is the smallest (72 MB download, ~32 s for a 20 s clip on CPU). Larger models: base 145 MB, small 466 MB, medium 1.5 GB, large-v3 3.1 GB — do NOT use large-v3 on this VM (RAM is tight, ~7.7 GB total).
- `--language fa` forces Persian; omit to auto-detect. `--task translate` gives English.
- FP16 is not supported on CPU (warning only, falls back to FP32).
- Verified 2026-12-07: transcribed the dadmor Persian narrator MP3 (20 s) with `--model tiny --language fa` in ~32 s. Output is rough (tiny model) but recognisably correct; use `small` or better for publishable captions.

## faster-whisper (fast, word timestamps — use for captions)

```bash
~/workspace/tools/video/.venv/bin/python -c "
from faster_whisper import WhisperModel
m = WhisperModel('tiny', device='cpu', compute_type='int8')
segs, info = m.transcribe('<audio>', language='fa', word_timestamps=True)
for s in segs: print(round(s.start,2), round(s.end,2), s.text.strip())
"
```

- Installed 2026-12-07: faster-whisper 1.2.1, numpy 2.5.5, opencv-python-headless 5.1.0, PyAV pinned to 13.1.0 (faster-whisper 1.2.1 breaks with PyAV 14+ — `av.open() got an unexpected keyword argument 'metadata_errors'`; do NOT upgrade PyAV).
- Same tiny model (72 MB), same rough quality, but ~4x faster than openai-whisper (~9 s for the same 20 s clip) and gives word-level timestamps — this is the engine claude-shorts uses for captions.
- Verified 2026-12-07: same Persian clip, detected `fa` prob 1.0, transcript matches the openai-whisper tiny output.

## Limits

- Tiny-model Persian is rough (misheard words, wrong ezafe). For anything the user will read, use `--model small` (466 MB) or `base` (145 MB) and proofread.
- CPU-only: expect roughly real-time to 2x real-time for tiny, slower for larger models. No GPU here.
- First run downloads the model (~72 MB tiny); the VM has no direct internet — downloads go through the egress proxy and work.
