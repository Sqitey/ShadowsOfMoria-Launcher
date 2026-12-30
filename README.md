<p align="center">
  <img src="assets/moria-logo.png" alt="Shadows of Moria emblem" width="128" />
</p>

<h1 align="center">Shadows of Moria Launcher</h1>

<p align="center">
  <strong>Official Windows Desktop Launcher, Portable Edition, Release Hub &amp; Documentation</strong><br/>
  for <em>Shadows of Moria</em> — a persistent 24/7 Fourth Age MMORPG overhaul for <em>The Lord of the Rings: Return to Moria</em>.
</p>

<p align="center">
  <a href="https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest">
    <img src="https://img.shields.io/github/v/release/Sqitey/ShadowsOfMoria-Launcher?include_prereleases&style=flat-square&color=c79b44&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://shadowsofmoria.urdb.app">
    <img src="https://img.shields.io/badge/Portal-shadowsofmoria.urdb.app-3b82f6?style=flat-square" alt="Web Portal" />
  </a>
  <a href="https://play.urdb.app">
    <img src="https://img.shields.io/badge/Companion%20App-play.urdb.app-d97706?style=flat-square" alt="Companion App" />
  </a>
  <a href="https://discord.gg/pZtJqFnxsg">
    <img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square" alt="Discord" />
  </a>
</p>

---

## Downloads

Always verify downloaded archives against **`SHA256SUMS.txt`** attached to each release.

| Edition | Version | GitHub Releases (Mirror) | Cloudflare R2 CDN (Direct) |
| :--- | :--- | :--- | :--- |
| **Windows Installer (`Setup.exe`)** | `v0.1.0-beta.16` | [Download Setup.exe](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest/download/ShadowsOfMoriaLauncher-Setup-v0.1.0-beta.16.exe) | [Download from CDN](https://cdn.urdb.app/installer/ShadowsOfMoriaLauncher-Setup.exe) |
| **Portable Edition (`.zip`)** | `v0.1.0-beta.16` | [Download Portable (.zip)](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest/download/MoriaMPP_Portable.zip) | [Download from CDN](https://cdn.urdb.app/portable/MoriaMPP_Portable.zip) |
| **Checksums (`SHA256SUMS.txt`)** | `v0.1.0-beta.16` | [Download SHA256SUMS.txt](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest/download/SHA256SUMS.txt) | See `manifest.json` on `cdn.urdb.app` |

> **Browse all releases:** [github.com/Sqitey/ShadowsOfMoria-Launcher/releases](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases)

---

## Ecosystem Links

- **Official Portal & Downloads:** [shadowsofmoria.urdb.app](https://shadowsofmoria.urdb.app)
- **Web & Mobile Companion App (PWA):** [play.urdb.app](https://play.urdb.app) *(public World Pulse & 11-chapter Zero-Spoiler MMO Wiki require no login)*
- **Community Discord:** [discord.gg/pZtJqFnxsg](https://discord.gg/pZtJqFnxsg) *(announcements, support, clan recruitment & Discord membership verification)*
- **Official Vanilla Game Wiki:** [returntomoria.wiki.gg](https://returntomoria.wiki.gg/)
- **Buy the Base Game:** [Steam Store](https://store.steampowered.com/app/2933130/) · [Epic Games Store](https://store.epicgames.com/en-US/p/the-lord-of-the-rings-return-to-moria-f01344)

---

## Prerequisites

- **OS:** Windows 10 or Windows 11 (64-bit). Windows 10 users may need the **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 11).
- **Game:** A legitimate owned installation of ***The Lord of the Rings: Return to Moria*** on **Steam** or **Epic Games**.
- **Expansion DLC:** ***Durin's Folk*** is required to enter **MMO Mode** (hired NPC crews, Delving Stones, and Expeditions depend on it). All other official DLC packs are optional and respected `1:1` per store ownership.
- **Discord:** Membership in the [Shadows of Moria Discord server](https://discord.gg/pZtJqFnxsg) for account verification.

---

## Key Launcher Features

- **Differential Auto-Updates:** Automatically checks Cloudflare R2 (`cdn.urdb.app`) for launcher and mod payload updates with SHA-256 verification.
- **Safe `[ MMO Mode | Vanilla ]` Switcher:** Transactional, crash-safe mode switching keeps your original `SaveGamesEpic\` and `SaveGamesSteam\` untouched and automatically backs up / restores singleplayer mods (such as *Advanced Builder 1 & 2*).
- **Pure `.locres` Language Packs Allowed:** Verified community localization `.pak` files (under `32 MB`, containing only localization tables and UI fonts) remain active in **MMO Mode**.
- **Offline Local 3D Dwarf Preview (`WebGL2`):** Reads meshes, PBR ORM maps, and BC5 normal maps directly from *your own* installed game files and caches a local `.glb` preview per character — zero copyrighted game assets are redistributed.
- **Unified 5-Tab Forged Hub:**
  1. **Dwarves / Play** — 5 character slots, live server player count, 3D preview, mode toggle, and `PLAY MMO`.
  2. **Clan** — Main page, Notice Board, Two-Phase Clan Calendar with cross-character clash filter, and 24/7 Clan Chat.
  3. **World Pulse** — Live and upcoming expedition rotations, Hollin caravans, Dimrill Dale auctions, market stalls, and the 16-hour Arda clock timeline.
  4. **Wiki** — Built-in searchable 11-chapter Zero-Spoiler MMO Wiki with interactive `wiki:` chat cards.
  5. **Settings** — Patch notes, file verification, Epic/Steam path selection, account linking, and notifications.
- **Steam & Epic Games Parity:** Auto-detects both storefronts and supports full cross-play.

---

## Quick Start

1. **Install or Extract:**
   - **Installer:** Run `ShadowsOfMoriaLauncher-Setup-v0.1.0-beta.16.exe` and follow the wizard.
   - **Portable:** Extract `MoriaMPP_Portable.zip` anywhere **outside** `Program Files` (for example, `C:\Games\MoriaMPP_Portable`), then launch `ShadowsOfMoriaLauncher.exe`.
2. **Sign In & Verify Discord:** Create or sign in with your Shadows of Moria account (shared between the Windows Launcher and `play.urdb.app`) and complete Discord verification.
3. **Select Game Folder & Play:** Confirm your detected Steam or Epic installation path, switch to **`MMO Mode`**, and click **`PLAY MMO`**.

See the full guides for details:
- [Installation Guide (Installer & Portable)](docs/INSTALLATION.md)
- [Web & Mobile Companion App Guide](docs/COMPANION_APP.md)
- [Troubleshooting & FAQ](docs/TROUBLESHOOTING.md)
- [Security & Checksum Verification](SECURITY.md)
- [Changelog](CHANGELOG.md)

---

## Fair-Play & Privacy Summary

- Standard overlays (Steam, Discord, NVIDIA, AMD) and official digitally signed non-addon *ReShade* presets are permitted.
- Memory editors and injectors (such as *Cheat Engine*, *WeMod*, *RE-UE4SS*, debuggers, and addon-enabled *ReShade*) are not allowed in **MMO Mode**. Checks run strictly in **Windows user mode** while the launcher or MMO client is active — **no kernel driver is ever installed**.
- Never share your session token, `.env` files, or account credentials when posting bug reports.

---

## Credits & Legal Notice

*Shadows of Moria* is an unofficial, non-commercial community multiplayer overhaul for ***The Lord of the Rings: Return to Moria***, created by **Sqitey**. It is not affiliated with, endorsed by, or sponsored by **Free Range Games**, **North Beach Games**, or **Middle-earth Enterprises**.

This repository hosts **documentation, issue templates, release notes, and compiled launcher release assets only**. No private server source code, client hook internals, copyrighted game files, or user save data are stored here.

Special thanks to the *Return to Moria* modding community (**Mereak Firmaxe**, **Narknon**, **Tobiichiro**) and the open-source **Rust**, **Dioxus**, **SurrealDB**, **Quinn**, **`retoc`**, and **Inno Setup** ecosystems.
