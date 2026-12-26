# Changelog

## v1.3.0 — Unreleased

### Added
- Opt-in Eco mode for software encoding: caps libx264 threads to at most half the logical cores, caps x264 lookahead/references/B-frames only on compatible presets, and lowers FFmpeg process priority on Windows.
- Duck Mode: a zero-asset CSS accent theme with Persian status microcopy and a post-conversion audit line based on backend completion and detected Persian-rendering capability. Toggle it with the duck button or Ctrl+Shift+D; the choice is stored locally.
- Ubuntu packaging workflow for `.deb` and AppImage builds. The Ubuntu build uses system FFmpeg/FFprobe with libass, libx264, and AAC support.
- High Quality can now use a probed GPU encoder only when Hardware mode is explicitly selected; Auto remains on CPU and TV Compatible remains CPU-only.

### Changed
- NVENC now disables rate-control lookahead while keeping the profile quality target.
- Single-track Auto audio copies only known AAC tracks with at most two channels; explicit Copy/AAC choices and multi-track selections keep their previous behavior.
- Remaining-time estimation now prefers the recent processing rate instead of averaging probe/preparation time into the whole conversion.

### Notes
- No CPU/RAM reduction percentage is claimed without a real benchmark on the target machine.

## v1.1.0 — 2026-12-26

### Added
- Hardware H.264 encoding (NVENC / Quick Sync / AMF) with runtime probe and automatic libx264 fallback, plus an encoder-mode setting (Auto / GPU / CPU). TV Compatible and High Quality profiles stay on CPU for compatibility/quality. Note: the Lite edition's minimal FFmpeg has no GPU encoders, so it keeps using libx264.
- Approximate remaining-time (ETA) display during conversion, smoothed to avoid jumping values.
- Multi-file processing queue: add several videos at once (file picker or drag-and-drop), same-basename subtitle auto-matching (`.srt`/`.ass`/`.ssa`/`.vtt`, including `.fa.` variants) with per-job external subtitle override, per-job style/output/audio settings snapshot, sequential execution with per-job status and progress, cancel-current (queue continues), stop-queue, remove/retry, and clear-finished. Outputs are derived next to each source (`<name>-hardsub.<ext>`) and never overwrite existing files. A failed job does not stop the rest of the queue.

### Changed
- Faster default encoding presets at the same CRF quality target: Standard now uses x264 `veryfast` (was `medium`), TV Compatible uses `faster` (was `medium`), and the Custom preset default is `veryfast`.

### Fixed
- Subtitle preview now uses a scenic sunset background instead of near-black, so the subtitle background box and text color are clearly visible while styling.
- Processing speed (e.g. `1.25x`) and encoder name now render as LTR-isolated units inside the Persian RTL progress line instead of being reordered by the BiDi algorithm.

## v1.0.0 — 2026-12-25

First public release. 🦆

### Added
- Fullscreen subtitle preview on the real video, with live size / margin / outline / text-color / background-box controls that apply to the burned output.
- Text color and background-box color options for burned subtitles.
- Bundled Vazirmatn font (OFL-1.1) for the UI and for libass rendering — no system font required.
- Light mode alongside the dark theme, with the choice remembered.
- Duck cinema logo and matching Windows app icon.
- Lite edition (~25 MB) with a minimal FFmpeg build (libass/HarfBuzz/FriBidi, libx264, AAC/MP3, AV1 decode), checksum-pinned in CI.
- Release workflow: tagging `v*` builds Lite + Full installers and publishes them with `SHA256SUMS.txt`.

### Fixed
- ASS/SSA Persian dialogue direction: mixed Persian/Latin lines and punctuation now render in the correct order, preserving override tags and styles.
- One-screen layout rewritten as a single coherent grid — no overlapping panels in either theme, empty or loaded state, at 1320×860 and 980×680.

### Notes
- Installers are not code-signed yet; Windows SmartScreen may warn on first run (More info → Run anyway). Verify downloads against `SHA256SUMS.txt`.
- Windows 10/11 x64 only for now.
