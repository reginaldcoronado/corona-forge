# CORONA FORGE (`v3.0.0-wip`) // Media Collector, Collator & Story Plan Maker

![Version](https://img.shields.io/badge/Version-v3.0.0--wip-ef4444?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Dependency_HTML5%2FJS-10b981?style=flat-square)
![Role](https://img.shields.io/badge/Role-Collector_%26_Story_Planner-3b82f6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6b7280?style=flat-square)

**Corona Forge (`v3.0.0-wip`)** is a zero-dependency, browser-based **media collector, clip collator, and story plan maker** for the **CORONA CUT STUDIO** post-production workflow[cite: 7, 8, 9].

In the studio workflow, **Corona Cut** supplies initial media and cuts, **Corona Forge (`index.html`)** gathers and organizes incoming clips, video ideas/clip groups, video kinds, and color looks in a freely editable story plan notepad, and **Forge Bay** (`../corona-cut.html` / `./edit-bay.html`) handles final stitching, **color/LUT grading**, and **audio/beat sync**.

---

## Key Capabilities (`v3.0.0-wip`)

* **Easy / Pro Mode + Read Aloud + How To Guide:** Defaults to **Easy** mode with a toggle to **Pro**, includes **Read Aloud** speech synthesis on the guide and story plan notes, and provides a collapsible **How To?** step-by-step guide.
* **Video Idea / Clip Group Name & Color Look Defaults + Add / Delete:** Pre-populates default Video Idea / Clip Group Name presets and Color Look presets (including open-source and classic film looks such as `ACES / AgX Filmic Punch`, `Darktable / RawTherapee Crisp`, `sRGB Web & Creator Bright`, `Fujifilm Velvia Vivid`, `Kodak 2383 Print Warmth`, `Bleach Bypass Silver`, `Teal & Orange Cinematic`, `Rec.709 Clean`, `Moody Noir`, and `Vintage 16mm Film`), supports adding/editing/deleting custom items, and keeps **Corona Cut** defaults protected.
* **Editable Storyboard Notepad & Timer Notes:** Keeps **Your Collated Story & Finish Plan** freely editable like a notepad, paired with a **Notes** button on the **Focused Planning Timer** to stamp checkpoints directly into the plan.
* **Visible Media Bin:** Supports drag-and-drop or device file import (`+ Import Media`), item deletion, and inserting media names into your plan.
* **Pipeline Tracker & Forge Bay Handoff:** Tracks plans across 5 stages (`20%` to `100%`), exports JSON backups, and hands off plans to **Forge Bay**.

---

## Companion Modules & Storage

* **Forge Bay (`../corona-cut.html` / `./edit-bay.html`):** Timeline stitching, color/LUT finishing, and audio/beat sync.
* **Scene Vault (`./scene-vault.html` / `../scene-vault.html`):** Reusable scene and lower-third presets (`coronaforge_scene_vault_v1`).
* **Studio AD & RBAC (`./studio-ad.html` / `../active-directory.html`):** Local directory and session profile (`coronacut_active_session`).
* **Local Storage Keys:** `reginald_coronaforge_*`, `coronaforge_*`, and `coronacut_active_session`.

---

## License

Distributed under the **MIT License**.