# Security Policy & Verification

## Verifying Downloads (SHA-256)

Every release attaches a **`SHA256SUMS.txt`** file containing lowercase SHA-256 hashes for both the **Windows Installer** and the **Portable Edition** archive.

On Windows PowerShell:

```powershell
Get-FileHash .\ShadowsOfMoriaLauncher-Setup-v0.1.0-beta.16.exe -Algorithm SHA256
Get-FileHash .\MoriaMPP_Portable.zip -Algorithm SHA256
```

Compare the printed hash (case-insensitive) with the matching line in `SHA256SUMS.txt`. You can also cross-check against `https://cdn.urdb.app/manifest.json`.

## Windows SmartScreen & Antivirus Notes

Because **Shadows of Moria** is an independent, non-commercial community project, launcher releases are not currently signed with a commercial EV code-signing certificate. Windows SmartScreen may display *"Windows protected your PC"* on first launch.

- Only download binaries from:
  - `https://github.com/Sqitey/ShadowsOfMoria-Launcher/releases`
  - `https://shadowsofmoria.urdb.app`
  - `https://cdn.urdb.app`
- Always verify the SHA-256 checksum before selecting **More info → Run anyway**.

## Fair-Play Architecture

- Integrity checks run strictly in **standard Windows user mode** while the launcher or MMO client is active.
- **No kernel-mode drivers or background system services** are ever installed.

## Reporting a Vulnerability or Issue

- Do **not** post secrets, session tokens, account emails, or private save files in public GitHub Issues.
- For security-sensitive reports, contact **Sqitey** directly via the official [Shadows of Moria Discord server](https://discord.gg/pZtJqFnxsg).
- For regular bugs or crashes, open an issue using the **Bug Report** template.
