**⚠️ AI Disclaimer:** Generative AI was used to assist with creating the 3D model, textures, sounds, and C# codebase for this mod.

# 🚛 Atlas 8x8 MCV (v1.0.0)

**Framework:** BepInEx 5.4.x

## 📖 Overview
Adds the fictional **Atlas 8x8 MCV**, a modular heavy wheeled carrier, to **Nuclear Option**. Think of an MZKT Astrolog-class truck that can take any of **12 swappable mission modules**: rocket artillery, air defence, coastal anti-ship, ballistic and cruise missiles, a combat laser, EW and loitering munitions. You change the module in the hangar loadout menu, just like aircraft weapons.

## ⚙️ Features
- **12 Mission Modules**
  - Tempest-300 MLRS (Smerch class)
  - Trident coastal AShM (Bastion class)
  - Bulwark gun-missile SHORAD (Pantsir class)
  - Skywall LR-SAM (S-400 class)
  - Banshee EW (Krasukha class)
  - Halberd 155 mm SPH (Archer class)
  - Vanguard MR-SAM (Buk class)
  - Spear tactical ballistic (Iskander class)
  - Lance combat laser (Peresvet class)
  - Torrent pod MLRS (HIMARS class)
  - Swarm loitering munitions (Lancet class)
  - Longbow cruise missiles (Kalibr class)
- **Deploy / Stow (G)** — Stabilisers drop and the module unfolds with full hydraulic animation. Weapons are free only when deployed. Bulwark is the exception and fights on the move.
- **Detailed Munitions** — Every missile and rocket is its own detailed model. Fins unfold in flight, the Lancet's propeller spins, and stowed rounds disappear from their tubes as they are fired.
- **Realistic Launches**
  - Cold vertical launches (Trident, Skywall), hot launches with back-blast dust, motor flame, glow and smoke trails.
  - Trident and Longbow hug the terrain.
  - Spear makes a slow, heavy ballistic start.
- **Bulwark Fire Control** — Select a target, then press **J** for auto-aim. A lead pip shows only while the guns can reach the target, and the cannons fire automatically. Auto-aim switches itself off when the target is lost.
- **Faction Liveries** — BDF Temperate / Grey and PALA Desert / Sand with team insignia on the cab doors, plus neutral camouflages. Pick them in the Livery menu.
- **Full Destruction** — The truck breaks into about 100 pieces: launch tubes, missiles, panels, wheels.
- **Own Map / Hangar Icon, Damage Silhouette, Hydraulic & Artillery Sounds**

## 🎮 Controls
| Key | Action |
|---|---|
| W / S, A / D | Drive / steer |
| G | Deploy / stow module |
| J | Bulwark auto-aim (select a target first) |
| F8 | Hide mod hints |

## 📥 Installation
1. Install [BepInEx 5.4.x (x64)](https://github.com/BepInEx/BepInEx/releases).
2. Extract the release archive into `...\Nuclear Option\BepInEx\plugins\`.
3. Find **Atlas 8x8 MCV** in hangars and vehicle depots that offer light aircraft / helicopters / KAR vehicles.

A full illustrated manual (`Atlas8x8_Documentation.pdf`) is included in the archive.

## 🔗 Links
**Releases:** <https://github.com/nonze-inz8/Atlas-8x8/releases/tag/v1.0.0>

💬 **Feedback, bug reports, and suggestions are welcome!** Please attach `BepInEx\LogOutput.log` to bug reports.
