# Changelog — Corona Forge

All notable changes to **Corona Forge** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-06
### Added
- **OpenShot-Style Multi-Track NLE (`edit-bay.html`):** Upgraded the standalone Edit Bay from a single-channel 30s stitcher into a 3-pane desktop-class browser Non-Linear Editor featuring:
  - **Project Files Media Bin:** Client-side import of local `.mp4`, `.webm`, `.mov`, `.jpg`/`.png`, and `.mp3`/`.wav` files (`URL.createObjectURL`) alongside procedural B-roll generators, custom lower-third title cards, and direct **Forge Pipeline** blueprint imports (`coronaforge_handoff_blueprint`).
  - **3-Track Interactive Timeline:** Added **Track 3 (Overlay / Titles & Lower-Thirds)**, **Track 2 (Video / B-Roll & Picture-in-Picture)**, and **Track 1 (Main Video & Audio)** with clickable time ruler scrubbing, drag-and-drop clip placement, timeline zoom slider, and **Razor Tool (`✂ Split at Playhead`)**.
  - **Real-Time Clip Properties Inspector:** Added per-clip controls for Start Time, Duration, Overlay Text, Scale (`30%–150%`), Opacity (`10%–100%`), Transitions (`Hard Cut`, `Fade In`, `Cross Dissolve`, `Fade Out`), and Color LUT Grades.
  - **Standalone `.WebM` Video Export:** Integrated HTML5 `<canvas>` multi-track compositing (`1280x720 @ 30fps`) with client-side `MediaRecorder` `.webm` rendering and RBAC-gated `.edl` cut sheet export.
- **Suite Version Alignment:** Updated `index.html`, `README.md`, and navigation badges to `v1.1.0` while preserving white-label `coronacut_active_session` and `coronaforge_*` local storage isolation.

## [1.0.1] - 2026-12-04
### Added
- **One-Click JSON Backup Restore (`index.html`):** Added **Import JSON Backup** alongside **Export JSON Backup** to restore `coronaforge_projects_v1`, `coronaforge_sprints_v1`, and the active `coronacut_active_session` profile from saved `.json` snapshots.

## [1.0.0] - 2026-12-03
### Added
- **Dedicated Standalone Repository (`v1.0.0`):** Split Corona Forge into an independent, self-contained repository decoupled from personal portfolio hubs.
- **Custom Studio Credentials & Multi-User Session:** Added browser-local credential switcher (`coronacut_active_session`) with neutral default fallback (`Studio Editor`) and optional custom hub URL support.
- **Integrated Post-Production Suite:** Bundled **Forge Pipeline (`index.html`)**, **Edit Bay (`edit-bay.html`)**, **Studio AD & RBAC (`studio-ad.html`)**, and **Scene Vault (`scene-vault.html`)** with isolated `coronaforge_*` storage.