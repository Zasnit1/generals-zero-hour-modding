# Troubleshooting Zero Hour mods

## The game crashes on start ("Serious Error" / Release Crash)

The game stops while loading INI files and shows little detail.

1. Open the newest `ReleaseCrashInfo.txt` in `Documents\Command and Conquer Generals Zero Hour Data\`. It often names the INI file, line or object that failed.
2. Undo the last change and add it back in small steps.
3. Check the usual causes:
   - a missing or extra `End` (every block and nested module closes with `End`)
   - a name that does not exist (weapon, object, FX, locomotor, armor, upgrade, command button) – usually a typo or wrong case
   - the same object/weapon name defined twice
   - a duplicate `ModuleTag_XX` inside one object
   - a field that does not belong to that module, or a wrong value type (text where a number is expected)
   - a percentage written without `%` in `Armor.ini`

## The game starts but my changes do nothing

- Loose files must keep the exact original path (`Data\INI\Object\…`).
- Another `.big` (from another mod) may be overriding yours – remove other mods and test again.
- Load order of `.big` files depends on their names; rename the mod archive and test which file wins.
- Some values live in `Data\INI\Default\…` or in `GameData.ini` and are overwritten later.

## "MISSING: 'OBJECT:…'" text in game

The label is not in `generals.csf`. Add it with a CSF editor, or point `DisplayName` / `TextLabel` to an existing label.

## Unit is invisible, white, or pink

- Model file name does not match `Model =`.
- Texture missing or wrong name – white/pink surfaces usually mean a texture was not found.
- Model exported with the wrong mode or without the skeleton it needs.
See `w3d-blender-workflow.md`.

## Build button missing

- The `CommandButton` is not placed in the factory's `CommandSet`, or the slot number is already used.
- `Prerequisites` are not met (needed building or science).
- `Side` of the object does not match the faction, or the general uses a different factory command set (each general has its own copies, e.g. `AirF_`, `Lazr_`, `SupW_` prefixes for USA generals).

## Online / LAN mismatch

Any INI difference between players causes a mismatch or desync. Every player must run the identical mod files.
