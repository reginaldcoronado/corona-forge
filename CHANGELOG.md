# Changelog — Corona Forge

All notable changes to **Corona Forge** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0-wip] - 2026-12-15
### Added
- **Kid Mode & Pro Mode Across Forge Bay, Scene Vault & Studio AD (`edit-bay.html`, `scene-vault.html`, `studio-ad.html`):** Added a unified **Kid Mode / Pro Mode** switcher with plain-English controls, **Read Aloud** speech synthesis helpers, safe reset actions, and full pro-level studio tooling.
- **Compact Multi-Format Forge Bay Deck & Fault-Tolerant Plug-In Bridge (`edit-bay.html`):** Upgraded Forge Bay with a compact preview stage, universal media drag-and-drop intake, transport/eject controls, `15m`–`60m` timeline scaling, audio silencing/solo bus, and `try/catch`-guarded `window.ForgePlugins` hooks (`vosk`, `tesseract`, `jsqr`, `ical`).
- **Two-Way Scene Vault Preset Sync (`scene-vault.html` ↔ `edit-bay.html`):** Updated `scene-vault.html` with Kid/Pro preset cards, coordinate/LUT/FX metadata, **Save & Send to Forge Bay →**, and bidirectional `coronaforge_scene_vault_v1` / `coronaforge_handoff_blueprint` synchronization.
- **Studio AD & RBAC Kid/Pro Profile Cards & User Provisioning (`studio-ad.html`):** Added friendly role cards (`Kid Creator`, `Studio Helper / Admin`, `Guest Viewer`), `coronacut_active_session` synchronization, and restored the Pro Mode **+ Provision New Studio User** workflow (`GG-Studio-Admins`, `GG-Senior-Editors`, `GG-Colorists-VFX`, `GG-Client-Reviewers`).
- **Ecosystem & Companion App Links:** Added footer links across `scene-vault.html` and `studio-ad.html` connecting to **Ofis DeskPal**, **SiTa / Forge Suite**, and **SiTa Grandparent Mode**.
- **Co-Adaptive Bridge & Easy Mode Helpers (`corona-bridge.js`, `scene-vault.html`, `index.html`):** Synced `corona-ecosystem-handoff-v15-ai` bridge helpers (`SimpleAI.analyzeForgeTimeline`, `SimpleAI.explainForKids`, `mountHowToGuide`, `mountInstallButton`) and added friendly starter guidance on Scene Vault (`scene-vault.html`) and the Forge home page (`index.html`).

## [1.4.3] - 2026-12-09
### Added
- **Automatic Project State Persistence (`coronaforge_editbay_project_v1`):** Debounced `localStorage` auto-save with live topbar status indicator (`Auto-Saved HH:MM:SS`) persisting tracks, clips, speeds, BPM, beat-snap settings, timeline length, zoom level, and embedded image data URLs.
- **Portable Project JSON Export, Import & Reset:** Added **Export Project JSON**, **Import Project JSON**, and **New Project** buttons in `edit-bay.html`.
- **Persistent Layout Lock Toggle (`#lock-layout-btn`):** Added **🔓 Layout: Unlocked / 🔒 Layout: Locked** button in the Edit Bay top bar that disables window drag-reordering and resizing and persists `layoutLocked` in `localStorage` and exported project JSON files.

### Fixed
- **Header-Only Dock Window Dragging:** Restricted `draggable="true"` activation strictly to `pointerdown` on `.win-header` so clicking or dragging inner timeline clips, trim handles, sliders, or the ruler never drags the parent window.

## [1.3.0] - 2026-12-06
### Added
- **Interactive Canvas Drag & Resize Handles (`edit-bay.html`):** Added direct click-to-select, drag-to-reposition (`X`, `Y`), and 8-point corner/edge resize handles on the `1280×720` preview monitor for Track 2 PiP and Track 3 Lower-Third/Overlay clips, complete with magnetic center and broadcast safe-zone snap guides.
- **Tactile Timeline Clip Drag & Edge Trimming (`edit-bay.html`):** Added horizontal clip sliding with `0.25s` magnetic grid snapping, vertical cross-track dragging, and visual left/right edge trim handles (`ew-resize`).
- **VLC Playlist & Batch `.WebM` Render Queue (`Ctrl + L`):** Added a left-pane toggle (`Media Bin | VLC Playlist`) with persistent sequence queuing (`coronaforge_vlc_playlist_v1`), `Auto-Advance`, `Loop All`, `Shuffle`, next-reel shortcut (`N`), and sequential multi-reel `.WebM` batch rendering.
- **Two-Way Scene Vault Preset Sync (`edit-bay.html` ↔ `scene-vault.html`):** Added one-click saving of clip LUTs, VLC FX sliders, and canvas transform coordinates (`X`, `Y`, `Scale`, `Opacity`) into `coronaforge_scene_vault_v1`, plus one-click preset application onto timeline clips and direct **Send to Edit Bay →** routing from `scene-vault.html`.

## [1.2.0] - 2026-12-06
### Added
- **VLC Creative Media Deck (`edit-bay.html`):** Added variable playback speed (`0.25x`–`4.0x`), A→B loop repeater (`L`), `1280×720` PNG frame snapshot (`Shift + S`), `Ctrl + J` media inspector, live video FX sliders, 200% Web Audio EQ/gain overdrive, and `.SRT` subtitle burn-in.

## [1.1.0] - 2026-12-06
### Added
- **OpenShot-Style Multi-Track NLE (`edit-bay.html`):** Upgraded Edit Bay to a 3-pane workspace with a 3-track interactive timeline, razor splitting (`S`), and standalone `.WebM` + `.EDL` exports.

## [1.0.1] - 2026-12-04
### Added
- **Bidirectional JSON Backup & Restore (`index.html`):** Added **Import JSON Backup** alongside **Export JSON Backup** for full local state portability.

## [1.0.0] - 2026-12-03
### Added
- **Dedicated Standalone Repository (`v1.0.0`):** Split Corona Forge into an independent, white-label post-production suite (`index.html`, `edit-bay.html`, `studio-ad.html`, `scene-vault.html`, `README.md`, `CHANGELOG.md`) with customizable Studio Credentials (`coronacut_active_session`).