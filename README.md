<div align="center">

![SubHardener — the duck who burns Persian subtitles properly](docs/banner.gif)

# SubHardener 🦆🎬

### Persian subtitles, burned in properly.

No disconnected letters. No punctuation at the wrong end. No upload to a stranger's server.

[![Version](https://img.shields.io/badge/version-1.3.0-f5a623?style=flat-square)](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![Platforms](https://img.shields.io/badge/Windows%20%7C%20Ubuntu-2ea44f?style=flat-square)](#download)
[![Offline](https://img.shields.io/badge/local--first%20%7C%20offline-6f42c1?style=flat-square)](#privacy-and-safety)

[فارسی](README.fa.md) · [Download](#download) · [Features](#features) · [CPU/GPU and Eco](#cpugpu-eco-and-duck-mode) · [Build](#build-from-source)

</div>

SubHardener takes a video and a Persian subtitle, renders the subtitle into the picture with FFmpeg/libass, and produces an H.264 file that is much easier to play on TVs, phones, and media players that handle Persian badly.

It is built with **Rust + Tauri 2 + TypeScript**. The interface is Persian and RTL; this README is the English map.

## Download

Get v1.3.0 from [GitHub Releases](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0).

| Package | Size | FFmpeg | Best for |
|---|---:|---|---|
| Windows Lite `.exe` | 25.2 MB | Bundled minimal build | Most Windows users |
| Windows Full `.exe` | 124.5 MB | Bundled complete build | Unusual codecs/files |
| Windows Full `.msi` | 176.1 MB | Bundled complete build | Managed Windows installs |
| Ubuntu `.deb` | 3.9 MB | System FFmpeg required | Ubuntu/Debian-style installs |
| Ubuntu AppImage | 78.5 MB | System FFmpeg required | Portable Linux use |

Windows packages bundle FFmpeg and Vazirmatn. Ubuntu packages use the system `ffmpeg` and `ffprobe`; they must provide the `subtitles` filter, `libx264`, and AAC encoding.

> Windows installers are not code-signed yet. SmartScreen may show **More info → Run anyway**. Verify downloads with `SHA256SUMS.txt` from the release.

## Features

- Correct Persian shaping, ZWNJ, mixed Persian/English text, numbers, dates, and punctuation order.
- External SRT, ASS, SSA, VTT, and SUB subtitles, plus embedded text subtitle tracks.
- Legacy subtitle rescue for UTF-8, UTF-8 BOM, UTF-16 LE/BE, and Windows-1256 without modifying the original subtitle.
- ASS/SSA style preservation when you want the original styling left alone.
- Fullscreen preview on the real video with live font size, margin, outline, text color, and background controls.
- MP4 and MKV output, Standard / TV Compatible / High Quality / Custom profiles, CRF and preset controls.
- Multi-audio inspection and selection, stereo downmix, AAC conversion, and careful audio-copy rules.
- Multi-file queue with per-job settings, progress, retry, cancel-current, and stop-queue.
- Bundled Vazirmatn font for the UI and subtitle rendering.
- Dark and light themes in a one-screen Persian RTL interface.

## CPU/GPU, Eco, and Duck Mode

- **Auto** uses a probed GPU encoder where the profile allows it, otherwise libx264.
- **GPU** explicitly prefers NVENC, Quick Sync, or AMF after a real probe encode; failure falls back to libx264.
- **CPU** forces libx264.
- **TV Compatible** always stays on CPU.
- **High Quality** stays on CPU in Auto mode and may use GPU only when Hardware mode is explicitly selected.
- **Eco Mode** is opt-in. It caps libx264 threads, limits x264 lookahead/references/B-frames on compatible presets, and lowers FFmpeg priority on Windows. It may take longer; no percentage saving is claimed without a benchmark.
- **Duck Mode 🦆** is a zero-asset CSS accent theme with Persian status microcopy and a post-conversion audit line. Toggle it with the duck button or `Ctrl+Shift+D`.
- Remaining time is estimated from the recent processing rate, so preparation/probe time does not distort the whole ETA.

The Lite Windows FFmpeg build has no GPU encoders, so Lite always uses libx264. Use Full on Windows, or a suitable system FFmpeg on Ubuntu, for hardware encoding.

## Screenshots

| Dark | Light |
|---|---|
| ![SubHardener dark mode](docs/screenshot-dark.png) | ![SubHardener light mode](docs/screenshot-light.png) |

![Fullscreen subtitle preview](docs/screenshot-preview.png)

Screenshots show the main interface and preview. Eco Mode and Duck Mode are small v1.3.0 additions and may not appear in older captures.

## Privacy and safety

- Local-first and offline: no uploads, accounts, telemetry, or tracking.
- Source files are not modified.
- Existing outputs are not overwritten; conversion writes through a temporary file and commits atomically.
- Cancellation cleans only SubHardener's own temporary files.
- FFmpeg is invoked with argument arrays, not shell interpolation.
- Untrusted media is still decoded by FFmpeg; SubHardener does not sandbox FFmpeg itself.

## Build from source

Requirements: Rust stable, Node.js 22, and FFmpeg/FFprobe with libass `subtitles`, libx264, and AAC.

```bash
npm ci
npm run build
npm run tauri dev
```

Windows packaging also needs MSVC C++ Build Tools and the Windows SDK. Ubuntu packaging needs Tauri's Linux system libraries, including WebKitGTK 4.1.

CI runs on Windows and Ubuntu. Pushing a `v*` tag builds Windows Lite, Windows Full, Ubuntu `.deb`/AppImage, and `SHA256SUMS.txt`.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Test report](docs/TEST_REPORT.md)
- [Licensing](docs/LICENSING.md)
- [Persian fonts](docs/PERSIAN_FONTS.md)
- [Changelog](CHANGELOG.md)

> Some v1.3.0 polish — Eco Mode, Duck Mode, ETA and docs — was pair-built with Ordaki, Ata's Muse assistant on the Mars relay. Ata reviewed and shipped it. 🦆🪐

## License

GPL-3.0-or-later. FFmpeg and Vazirmatn keep their own licenses; see [docs/LICENSING.md](docs/LICENSING.md).

<div align="center">

*Made with stubbornness and one duck. 🦆*

</div>
