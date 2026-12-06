# CORONA FORGE (`v1.2.0`) // Standalone Video Production Pipeline & OpenShot-Style Multi-Track NLE Suite

![Version](https://img.shields.io/badge/Version-v1.2.0_Standalone-ef4444?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Dependency_HTML5%2FJS-10b981?style=flat-square)
![NLE Engine](https://img.shields.io/badge/Edit_Bay-Keyframes_%2B_Audio_Mix_%2B_Edge_Trim-3b82f6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6b7280?style=flat-square)

**Corona Forge (`v1.2.0`)** is a standalone, zero-dependency browser-based video production pipeline, reel blueprint generator, and **OpenShot-style multi-track Non-Linear Editor (NLE)** workspace.

Built as an independent, white-label release, every creator or team can enter their own **Studio Credentials** (name, handle, studio title, and RBAC security role) locally in the browser—with zero backend servers, zero tracking, and zero personal defaults.

---

## Included Standalone Modules

| Module | File | Description |
| :--- | :--- | :--- |
| **Forge Pipeline** | `index.html` | Episode & 30s reel blueprint generator, 15m/20m/30m Edit Sprint timer, 5-stage production tracker, JSON backup/restore, and Custom Studio Credentials manager. |
| **Edit Bay (NLE)** | `edit-bay.html` | OpenShot-style 3-pane NLE with Project Files media import (`.mp4`, `.webm`, images, audio), 3-track timeline with **drag-resizing edge trim handles** & **magnetic snap**, **Start→End keyframe animations** (Scale, Pan X, Opacity), **Web Audio track mixer** with live VU meter & synth bed, `1280x720` `<canvas>` compositor, and `.webm` (video + mixed audio) / `.edl` export. |
| **Studio AD & RBAC** | `studio-ad.html` | Local directory & role-based access control (`GG-Studio-Admins`, `GG-Senior-Editors`, `GG-Colorists-VFX`, `GG-Client-Reviewers`). |
| **Scene Vault** | `scene-vault.html` | Client-side `localStorage` repository for reusable sequence presets, LUT grades, and dynamic lower-third templates. |

---

## Quick Start

1. Clone or download this repository, or open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) — no build tools or local web server required.
2. Click **Studio Credentials** in the top navigation bar to set your display name, handle, studio title, and RBAC role.
3. Open **Edit Bay (NLE)** (`edit-bay.html`) to import local video/image/audio files, drag clip edges to trim, set Start→End keyframe motions, mix audio tracks, and export a `.webm` video file.

---

## License

Distributed under the **MIT License**.