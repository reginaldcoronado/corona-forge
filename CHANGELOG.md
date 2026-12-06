# Changelog — Corona Forge

All notable changes to **Corona Forge** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-06
### Added
- **VLC Creative Media Deck (`edit-bay.html`):**
  - **Variable Playback Speed & Frame-Step:** Added `0.25x`–`4.0x` playback rate selector (`[` / `]` shortcuts) and single-frame scrubbing (`,` / `.` shortcuts) synchronized across active video and audio clips.
  - **VLC A–B Loop Repeater (`L` / `A → B`):** Added interactive In (A) and Out (B) loop markers on the timeline ruler for continuous section review.
  - **Instant PNG Frame Snapshot (`Shift + S`):** Added `1280×720` `<canvas>` frame capture with automatic `.png` download and Project Files Bin freeze-frame import.
  - **Codec & Media Information Modal (`Ctrl + J`):** Added VLC-style stream metadata HUD with one-click **Extract Audio to Track 1**.
  - **Live Video FX & 200% Web Audio EQ:** Added real-time Brightness, Contrast, Saturation, and Vignette sliders alongside a Web Audio API `GainNode` (up to `200%` boost), 3-band EQ presets (*Flat*, *Voice Clarity*, *Bass Boost*, *Cinema Punch*), and live level meter.
  - **`.SRT` Subtitle Import & Burn-In:** Added `.srt` / `.vtt` parser, sample caption loader, and toggleable canvas burn-in for `.WebM` exports.
- **Suite Version Alignment:** Updated `index.html`, `README.md`, and `CHANGELOG.md` to `v1.2.0`.

## [1.1.0] - 2026-12-06
### Added
- **OpenShot-Style Multi-Track NLE (`edit-bay.html`):** Upgraded Edit Bay into a 3-pane browser NLE with local media import, 3-track compositing timeline, Razor split tool, Clip Properties inspector, and standalone `.WebM` video rendering.

## [1.0.1] - 2026-12-04
### Added
- **Import JSON Backup (`index.html`):** Added bidirectional JSON restore for projects, sprint logs, and active Studio Credentials.

## [1.0.0] - 2026-12-03
### Added
- **Dedicated Standalone Repository (`v1.0.0`):** Created white-label `corona-forge` suite (`index.html`, `edit-bay.html`, `studio-ad.html`, `scene-vault.html`, `README.md`, `CHANGELOG.md`) with browser-local `coronacut_active_session` credentials and isolated `coronaforge_*` storage.