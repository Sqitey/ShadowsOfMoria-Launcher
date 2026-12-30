# Troubleshooting & FAQ

## Launcher will not open / blank window (Windows 10)
Install the **Microsoft Edge WebView2 Evergreen Runtime** from Microsoft's official website and relaunch `ShadowsOfMoriaLauncher.exe`. Windows 11 includes WebView2 by default.

## Windows SmartScreen warning ("Windows protected your PC")
Community builds are currently unsigned. Confirm the file came from [GitHub Releases](https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases/latest), [shadowsofmoria.urdb.app](https://shadowsofmoria.urdb.app), or `cdn.urdb.app`, verify its hash against `SHA256SUMS.txt`, then click **More info → Run anyway**.

## "Access denied" / UAC prompt when switching to MMO Mode
If *Return to Moria* is installed under `C:\Program Files\` or `C:\Program Files (x86)\`, Windows protects that folder from standard writes. Right-click `ShadowsOfMoriaLauncher.exe` and choose **Run as Administrator**, or accept the launcher's elevation prompt.

## Game folder not detected automatically
Open the **Settings** tab inside the launcher and manually browse to your *Return to Moria* root folder (the folder containing `Moria\Binaries\Win64\` and `Moria\Content\Paks\`).

## Can I keep fan-made language translation `.pak` packs in MMO Mode?
Yes. Pure `.locres` localization packs under `32 MB` that contain **only** localization tables (`*.locres`, `*.locmeta`) and UI fonts under `Localization/` or `UI/Fonts/` are kept active in **MMO Mode** automatically. Gameplay or mesh mods are stashed safely while in **MMO Mode** and restored when switching back to **Vanilla**.

## 3D Dwarf preview shows a fallback rig instead of my actual gear
The local 3D baker reads assets directly from your installed *Return to Moria* paks:
- Make sure your valid Epic or Steam game folder is selected in **Settings**.
- Enter the game once in **MMO Mode** so the client updates your dwarf's local visual snapshot (`appearance_json` + equipped gear + Ink Station dyes).
- If you previously viewed an older cached model, restart the launcher after updating.

## Fair-Play watchdog asks me to close another program
Tools such as *Cheat Engine*, *WeMod*, *RE-UE4SS*, *Universal UE4 Unlocker*, debuggers, or addon-enabled *ReShade* builds cannot run during **MMO Mode**. Close the flagged tool and click **`PLAY MMO`** again. Standard overlays (Steam, Discord, NVIDIA, AMD) and official digitally signed non-addon *ReShade* presets remain allowed.

## Where are launcher logs stored?
Logs are written locally under `%LOCALAPPDATA%\ShadowsOfMoria\logs\` (and client runtime logs under `%LOCALAPPDATA%\MoriaMPP\`). When opening a bug report, share only relevant log lines and **never** paste session tokens, cookies, or personal emails.
