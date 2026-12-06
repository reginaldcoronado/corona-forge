# CORONA FORGE (`v1.2.0`) // Standalone Video Production Pipeline & Multi-Track NLE Suite

![Version](https://img.shields.io/badge/Version-v1.2.0_Standalone-3b82f6?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Dependency_HTML5%2FJS-10b981?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-Local_Isolated_Storage-ef4444?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6b7280?style=flat-square)

**Corona Forge (`v1.2.0`)** is a standalone, zero-dependency browser-based video production pipeline, multi-track Non-Linear Editor (NLE), and VLC-inspired creative media deck.

Built as an independent, white-label suite, every creator or team can customize their own **Studio Credentials** (`coronacut_active_session`), import local video/audio/image/subtitle files (`URL.createObjectURL`), apply live canvas color/audio FX, and render standalone `.WebM` videos or `.EDL` cut sheets directly in the browser.

---

## Included Standalone Modules

| Module | File | Description |
| :--- | :--- | :--- |
| **Forge Pipeline** | `index.html` | Episode & 30s reel blueprint generator, 15m/20m/30m Edit Sprint timer, 5-stage production tracker, JSON backup/restore, and Custom Studio Credentials manager. |
| **Edit Bay (NLE + VLC Deck)** | `edit-bay.html` | 3-pane OpenShot-style multi-track NLE (Tracks 1–3, Razor split tool, Clip Properties) paired with VLC-inspired transport controls (`0.25x–4x` speed, `A–B` loop repeater, `Shift+S` PNG snapshot, `Ctrl+J` media inspector, live Brightness/Contrast/Saturation/Vignette sliders, 200% Web Audio EQ/gain boost, and `.SRT` caption burn-in). |
| **Studio AD & RBAC** | `studio-ad.html` | Local directory & role-based access control (`GG-Studio-Admins`, `GG-Senior-Editors`, `GG-Colorists-VFX`, `GG-Client-Reviewers`). |
| **Scene Vault** | `scene-vault.html` | Client-side `localStorage` repository (`coronaforge_scene_vault_v1`) for reusable sequence presets, LUT grades, and lower-third templates. |

---

## Edit Bay (`edit-bay.html`) Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause multi-track preview |
| `[` / `]` | Decrease / Increase playback speed (`0.25x`, `0.5x`, `1.0x`, `1.5x`, `2.0x`, `4.0x`) |
| `,` / `.` | Step backward / forward 1 frame (`±1/30s`) |
| `L` | Cycle VLC **A → B Loop** markers (`Set A` → `Set B & Loop` → `Clear`) |
| `Shift + S` | Capture `1280×720` PNG frame snapshot & add to Project Files Bin |
| `Ctrl + J` | Open VLC **Codec & Media Information** HUD modal |

---

## Quick Start

1. Open `index.html` or `edit-bay.html` directly in any modern browser (Chrome, Edge, Firefox, or Safari) — no server or build step required.
2. Click **Studio Credentials** in `index.html` to enter your display name, handle, studio title, and RBAC role.
3. Generate a blueprint and click **Send Blueprint to Edit Bay (NLE) →**, or import local `.mp4`, `.webm`, `.mp3`, `.png`, and `.srt` files directly into `edit-bay.html` and click **Render .WebM Video**.

---

## License

Distributed under the **MIT License**.