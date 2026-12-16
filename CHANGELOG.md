# Changelog — Corona Forge

All notable changes to **Corona Forge** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.0-wip] - 2026-12-16
### Fixed
- **Null-Safe Startup Profile Sync (`index.html`):** Guarded `applyProfileToUI()` and `loadStudioProfile()` against missing/null DOM nodes to prevent `Uncaught TypeError: Cannot set properties of null (setting 'textContent')` on load.
- **Preset Population on Load (`index.html`):** Ensured Video Idea / Clip Group Name defaults and Color Look defaults always populate on startup and sync cleanly with selections.

### Added
- **Protected Corona Cut Defaults + Custom Add / Edit / Delete:** Added add and delete controls for Video Idea / Clip Group Name presets and Color Look presets (including open-source and classic film color looks) while protecting Corona Cut defaults.
- **Read Aloud, How To Guide & Timer Notes (`index.html`):** Added **Read Aloud** on the guide and **Your Collated Story & Finish Plan** notepad, a collapsible **How To?** guide, and a **Notes** button on the Focused Planning Timer while keeping **Easy / Pro** mode and the **Media Bin** intact.

## [2.0.0-wip] - 2026-12-15
### Changed
- **Collector, Collator & Story Plan Role Alignment:** Positioned `index.html` around media collection, clip grouping, editable storyboard planning, Easy/Pro mode, and handoff to Forge Bay.

## [1.4.3] - 2026-12-09
### Added
- **Dock Stability & Layout Lock (`edit-bay.html`):** Added header-only window dragging and a persistent layout lock toggle.

## [1.3.0] - 2026-12-06
### Added
- **Tactile NLE, VLC Playlist & Scene Vault Sync:** Added interactive canvas drag/resize handles, timeline clip drag/trim, VLC playlist batch queue (`Ctrl + L`), and two-way Scene Vault preset sync.

## [1.2.0] - 2026-12-06
### Added
- **VLC Creative Media Deck (`edit-bay.html`):** Added variable playback speed, A-B loop, PNG snapshots, live video FX sliders, Web Audio EQ/gain controls, and `.SRT` burn-in.

## [1.1.0] - 2026-12-06
### Added
- **OpenShot-Style Multi-Track NLE (`edit-bay.html`):** Added 3-pane NLE layout, 3-track timeline, razor split, and `.WebM` / `.EDL` exports.

## [1.0.1] - 2026-12-04
### Added
- **JSON Backup & Restore (`index.html`):** Added JSON backup export and restore support.

## [1.0.0] - 2026-12-03
### Added