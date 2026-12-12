---
name: generals-zero-hour-modding
description: Create and debug mods for Command & Conquer Generals Zero Hour (SAGE engine) - INI editing for units, weapons, armor, upgrades and command buttons, BIG archive packaging, CSF text strings, and W3D/W3X 3D models through Blender with the bundled io_mesh_w3d add-on. Use when the user asks to make, change, balance, package, install or fix a Generals or Zero Hour mod, unit, weapon, model or crash.
---

# Generals Zero Hour Modding

This skill helps you build mods for **Command & Conquer: Generals – Zero Hour** (patch 1.04, SAGE engine).
Most mod work is plain-text INI editing; 3D work uses Blender with the W3D add-on in `tools/`.

## How to work

1. **Clarify the goal** in one short exchange if it is unclear: new unit, rebalance, new weapon, new model, new general, map-only change, or a crash fix. Ask which faction / general and whether the mod must stay online-compatible (any INI change breaks multiplayer sync with unmodded players).
2. **Find the original definitions first.** Never invent object, weapon or FX names. Ask the user to extract the relevant file from `INIZH.big` (with FinalBIG or OS Big Editor) and paste or attach it, then base every change on the real names in that file.
3. **Change the minimum.** Clone an existing object instead of writing one from scratch; keep every `End` balanced; keep module tags (`ModuleTag_XX`) unique inside one object.
4. **Give complete, copy-ready blocks** with the file path they belong in (for example `Data\INI\Object\AmericaVehicle.ini`) and say exactly what was changed.
5. **Explain how to install and test** (see "Installing a mod") and what to check if the game crashes (see `references/troubleshooting.md`).

## Game data layout (Zero Hour)

| Archive (game folder) | Contains |
|---|---|
| `INIZH.big` | `Data\INI\...` – all gameplay definitions |
| `W3DZH.big` | `Art\W3D\...` – models (`.w3d`) |
| `TexturesZH.big` | `Art\Textures\...` – textures (`.dds` / `.tga`) |
| `EnglishZH.big` (or your language) | `Data\English\generals.csf` – in-game text, plus voice/UI |
| `AudioZH.big`, `SpeechZH.big` … | sounds and voices |

Key INI files inside `Data\INI\`:

- `Object\*.ini` – units, buildings, projectiles (one `Object Name … End` block each)
- `Weapon.ini`, `Armor.ini`, `Locomotor.ini`, `Upgrade.ini`, `Science.ini`
- `CommandSet.ini` (which buttons a unit/building shows) and `CommandButton.ini` (what each button does)
- `FXList.ini`, `ObjectCreationList.ini`, `ParticleSystem.ini` – effects
- `PlayerTemplate.ini` – factions/generals; `GameData.ini` – global rules
- `Default\*.ini` – default values loaded before the normal files

Full syntax notes and examples: `references/ini-reference.md`.

## Common tasks (short recipes)

**Rebalance a unit** – edit its `Object` block: `BuildCost`, `BuildTime`, `Body = ActiveBody … MaxHealth`, `VisionRange`, its `Locomotor` speed, or the numbers of its weapon in `Weapon.ini` (`PrimaryDamage`, `AttackRange`, `DelayBetweenShots`, `ClipSize`, `ClipReloadTime`).

**Add a new unit (clone)**
1. Copy the whole `Object` block of a similar unit, give it a new unique name.
2. Change stats, weapon set, `DisplayName = OBJECT:NewName` and the model names if it has a new model.
3. Add a `CommandButton` with `Command = UNIT_BUILD`, `Object = NewName`, a `TextLabel`, `ButtonImage` and `DescriptLabel`.
4. Put that button into a free slot of the factory's `CommandSet`.
5. Add the text labels to `generals.csf` (or the unit shows `MISSING:` text).

**New weapon** – clone a `Weapon … End` block in `Weapon.ini`, rename it, then reference it from the unit's `WeaponSet` (`Weapon = PRIMARY NewWeaponName`). Projectiles are separate `Object` blocks named in `ProjectileObject`.

**New model** – follow `references/w3d-blender-workflow.md` (Blender + `tools/io_mesh_w3d_v0.7.2.zip`), then point the unit's `Draw` module (`Model = …`, `ConditionState`) to the new W3D name.

## Installing a mod

- **Quick test (loose files):** place edited files in the game folder keeping the same path, e.g. `<Zero Hour folder>\Data\INI\Weapon.ini`. Loose files override the contents of the `.big` archives.
- **Release:** pack the mod's folders (`Data\`, `Art\` …) into one `.big` with FinalBIG / OS Big Editor. Modders often prefix the name (for example `!MyMod.big`) to control load order – test that your files actually win over the originals.
- **Keep it switchable:** never overwrite the original `.big` files. Back up the game folder or use a launcher / `-mod` style setup so the user can return to the unmodded game.
- After any INI change, both players need the same files to play together online or on LAN.

## Tools to recommend

- **FinalBIG** or **OS Big Editor** – open/extract/create `.big` archives and edit INI inside them
- **Blender** + bundled **io_mesh_w3d** add-on – import/export `.w3d` / `.w3x` models
- **W3D Viewer** – preview models and animations
- **WorldBuilder** (ships with the game) – maps, scripts, map-only object tweaks via `map.ini`
- A CSF editor (or FinalBIG's string editor) – edit `generals.csf`
- A text editor with INI syntax highlighting (VS Code, Notepad++)

## When something breaks

Read `references/troubleshooting.md`. First ask the user for the newest `ReleaseCrashInfo.txt` from
`Documents\Command and Conquer Generals Zero Hour Data\` and the last INI change they made.

## Bundled files

- `references/ini-reference.md` – INI syntax, common modules and fields, example blocks
- `references/w3d-blender-workflow.md` – installing the add-on and the model import/export workflow
- `references/troubleshooting.md` – crashes, missing text, invisible units, load-order problems
- `tools/io_mesh_w3d_v0.7.2.zip` – the OpenSAGE Blender W3D add-on (LGPL-3.0, see `tools/README.md`)
