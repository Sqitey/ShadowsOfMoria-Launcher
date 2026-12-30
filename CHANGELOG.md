# Changelog

All notable releases of the **Shadows of Moria Windows Launcher** and **Portable Edition** are documented here.

## `v0.1.0-beta.16` — 2026-12-30

### Highlights
- **Real UE 4.27 3D Dwarf Preview (`v5ue4`):**
  - Pure-Rust Zen IOStore reader decodes your dwarf's modular meshes directly from your own legitimate game installation (zero `retoc.exe` dependency, zero redistributed game assets).
  - Full PBR materials wired to embedded `*_ORM` (`AO` / `Roughness` / `Metallic`), `PF_BC5` tangent-space normal maps, and `PF_BC4`/`PF_G8` grayscale masks with a Cook-Torrance GGX + Khazad-dûm Forge IBL WebGL2 shader.
  - Natural relaxed arm pose (`28°` inward shoulder drop + `10°` forward elbow bend) driven by real skeletal weights.
  - Clean full-body inspection controls: Left-Drag Rotate, Right-Drag Pan (clamped), `Spin: ON/OFF`, and `Reset` (close-up `Face` mode and scroll zoom removed).
  - Neutral-grey default tint handling fixed so Mithril steel and forged trims retain authentic metallic luster.
- **Ink Station & Saved Armor Dye Sync (Client `winmm.dll`):**
  - Fixed item dye export to track tints per `(storage container, slot index)` so equipped armor slots never collide with `BodyInventory[0]`.
  - Saved armor dye effects (such as `IE_TintEffect_Garnet` or `IE_TintEffect_Citrine`) now propagate into the local dwarf preview cache and server visual snapshot automatically on equip, load, and Ink Station dyeing.
- **Unified Forged Hub & Portal:**
  - 5-tab Forged Dwarven UI shared across Windows Desktop Launcher and Web/Mobile Companion PWA ([play.urdb.app](https://play.urdb.app)).
  - Standalone presentation & download portal launched at [shadowsofmoria.urdb.app](https://shadowsofmoria.urdb.app).
  - Two-Phase Clan Calendar, Clan Main Page / Notice Board, World Pulse rotations, 11-chapter Zero-Spoiler MMO Wiki, multi-word `wiki:` chat cards, MMO `@mentions`, Discord Sign-In, and 24/7 Raid Alarm Web Push alerts.
- **Packaging & Verification:**
  - Official public GitHub release hub and `SHA256SUMS.txt` checksum publishing.
  - Live server online status pill with connected player count in the launcher top bar.
  - Differential Cloudflare R2 auto-update manifest parity across Installer, Portable `.zip`, Launcher `.exe`, and client payload.
