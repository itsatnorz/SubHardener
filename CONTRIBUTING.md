# Contributing

1. Create a focused branch for each change.
2. Keep Rust responsibilities in `src-tauri`; do not launch shell commands from the frontend.
3. Run `npm run build`, `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, and `cargo test` before submitting.
4. Add tests for stream parsing, subtitle-filter construction, path edge cases and conversion lifecycle changes.
5. Do not commit video/audio files, private user paths, secrets, FFmpeg binaries or generated installer files.
6. Document Windows-only or Ubuntu-only manual checks when automation is not possible.
7. Keep README claims tied to code, CI, or a named manual test. Do not add benchmark percentages without the benchmark method and machine.

SubHardener is GPL-3.0-or-later. By contributing, you agree that your contribution is provided under the same license.
