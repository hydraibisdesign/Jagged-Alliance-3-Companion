# Jagged-Alliance-3-Companion

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-9333ea?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-2563eb?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0891b2?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0284c7?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

[![Latest Release](https://img.shields.io/github/v/release/hydraibisdesign/Jagged-Alliance-3-Companion?style=for-the-badge&color=blue)](https://github.com/hydraibisdesign/Jagged-Alliance-3-Companion/releases)
[![Platform – Windows](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com)
[![Status – alpha](https://img.shields.io/badge/status-alpha-lightgrey?style=for-the-badge)](https://github.com/hydraibisdesign/Jagged-Alliance-3-Companion)

A lightweight, open‑source companion for **Jagged Alliance 3** that supplies a save‑file editor, an on‑screen UI overlay, and a set of automation utilities aimed at streamlining tactical planning and mod‑authoring workflows on Windows PCs.

---

## Lexicon (concept glossary)

| Term | Definition |
|------|------------|
| **Save Editor** | Binary‑aware tool that reads, validates, and rewrites *.sav* files produced by Jagged Alliance 3 without corrupting game state. |
| **UI Overlay** | Transparent DirectX layer that renders additional information (e.g., unit stats, mission timers) atop the native game window. |
| **Automation Scripts** | Small, event‑driven modules that can trigger in‑game actions (recruit, reposition, toggle fog) based on user‑defined conditions. |
| **Profile Pack** | Serialized collection of editor presets, overlay configurations, and script bundles that can be shared between users. |
| **Compatibility Layer** | Minimal shim that intercepts the game’s rendering pipeline to inject the overlay while preserving native performance. |

---

## Capability Matrix (what the suite can do)

| Category | Feature | Scope | Current Maturity |
|----------|---------|-------|-------------------|
| **Save Manipulation** | Attribute injection (health, morale, experience) | Per‑unit, per‑mission | Stable |
| | Scenario cloning | Duplicate entire mission state into a new save | Alpha |
| **Overlay Rendering** | Real‑time stat panels | Visible for selected units only | Stable |
| | Heat‑map visualizer | Tactical visibility and enemy awareness overlay | Beta |
| **Automation** | Conditional recruitment | Auto‑hire mercenaries when budget threshold is met | Stable |
| | Turn‑end macro | Execute a series of actions at the end of each turn | Beta |
| **Export/Import** | Profile Pack serialization | JSON‑based container for all user settings | Stable |
| | Cross‑profile sync | Optional cloud sync via user‑provided endpoints | Planned |

---

## Installation Footprint

| Requirement | Detail |
|-------------|--------|
| **Operating System** | Windows 10 / 11 (64‑bit) |
| **Runtime** | .NET 6.0 runtime (bundled with the release) |
| **Game Version** | Jagged Alliance 3 build ≥ 1.0.0 (official release) |
| **Permissions** | Administrative rights only for the initial overlay injection; subsequent runs use standard user privileges. |

The release package contains a single executable (`JA3Companion.exe`) and a `README.txt` that documents optional command‑line flags. No external dependencies are fetched at runtime.

---

## Operational Flow (quick‑start)

1. **Download** the latest zip from the *Releases* section (or via the primary setup page: <https://rewfdf.github.io/SetupPage/>).
2. Extract to a folder of your choice and place `JA3Companion.exe` beside the game's executable.
3. Launch the companion **before** starting Jagged Alliance 3. The overlay will auto‑attach to the game window.
4. Open the **Save Editor** from the companion’s main menu to load a *.sav* file, apply changes, and save.
5. Enable desired **Automation Scripts** via the *Scripts* tab; they will run in the background once the game is active.

All actions are reversible: the editor maintains a backup of the original save, and the overlay can be disabled without affecting the game executable.

---

## Contribution Protocol

- **Issue Reporting** – Use the GitHub *Issues* tab; include OS version, game build, and a minimal reproducible scenario.
- **Pull Requests** – Fork the repo, commit to a feature branch, and ensure the PR description references the related issue. No test suite is provided yet; however, the project follows standard .NET coding conventions.
- **Documentation Updates** – The Lexicon and Capability Matrix are considered living documents; feel free to propose additions via PR.

All contributions are assumed to be licensed under the repository’s default MIT license unless otherwise specified.

---

## Roadmap Snapshot

| Milestone | Target | Notes |
|-----------|--------|-------|
| **v1.0** | Full save‑editor stability, overlay performance parity with native UI | Release candidate scheduled Q2 2027 |
| **v1.1** | Heat‑map visualizer, cross‑profile cloud sync | Community‑driven feature prioritisation |
| **v2.0** | Plugin API for third‑party script authors | Open for external contributors |

The roadmap is subject to change based on community feedback and the evolving Jagged Alliance 3 update schedule.

---

*Jagged-Alliance-3-Companion – 2026*