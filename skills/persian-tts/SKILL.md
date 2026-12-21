# Persian TTS

Use for Persian (Farsi, fa-IR) narration, voiceover, and readings when the built-in TTS returns empty audio for Persian. Built-in `/opt/hatch/bin/tts` works for English but returns truncated 26-byte empty audio for Persian with both default and Aria voices (verified 2026-11-08).

## Best option: ElevenLabs v4 (connected 2026-11-08, dubber-natural)

ElevenLabs is now connected as `custom.elevenlabs` and is the best option for Persian narration. The user rejected both edge-tts voices as robotic, and MOSS-TTS-Nano failed on every Persian input via its HF Space (English worked). Use ElevenLabs first for any new Persian narration.

Connector: `~/workspace/custom-connectors/custom.elevenlabs/CONNECTOR.md`. Helper: `~/workspace/custom-connectors/custom.elevenlabs/bin/elevenlabs.py`. Auth is via the registered credential, never a key in chat or a file.

```bash
python3 ~/workspace/custom-connectors/custom.elevenlabs/bin/elevenlabs.py user
python3 ~/workspace/custom-connectors/custom.elevenlabs/bin/elevenlabs.py voices
python3 ~/workspace/custom-connectors/custom.elevenlabs/bin/elevenlabs.py tts JBFqnCBsd6RMkjVDRZzb <text_file> <output.mp3> --model eleven_v4 --language fa
```

Voice used 2026-11-08: `JBFqnCBsd6RMkjVDRZzb`, George, male, narrative. Model `eleven_v4`, language `fa`, stability 0.5, similarity_boost 0.75, output `mp3_44100_128`. Eleven v4 supports only stability and similarity_boost, no SSML or speed setting. Use audio tags such as `[pause]` in text for delivery direction.

Verified 2026-11-08: short Persian test 9.7 s; full train-station narration 101.7 s, 1.6 MB, `~/workspace/your_files/train-station-narration-elevenlabs-george.mp3`. Free tier is 10,000 characters per month; use after both renders was 1,161. Slower, more emotional re-render 2026-11-08: same George voice, stability lowered 0.5 to 0.35 for more variation, English audio tags `[slowly, softly, tender]`, `[long pause]`, `[sadly, slowly]`, `[softly, tenderly, slowly]` plus ellipses, text at `~/workspace/persian-tts/narration-fa-slow.txt`, 114.5 s, 1.8 MB, `~/workspace/your_files/train-station-narration-elevenlabs-george-slow.mp3`. Character use after that render was 2,368 of 10,000. More emotional re-render with colloquial dialogue, same day: stability 0.30, tags `[trembling, tender voice]`, `[sighs]`, `[whispers, hopefully]`, `[sadly, quietly, slowly]`, narration stays in standard Persian while spoken lines are colloquial (`می‌مونم`, `یه روز`, `وایسه`, `چمدوناشو`), text at `~/workspace/persian-tts/narration-fa-emotional.txt`, 140.3 s, 2.2 MB, `~/workspace/your_files/train-station-narration-elevenlabs-george-emotional.mp3`. Eleven v4 has no speed slider; pace comes from tags, punctuation, ellipses and short sentences, and stability sets how much emotion and variation you get.

## edge-tts (Microsoft Neural, free, no API key) — user rejected both voices

Installed 2026-11-08 in `~/workspace/persian-tts/venv/`:
`~/workspace/persian-tts/venv/bin/pip install edge-tts`

Voices (verified in search, 2026-11-08):
- `fa-IR-FaridNeural` — male, calm narrator, best for this user's stories
- `fa-IR-DilaraNeural` — female, warm

Do NOT run `--list-voices` on this VM — it fails with SSL CERTIFICATE_VERIFY_FAILED (self-signed cert in chain) on `speech.platform.bing.com`. Synthesis itself works.

Render calmly:
```bash
~/workspace/persian-tts/venv/bin/edge-tts \
  --voice fa-IR-FaridNeural \
  --rate=-15% --pitch=-2Hz \
  --file <clean-utf8-persian-text.txt> \
  --write-media <output.mp3>
```
Note `--rate=-15%` needs `=` — a space makes `-15%` parse as an option.

Verified 2026-11-08: short test 29 KB OK; full train-station narration (~1,850 chars) rendered 634 KB, 108 s, MPEG 48 kbps 24 kHz mono. User rejected BOTH Farid and Dilara as terrible / completely robotic, with no feeling or pause. Do not re-offer them as the solution.

Keep narration text simple for pronunciation: short sentences, plain words, no half-space tricks. Use spaced forms like `می کرد`, `می شد`.

Installed 2026-11-08 in `~/workspace/persian-tts/venv/`:
`~/workspace/persian-tts/venv/bin/pip install edge-tts`

Voices (verified in search, 2026-11-08):
- `fa-IR-FaridNeural` — male, calm narrator, best for this user's stories
- `fa-IR-DilaraNeural` — female, warm

Do NOT run `--list-voices` on this VM — it fails with SSL CERTIFICATE_VERIFY_FAILED (self-signed cert in chain) on `speech.platform.bing.com`. Synthesis itself works.

Render calmly:
```bash
~/workspace/persian-tts/venv/bin/edge-tts \
  --voice fa-IR-FaridNeural \
  --rate=-15% --pitch=-2Hz \
  --file <clean-utf8-persian-text.txt> \
  --write-media <output.mp3>
```
Note `--rate=-15%` needs `=` — a space makes `-15%` parse as an option.

Verified 2026-11-08: short test 29 KB OK; full train-station narration (~1,850 chars) rendered 634 KB, 108 s, MPEG 48 kbps 24 kHz mono.

Keep narration text simple for pronunciation: short sentences, plain words, no half-space tricks. Use spaced forms like `می کرد`, `می شد`.

## Fallbacks (researched, not installed)

- Piper TTS offline: `pip install piper-tts`, voices `fa_IR-ganji-medium` (best reading/pace per 2026 audit), `ganji_adabi`, `amir`, `gyro`, `reza_ibrahim`, plus newer `fa_IR-mana-medium`. ~63 MB per voice, 22.05 kHz. Ezafe is often unvoiced.
- Meta MMS: `facebook/mms-tts-fas`, CC-BY-NC 4.0, local via transformers.
- Hugging Face newer Persian models: `ArminRahimi/Audio8-TTS-Persian` (0.6B, zero-shot clone, needs `normalize_fa`), `mah92/GrainSpeech-FA_EN-16KHz-TTS-Model` (female, ONNX), `OpenMOSS-Team/MOSS-TTS-Nano` (0.1B, 20 langs incl. fa, CPU).
- Cloud (needs API key, not installed): ElevenLabs v3/v4 Persian, Google Gemini-TTS Preview fa-IR.

Sources: sonexlabs.com/blog/farsi-text-to-speech; github.com/rezamahyar/persian-dub-studio (edge-tts Dilara/Farid); github.com/cocodedk/pdf2speech (Piper ganji pick); discuss.huggingface.co/t/making-local-llm-tts-work-for-a-persian-voice-assistant-on-a-gtx-1650-ti-4gb-vram-looking-for-advice/180568 (Ava-82M, Mana-Piper).
