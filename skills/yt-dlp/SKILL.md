# yt-dlp — Video/Audio Downloader

Use to download a video or audio track from YouTube or other sites (for editing, transcription, or reference). Installed 2026-12-07 in the video venv.

## Where it lives

- Binary: `~/workspace/tools/video/.venv/bin/yt-dlp` (version 2026.12.06, verified `yt-dlp --version`)
- Source repo: `~/workspace/tools/video/yt-dlp/`

## Commands

```bash
# Best quality video + audio
~/workspace/tools/video/.venv/bin/yt-dlp --no-check-certificates -o "<name>.%(ext)s" "<URL>"

# Audio only (for transcription)
~/workspace/tools/video/.venv/bin/yt-dlp --no-check-certificates -x --audio-format mp3 -o "<name>.%(ext)s" "<URL>"

# Smallest file (quick test / preview)
~/workspace/tools/video/.venv/bin/yt-dlp --no-check-certificates -f "worst" -o "<name>.%(ext)s" "<URL>"

# List available formats first
~/workspace/tools/video/.venv/bin/yt-dlp --no-check-certificates -F "<URL>"
```

## VM quirk (important)

This VM has no direct internet; traffic goes through an egress proxy that re-encrypts TLS. yt-dlp does not trust the proxy's certificate, so plain downloads fail with `SSL: CERTIFICATE_VERIFY_FAILED (self-signed certificate in certificate chain)`. Always pass `--no-check-certificates` on this VM. (curl and Python urllib work without it; yt-dlp uses its own cert handling.)

## Limits

- A YouTube download test on 2026-12-07 timed out twice through the egress proxy (read timeout after 20–60 s) and a later attempt was not completed because its approval timed out — so a full end-to-end YouTube download is NOT yet verified on this VM. The CLI itself is installed and version-verified; if a download stalls, retry once, then report it rather than looping.
- Only download content the user has the right to use (their own uploads, Creative Commons, or with permission). Do not download copyrighted music to embed in renders.
- YouTube can rate-limit or block datacentre IPs; if it fails with 403/429, say so and do not hammer it.
