# Installation Guide

This guide covers installing and updating **Shadows of Moria Launcher** on Windows 10 and Windows 11 for both **Steam** and **Epic Games**.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge **WebView2 Runtime** (pre-installed on Windows 11; install from Microsoft if missing on Windows 10)
- Legitimate copy of ***The Lord of the Rings: Return to Moria*** + ***Durin's Folk* DLC** on Steam or Epic Games
- Active membership in the [Shadows of Moria Discord server](https://discord.gg/pZtJqFnxsg)

---

## Option A: Windows Installer (Recommended)

1. Download **`ShadowsOfMoriaLauncher-Setup-v0.1.0-beta.16.exe`** from [GitHub Releases](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest) or [shadowsofmoria.urdb.app](https://shadowsofmoria.urdb.app).
2. *(Optional)* Verify its SHA-256 checksum against `SHA256SUMS.txt`.
3. Run the installer and follow the setup wizard. It installs the launcher and creates a Desktop / Start Menu shortcut.
4. Open **Shadows of Moria Launcher** from your shortcut.

## Option B: Portable Edition (`.zip`)

1. Download **`MoriaMPP_Portable.zip`** from [GitHub Releases](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest) or [shadowsofmoria.urdb.app](https://shadowsofmoria.urdb.app).
2. Extract the archive **outside** `Program Files` — for example, `C:\Games\MoriaMPP_Portable`.
3. Run **`ShadowsOfMoriaLauncher.exe`**.
   - On launch, the portable bundle automatically stages `MoriaMPP_Payload\` into your game folder's `_MoriaMPP_Stash\MoriaMPP_Payload\` directory.
4. To update manually later, close both the game and launcher, overwrite the folder with the new portable bundle, and launch again (auto-update via R2 also handles updates automatically).

---

## First-Time Setup

1. **Account Sign-In:** Register or sign in using your **Shadows of Moria** account (or Discord Sign-In). The same account works on both the Windows Launcher and the Companion App (`https://play.urdb.app`).
2. **Discord Verification:** Open account settings and confirm your membership on the official Discord server.
3. **Game Installation Path:** The launcher scans both **Steam** (`AppID 2933130`) and **Epic Games** automatically. If your game lives on a custom drive, pick the folder in **Settings**.
   - If *Return to Moria* is installed under `Program Files`, launch the launcher via **Right-click → Run as Administrator**.
4. **Switch to MMO Mode & Play:** Click **`Switch to MMO`** on the bottom bar of the **Dwarves / Play** tab, wait for file verification to finish, and press **`PLAY MMO`**.

## Switching Back to Vanilla Safely

Click **`Switch to Vanilla`** whenever you want to play singleplayer or standard co-op:
- Your original `SaveGamesEpic\` and `SaveGamesSteam\` folders are never overwritten or deleted.
- Foreign singleplayer mods (including *Advanced Builder 1 & 2* and custom `.pak/.utoc/.ucas` mods) are safely stashed into a local backup and restored automatically when switching back to **Vanilla**.
- Do not delete `%LOCALAPPDATA%\MoriaMPP\` while singleplayer mods are stashed in **MMO Mode**.
