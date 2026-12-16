# CORONA FORGE (`v2.0.0-wip`) // Standalone Video Production Pipeline & Multi-Track NLE Suite

![Version](https://img.shields.io/badge/Version-v2.0.0--wip_Standalone-ef4444?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Dependency_HTML5%2FJS-10b981?style=flat-square)
![Modes](https://img.shields.io/badge/Interface-Kid_%26_Pro_Mode-3b82f6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6b7280?style=flat-square)

**Corona Forge (`v2.0.0-wip`)** is a standalone, zero-dependency browser-based video production pipeline, multi-track Non-Linear Editor (NLE), scene preset vault, and studio role/session workspace.

Built as an independent, white-label suite, Corona Forge supports both a simplified **Kid Mode** (plain-English controls and **Read Aloud** speech synthesis helpers) and a full **Pro Mode** finishing desk—while keeping client-side storage isolated in the browser with zero backend servers or tracking.

---

## Included Standalone Modules

| Module | File | Description |
| :--- | :--- | :--- |
| **Forge Pipeline** | `index.html` | Episode & 30s reel blueprint generator, 15m/20m/30m Edit Sprint timer, 5-stage production tracker, JSON backup/restore, and Custom Studio Credentials manager. |
| **Forge Bay (NLE)** | `edit-bay.html` | Kid Mode & Pro Mode multi-track NLE with compact preview stage, universal media intake & drag-and-drop/eject transport, `15m`–`60m` timeline scaling, audio silencing/solo bus, and `try/catch`-guarded `window.ForgePlugins` hooks (`vosk`, `tesseract`, `jsqr`, `ical`). |
| **Scene Vault** | `scene-vault.html` | Kid Mode & Pro Mode preset vault with Read Aloud support, coordinate/LUT/FX metadata, and two-way preset sync (`coronaforge_scene_vault_v1` & `coronaforge_handoff_blueprint`) with Forge Bay. |
| **Studio AD & RBAC** | `studio-ad.html` | Kid Mode & Pro Mode profile cards, Safe Reset, `coronacut_active_session` synchronization, live RBAC matrix, and Pro Mode **+ Provision New Studio User** workflow (`GG-Studio-Admins`, `GG-Senior-Editors`, `GG-Colorists-VFX`, `GG-Client-Reviewers`). |

---

## Client-Side Storage Keys

* `coronacut_active_session` — Active studio user, studio label, and RBAC group context.
* `coronaforge_projects_v1` — Production pipeline items and stage progress (`20%`–`100%`).
* `coronaforge_sprints_v1` — Edit Sprint timer session history.
* `coronaforge_handoff_blueprint` — Blueprint and preset payload passed from `index.html` or `scene-vault.html` to `edit-bay.html`.
* `coronaforge_editbay_project_v1` & `coronaforge_nle_clips_v1` — Persisted timeline tracks, clips, canvas coordinates, and layout lock state.
* `coronaforge_vlc_playlist_v1` — Queued sequences for playlist playback and `.webm` batch rendering.
* `coronaforge_scene_vault_v1` — Saved scene, transform, LUT, and FX presets synced with Forge Bay.
* `coronaforge_ad_users` — Directory principals managed in Studio AD & RBAC.

---

## Companion Apps & Ecosystem Links

* **Ofis DeskPal:** [https://ofisdesk-pal.pages.dev](https://ofisdesk-pal.pages.dev)
* **SiTa Grandparent Mode:** [https://senior-care.sita-dxk.pages.dev](https://senior-care.sita-dxk.pages.dev)

---

## Quick Start & Multi-PC Sync

1. Open `index.html`, `edit-bay.html`, `scene-vault.html`, or `studio-ad.html` directly in any modern browser (Chrome, Edge, Firefox, or Safari) — no build step or local server required.
2. Toggle **Kid Mode** or **Pro Mode** in the top bar as needed, or click **🔊 Read Aloud** for spoken guidance.
3. Commit and push changes to `main` via GitHub Desktop, and pull updates across workstations (Windows 11 desktop and Windows 10 laptop) using `Sync-Portfolios.bat`.

---

## License

Distributed under the **MIT License**.