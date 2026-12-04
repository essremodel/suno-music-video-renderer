# HANDOFF

## 2026-12-04 — Handoff bootstrap

**What this is:** Shell + Python tool that batch-renders Suno MP3 downloads into 1920x1080 H.264/AAC music videos (embedded album art over a blurred background, title and artist text) and full-album MP4s. Entry points: `render_single.sh`, `render_all.sh`, `render_concat.sh`, `add_text.py`. Requires ffmpeg and ImageMagick; see `README.md` (install, commands, known limitations) and `CONTRIBUTING.md`.

**State as of this handoff**
- Only two commits: initial (2026-03-23) and README banner/real-render preview (2026-09-10, #1, merged).
- No open PRs, no open issues. Public repo (MIT).
- Related: `suno-downloader` and `suno-cookie-bridge` produce the MP3 inputs.

**Rules to keep**
- Public repo: never commit Suno media, cookies or account data.
- Output is a static frame (no waveform animation); that is documented as a known limitation.

**Next steps**
- None queued. Candidate: waveform/animated variant if a use case appears.
