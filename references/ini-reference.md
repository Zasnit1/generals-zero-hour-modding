# INI reference for Zero Hour modding

The SAGE engine reads INI files as blocks: `BlockType Name` … `End`. Nested modules also close with `End`.
Comments start with `;` or `//`. Names are case-sensitive in practice – copy them exactly.

> Always start from the real definition extracted from `INIZH.big`. The examples below are trimmed
> illustrations of the structure, not complete game definitions.

## Object (unit / building / projectile)

```ini
Object MyMod_HeavyTank
  ; --- Art ---
  Draw = W3DTankDraw ModuleTag_01
    ConditionState = NONE
      Model = MyHvyTank        ; W3D file name without extension
    End
    ConditionState = REALLYDAMAGED
      Model = MyHvyTank_D
    End
    TrackMarks = EXTnkTrack.tga
  End

  ; --- Design ---
  DisplayName     = OBJECT:MyMod_HeavyTank   ; label in generals.csf
  Side            = America
  EditorSorting   = VEHICLE
  BuildCost       = 1200
  BuildTime       = 15.0                     ; seconds
  VisionRange     = 150
  ShroudClearingRange = 300
  CommandSet      = MyMod_HeavyTankCommandSet

  Prerequisites
    Object = AmericaWarFactory
  End

  WeaponSet
    Conditions = None
    Weapon = PRIMARY MyMod_HeavyTankGun
  End

  ArmorSet
    Conditions = None
    Armor      = TankArmor
    DamageFX   = TankDamageFX
  End

  ; --- Engineering ---
  KindOf = PRELOAD SELECTABLE CAN_ATTACK ATTACK_NEEDS_LINE_OF_SIGHT VEHICLE SCORE

  Body = ActiveBody ModuleTag_02
    MaxHealth     = 600.0
    InitialHealth = 600.0
  End

  Locomotor = SET_NORMAL CrusaderLocomotor

  Behavior = AIUpdateInterface ModuleTag_03
    Turret
      TurretTurnRate = 120
      ControlledWeaponSlots = PRIMARY
    End
  End

  Behavior = PhysicsBehavior ModuleTag_04
    Mass = 50.0
  End

  Geometry = BOX
  GeometryMajorRadius = 12.0
  GeometryMinorRadius = 8.0
  GeometryHeight      = 10.0
  GeometryIsSmall     = No
End
```

Rules:
- Every module (`Draw`, `Body`, `Behavior`, …) needs a tag unique **inside this object** (`ModuleTag_01`, `ModuleTag_02` …).
- To change an existing object without copying it all, Zero Hour supports `ObjectReskin NewName OldName` (same logic, new art) – useful for skins.
- `ChildObject NewName ParentName` inherits from a parent and lets you override fields; overriding modules requires `ReplaceModule` / `AddModule` / `RemoveModule` blocks. Use it carefully and test.

## Weapon

```ini
Weapon MyMod_HeavyTankGun
  PrimaryDamage       = 70.0
  PrimaryDamageRadius = 5.0
  AttackRange         = 170.0
  DamageType          = ARMOR_PIERCING
  DeathType           = NORMAL
  WeaponSpeed         = 400
  ProjectileObject    = GenericTankShell
  FireFX              = WeaponFX_GenericTankGunNoTracer
  ProjectileDetonationFX = WeaponFX_GenericTankShellDetonation
  RadiusDamageAffects = ENEMIES NEUTRALS
  DelayBetweenShots   = 2000      ; milliseconds
  ClipSize            = 0         ; 0 = no clip
  ClipReloadTime      = 0
  AutoReloadsClip     = Yes
End
```

Damage vs targets is multiplied by the target's `Armor` entry in `Armor.ini`:

```ini
Armor TankArmor
  Armor = DEFAULT        100%
  Armor = SMALL_ARMS      25%
  Armor = ARMOR_PIERCING 100%
End
```

## Command buttons and sets

```ini
; CommandButton.ini
CommandButton Command_ConstructMyMod_HeavyTank
  Command       = UNIT_BUILD
  Object        = MyMod_HeavyTank
  TextLabel     = CONTROLBAR:ConstructMyMod_HeavyTank
  ButtonImage   = SACrusader          ; existing image name from MappedImages
  ButtonBorderType = BUILD
  DescriptLabel = CONTROLBAR:ToolTipMyMod_HeavyTank
End

; CommandSet.ini – add the button to a free slot of the factory's set
CommandSet AmericaWarFactoryCommandSet
  1  = Command_ConstructAmericaTankCrusader
  ...
  9  = Command_ConstructMyMod_HeavyTank
End
```

Other common `Command =` values: `PLAYER_UPGRADE`, `OBJECT_UPGRADE`, `SPECIAL_POWER`, `FIRE_WEAPON`, `DOZER_CONSTRUCT`, `PURCHASE_SCIENCE`, `STOP`, `SELL`.

## Upgrades

```ini
; Upgrade.ini
Upgrade Upgrade_MyMod_HeavyArmor
  Type          = PLAYER          ; or OBJECT
  BuildTime     = 30.0
  BuildCost     = 1500
  ButtonImage   = SSComposite
End
```

Apply it inside an object with an upgrade behavior, for example:

```ini
Behavior = ArmorUpgrade ModuleTag_10
  TriggeredBy = Upgrade_MyMod_HeavyArmor
End
```

(then define `ArmorSet` with `Conditions = PLAYER_UPGRADE`).

## Text strings (generals.csf)

Each label (`OBJECT:…`, `CONTROLBAR:…`) must exist in `Data\English\generals.csf`, otherwise the game shows `MISSING: 'LABEL'`.
Edit the CSF with a CSF editor; keep the original file as a backup.

## Map-only changes

For a single map, put INI overrides in `map.ini` next to the `.map` file (WorldBuilder maps). This avoids touching the global game files and is a good way to prototype.
