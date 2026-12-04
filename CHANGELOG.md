# Changelog — Corona Forge

All notable changes to **Corona Forge** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-04
### Added
- **One-Click Import JSON Backup:** Added an **Import JSON Backup** button and client-side `FileReader` handler in `index.html` to validate and restore `projects`, `sprints`, and `profile` (`coronacut_active_session`) states from any saved Corona Forge JSON backup file.

## [1.0.0] - 2026-12-03
### Added
- **Dedicated Standalone Repository (`v1.0.0`):** Split Corona Forge into an independent, self-contained repository decoupled from personal portfolio hubs.
- **Custom Studio Credentials & Multi-User Session:** Added browser-local credential switcher (`coronacut_active_session`) with neutral default fallback (`Studio Editor`) and optional custom hub URL support.
- **Integrated Post-Production Suite:** Bundled **Forge Pipeline (`index.html`)**, **Edit Bay (`edit-bay.html`)**, **Studio AD & RBAC (`studio-ad.html`)**, and **Scene Vault (`scene-vault.html`)** with isolated `coronaforge_*` storage.