# W3D models with Blender

The bundled add-on `tools/io_mesh_w3d_v0.7.2.zip` is the **OpenSAGE Blender plugin** (Import/Export Westwood W3D Format).
It reads and writes `.w3d` (Generals / Zero Hour, BFME) and `.w3x` (C&C3 and later).
Upstream project and newer versions: https://github.com/OpenSAGE/OpenSAGE.BlenderPlugin

## Install the add-on

1. Do **not** unzip it.
2. Blender 4.2 or newer: drag the zip into Blender or use *Edit > Preferences > Get Extensions / Add-ons > Install from Disk*.
   Older Blender: *Edit > Preferences > Add-ons > Install…* and select the zip.
3. Enable **Import-Export: Import/Export Westwood W3D Format (.w3d/.w3x)**.
4. Menus appear under *File > Import / Export > Westwood W3D (.w3d/.w3x)*.

If this bundled version fails on a very new Blender release, get the latest release from the upstream repository.

## Import an original model

1. Extract the model from `W3DZH.big` (`Art\W3D\...`) and its textures from `TexturesZH.big` (`Art\Textures\...`) into one working folder.
2. *File > Import > Westwood W3D* and pick the `.w3d`. Textures are found if they are in the same folder.
3. Many units are split into several files: a skeleton/hierarchy (`*_SKL` or shared skeleton), meshes, and separate animation files. Import the base model first, then animations onto it.

## Make or edit a model

- Keep the **bone / sub-object names** that the INI references (turrets, barrels, muzzle flash points, wheels, tread bones …). Open the unit's `Draw` module in the INI to see which names it expects (for example `TurretName`, `WeaponFireFXBone`, `WeaponMuzzleFlash`).
- Keep names short: W3D stores object names in fixed short fields (16 characters for mesh/bone names). Long names get cut or fail.
- Scale: match an imported original unit of similar size instead of guessing units.
- Textures: power-of-two sizes (256, 512, 1024) as `.dds` or `.tga`, named in plain ASCII.
- Use the add-on's object properties panel to set W3D-specific options (object type, materials/shaders, collision boxes, hidden/two-sided flags).
- Damaged states: make extra meshes or extra files (e.g. `MyHvyTank_D`) and map them in the INI `ConditionState = DAMAGED / REALLYDAMAGED`.

## Export

1. Select what to export, *File > Export > Westwood W3D*, format **W3D** for Zero Hour.
2. Choose the mode the unit needs (full hierarchical model, hierarchy only, animation only, or simple mesh) – match how the original unit was split.
3. Name the file exactly as the INI `Model =` value (without extension), max ~16 characters.
4. Put it in `Art\W3D\` and its textures in `Art\Textures\` of the mod, then test in W3D Viewer and in game.

## Checklist when a model is invisible or crashes the game

- File name and `Model =` name match exactly (no extension in the INI).
- Bone names the INI expects exist in the export.
- Textures exist in `Art\Textures\` and the names match the material.
- The export mode matches how the INI loads it (animation files need the right skeleton).
- Try the original unit's INI with only the model swapped to isolate the problem.
