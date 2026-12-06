# Changelog — Corona Forge

All notable changes to **Corona Forge** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-06
### Added
- **Drag-Resizing Clip Edge Trim Handles (`edit-bay.html`):** Added left and right drag-resize trim handles (`ew-resize`) on every timeline clip across Tracks 1, 2, and 3, complete with a **Magnetic Snap (`🧲 Snap: ON/OFF`)** toggle for snapping to clip edges, the red playhead, and half-second grid ticks.
- **Keyframe Animation Engine (`Start → End` Tweens):** Added per-clip keyframe interpolation (`lerp`) in the Clip Properties inspector for **Scale Start/End (`30%–160%`)**, **Pan X Start/End**, and **Opacity Start/End (`0%–100%`)**, marked with a `◆` keyframe indicator badge on animated timeline clips.
- **Real Audio Track Mixing & Web Audio Synth Bed:** Added per-clip **Audio Gain (`0%–150%`)** and **Mute** controls, a **Master Mix (`0%–150%`)** slider with a live **VU Meter**, a built-in **Studio Synth Pad (`110Hz`)** generator, and mixed Web Audio routing (`createMediaStreamDestination`) directly into `.WebM` video exports.

## [1.1.0] - 2026-12-06
### Added
- **OpenShot-Style Multi-Track NLE (`edit-bay.html`):** Upgraded the standalone Edit Bay into a 3-pane browser Non-Linear Editor with Project Files media import (`.mp4`, `.webm`, images, audio), 3-track timeline, Razor split tool, Clip Properties inspector, and `.WebM` / `.EDL` exports.

## [1.0.1] - 2026-12-04
### Added
- **One-Click JSON Backup Restore (`index.html`):** Added **Import JSON Backup** alongside **Export JSON Backup** to restore `coronaforge_projects_v1`, `coronaforge_sprints_v1`, and `coronacut_active_session`.

## [1.0.0] - 2026-12-03
### Added
- **Dedicated Standalone Repository (`v1.0.0`):** Split Corona Forge into an independent, white-label repository decoupled from personal portfolio hubs.