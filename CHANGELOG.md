# Changelog

All notable changes to **CS2 FPS Fix — free FPS boost and settings optimizer for Counter-Strike 2** are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Planned
- Per-map benchmark routes
- Profiles: competitive, laptop on battery, streaming
- More languages

## 1.1.7 — 29 December 2026

A maintenance release.

### Fixes

- Best CS2 settings per GPU class
- Stutter fix for smokes and utility

## 1.1.6 — 28 December 2026

A maintenance release.

### Fixes

- Best CS2 settings per GPU class
- Stutter fix for smokes and utility

## 1.1.5 — 26 December 2026

A maintenance release.

### Fixes

- Best CS2 settings per GPU class
- Stutter fix for smokes and utility

## 1.1.4 — 25 December 2026

A maintenance release.

### Fixes

- Best CS2 settings per GPU class
- Stutter fix for smokes and utility

## 1.1.3 — 24 December 2026

A maintenance release.

### Fixes

- Best CS2 settings per GPU class
- Stutter fix for smokes and utility

## [1.1.2] — 2026-11-26

First public release.

### Added
- **Optimize** screen: 12 recommended changes in 4 places with the measured effect, applied with one click after a backup.
- **Launch options** builder with a one-line reason for each flag; `-high`, `-threads`, `-tickrate` and `-d3d9ex` listed as left out on purpose. Writes to Steam's `localconfig.vdf` while Steam is closed, or copies to the clipboard.
- **autoexec.cfg** editor with recommended lines and notes; user lines are kept; `+exec autoexec` added to launch options.
- **Video settings** for `cs2_video.txt` (V-Sync, MSAA, shader detail, Reflex, texture filtering, boost player contrast) and shader cache clean-up.
- **Benchmark**: 60 s frame-time capture with PresentMon; average FPS, 1% lows, stutters per minute and PC latency; CSV export.
- **Restore**: backup before every change, Original files snapshot on first start, one-click restore that also backs up the current state.
- Settings: game folder and Steam account detection, write only while Steam and CS2 are closed, backups to keep, benchmark length, update check (GitHub Releases only).

[Unreleased]: https://github.com/bandmovercottage78/cs2-fps-fix/compare/v1.1.2...HEAD
[1.1.2]: https://github.com/bandmovercottage78/cs2-fps-fix/releases/tag/v1.1.2
