# silero-vad — Speech Detection (find where people talk)

Use to find the exact timestamps where speech occurs in an audio file (for cutting silence precisely, feeding a transcriber only the speech parts, or building an edit decision list). More accurate than volume thresholding — it is a trained model that distinguishes speech from music, tones, and noise.

## Where it lives

- Installed 2026-12-07 in the video venv: `~/workspace/tools/video/.venv/bin/pip install silero-vad` (model ~1 MB, downloads on first `load_silero_vad()` call).
- Source repo: `~/workspace/tools/video/silero-vad/`
- Needs the torch already in the venv (2.15.0+cpu).

## Commands

```bash
# Resample to 16 kHz first (the model only accepts 8000 / 16000 Hz)
ffmpeg -y -i <input.mp3> -ar 16000 -ac 1 /tmp/in-16k.wav

~/workspace/tools/video/.venv/bin/python -c "
import wave, numpy as np, torch
from silero_vad import load_silero_vad, get_speech_timestamps
w = wave.open('/tmp/in-16k.wav')
pcm = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32)/32768.0
m = load_silero_vad()
ts = get_speech_timestamps(torch.from_numpy(pcm), m, sampling_rate=16000, return_seconds=True)
for s in ts: print(round(s['start'],2), round(s['end'],2))
"
```

## Verified 2026-12-07

- Persian narration (dadmor narrator MP3, ~20 s): 9 speech segments, 15.3 s total — pauses correctly skipped.
- Pure sine tones (3 s tone + 3 s silence + 3 s tone): correctly returned zero segments — it detects speech, not just sound. Use auto-editor instead for volume-based cutting.

## Limits

- Input must be 8000 or 16000 Hz (resample with ffmpeg first).
- It finds speech, not words — pair with `whisper-transcribe` for the actual text.
- The `read_audio()` helper needs torchaudio/soundfile (not installed); load WAVs with the stdlib `wave` module as above.
