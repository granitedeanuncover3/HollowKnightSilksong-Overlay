# HollowKnightSilksong-Overlay

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-db2777?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-2563eb?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-9333ea?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0284c7?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

[![Latest release](https://img.shields.io/github/v/release/granitedeanuncover3/HollowKnightSilksong-Overlay?style=for-the-badge)](https://github.com/granitedeanuncover3/HollowKnightSilksong-Overlay/releases)
[![Platform – Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/en-us/windows)
[![License – MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

A lightweight, on‑screen companion for **Hollow Knight: Silksong** that adds live statistics, AI‑driven helpers, and shortcut‑driven automation without touching the game binaries.

---

## 1. One‑Minute Launch

| Step | Action |
|------|--------|
| 1️⃣ | Grab the latest ZIP from the **Releases** page. |
| 2️⃣ | Extract to any folder (no installer required). |
| 3️⃣ | Run `HKSilksongOverlay.exe`. |
| 4️⃣ | Press **F9** in‑game to toggle the overlay. |
| 5️⃣ | Adjust preferences via the floating **⚙️** button. |

> The overlay reads the game's memory in read‑only mode; it never writes or modifies save files.

---

## 2. Core Concepts (reference‑style)

- **Live Stats** – HP, soul, current quest, timer, and speedrun splits displayed in a transparent HUD.
- **AI‑Agent Helpers** – Context‑aware prompts (e.g., “suggest next path” or “highlight hidden items”) powered by a local LLM stub.
- **Automation Shortcuts** – One‑key toggles for common actions: inventory dump, quick‑save, map reveal toggle.
- **Mod‑Friendly API** – Exposes a small JSON‑over‑WebSocket endpoint for external scripts or community mods.

---

## 3. Interaction Model

### 3.1 In‑Game Commands

| Key | Function |
|-----|----------|
| **F9** | Show/hide overlay. |
| **Ctrl + M** | Open AI‑agent chat window. |
| **Ctrl + S** | Snap current stats to clipboard. |
| **Alt + R** | Reset timer and split counters. |

### 3.2 External Scripts

The overlay listens on **ws://localhost:47520**. Example utility to request a map hint:

```json
{
 "action": "hint",
 "area": "City of Tears"
}
```

Responses follow the same structure, allowing community tools to build richer assistants.

---

## 4. Customization Hooks

- **Theme JSON** – Replace `theme.json` to change colors, font size, and opacity.
- **Stat Panels** – Enable/disable individual panels via the settings menu; changes persist across sessions.
- **Agent Persona** – Swap the bundled prompt file (`agent_prompt.txt`) to alter tone (e.g., “coach” vs “mentor”).

No code changes are required; all tweaks are performed through the UI or by editing the plain‑text files in the overlay folder.

---

## 5. Known Boundaries

- Only works on **Windows 10/11** (DirectX 12).
- Requires the game to run in **windowed or borderless‑window** mode; full‑screen exclusive blocks memory reads.
- AI‑agent currently runs a lightweight inference model; complex queries may lag on low‑end CPUs.

---

## 6. Contribute & Extend

- **Issues** – Report bugs or request features via the GitHub Issues tracker.
- **Pull Requests** – Fork, adjust `theme.json` or add new WebSocket commands, then submit.
- **Community Docs** – A `/docs` folder is reserved for user‑generated tutorials; feel free to add your own.

All contributions are expected to respect the MIT license and the project’s focus on non‑intrusive assistance.

---

## 7. Roadmap Snapshot

- **v1.2** – Optional GPU‑accelerated AI inference.
- **v1.3** – Cross‑platform preview (Linux via Wine).
- **v2.0** – Full plugin ecosystem with versioned API contracts.

---

*Keywords: hollowknight-silksong, game-overlay, ai-agent, automation-tools, live-stats, pc-gaming, windows, open-source, developer-tools, speedrun-assist, modding-support, overlay, customizable*

---

© 2026 granitedeanuncover3 – HollowKnightSilksong-Overlay