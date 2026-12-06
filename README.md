# CORONA FORGE (`v1.3.0`) // Standalone Video Production Pipeline & Tactile NLE Suite

![Version](https://img.shields.io/badge/Version-v1.3.0_Standalone-10b981?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Dependency_HTML5%2FJS-3b82f6?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-Local_Isolated_Storage-8b5cf6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6b7280?style=flat-square)

**Corona Forge (`v1.3.0`)** is a standalone, zero-dependency browser-based video production pipeline, reel blueprint generator, and visual-first Non-Linear Editor (NLE) suite.

Built as a white-label, privacy-first application, every creator or team can configure their own **Studio Credentials** (`coronacut_active_session`), manipulate Picture-in-Picture and lower-third overlays directly on a `1280×720` preview monitor, batch-render multi-reel playlists to `.WebM`, and sync reusable presets two-way with **Scene Vault**—with zero backend servers or external APIs.

---

## Included Standalone Modules

| Module | File | Description |
| :--- | :--- | :--- |
| **Forge Pipeline** | `index.html` | Episode & 30s reel blueprint generator, 15m/20m/30m Edit Sprint timer, JSON backup/restore, 5-stage production tracker, and Custom Studio Credentials manager. |
| **Edit Bay (Tactile NLE)** | `edit-bay.html` | Interactive `1280×720` canvas drag/resize handles with magnetic safe-zone snap guides, 3-track timeline clip drag & edge trimming, VLC Playlist batch `.WebM` queue (`Ctrl+L`), VLC FX/EQ, `.SRT` burn-in, and `.EDL`/`.WebM` export. |
| **Studio AD & RBAC** | `studio-ad.html` | Local directory & role-based access control (`GG-Studio-Admins`, `GG-Senior-Editors`, `GG-Colorists-VFX`, `GG-Client-Reviewers`). |
| **Scene Vault** | `scene-vault.html` | Two-way preset repository (`coronaforge_scene_vault_v1`) storing LUT grades, lower-third text, canvas coordinates (`X`, `Y`, `Scale`), and VLC FX settings with one-click Edit Bay handoff. |

---

## Edit Bay (`v1.3.0`) Keyboard Shortcuts & Controls

| Shortcut / Gesture | Action |
| :--- | :--- |
| **Canvas Click & Drag** | Select, move (`X, Y`), and 8-point resize Track 2 PiP & Track 3 Lower-Thirds with magnetic center/safe-zone snap guides |
| **Timeline Clip Drag / Edges** | Slide clips horizontally (`0.25s` grid snap), drag across tracks, or drag left/right edges (`↔`) to trim duration |
| `Ctrl + L` | Toggle **Media Bin** and **VLC Playlist & Batch `.WebM` Render Queue** |
| `N` | Advance to next sequence in the VLC Playlist |
| `Space` | Play / Pause timeline preview |
| `,` / `.` | Step backward / forward 1 frame (`30 FPS`) |
| `S` / `Shift + S` | Razor-split selected clip at playhead / Save `1280×720` PNG snapshot |
| `L` | Cycle VLC A→B loop markers (`A` → `B` → `Off`) |

---

## Quick Start

1. Clone or download this repository, or open `index.html` directly in any modern browser (Chrome, Edge, Firefox, or Safari).
2. Click **Studio Credentials** in the top navigation bar to set your display name, handle, studio title, and RBAC role.
3. Generate a 30-second reel or feature episode blueprint and click **Send Blueprint to Edit Bay →** to launch directly into timeline assembly.

---

## License

Distributed under the **MIT License**.