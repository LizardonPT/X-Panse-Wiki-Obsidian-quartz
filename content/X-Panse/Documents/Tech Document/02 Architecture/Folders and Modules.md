---
tags: [architecture, folders]
---
# Folders and Modules

Actual `Assets/` structure (up to 3 levels):

```text
Assets/
  Art/
    Animations/
    Materials/ (Table/)
    Models/
    Textures/ (Radar/)
  Delete Later/        ← temporary clutter; see Risks
  Editor/              ← Game Tools (editor scripts)
  Prefabs/
    Asteroids/
    Enemies/ (Data/)
    Player/  (Data/)
  SFX/
    Engine/  Explosions/  Hits/  Reloads/  Shots/
  Scenes/
  Scripts/
    Controllers/       ship, camera, input, aiming
    Enum/
    Interfaces/        IDamageable, IAimLockable…
    Managers/          ScoreManager, LevelManager…
    Menus/
    Projectiles/       Projectile, pools, LaserBeam
    ScriptableObject/
      Enemies/  Guns/  Levels/
    Shader/
    Struct/
    UI/
    Weapons/
      Behaviours/      ProjectileWeaponBehaviour, LaserWeaponBehaviour
      Core/            WeaponManager, Weapon, WeaponData
  Settings/            URP configuration
  TextMesh Pro/        imported TMP resources
  TutorialInfo/        remaining Unity template content (can be deleted)
  UI/
    AimUI/ BoostUI/ ChatBallons/ FuelAndAmmo/ HPUI/ OverheatingUI/
```

## How it is organised

- **Scripts are organised by type**, not by feature (`Controllers`, `Managers`, `Interfaces`, etc.). To find a *system* (e.g. AI or resources), use [[Systems and Communication]] rather than searching for a folder.
- **ScriptableObject data:** classes are in `Scripts/ScriptableObject/`; prefab data assets are in `Prefabs/Enemies/Data` and `Prefabs/Player/Data`.
- **Art** (`Art/`) and **UI** (`UI/`, HUD sprites and icons) are separate from scripts.
- **Audio** lives in `SFX/`, organised by sound type (engine, explosions, hits, reloads, shots).
- **Editor:** everything using `UnityEditor` is in `Assets/Editor/` (`GameTools.cs`, `GameToolsShared.cs`).

## Notes

> [!warning] Folders to clean up
> - `Delete Later/`: see [[Risks and Limitations]].
> - `TutorialInfo/`: comes from the Unity template; it is not part of the game and can be deleted.
> - `Scripts/Shader/` mixes shaders with scripts; consider moving it to `Art/`.
> - There are no subfolders inside `Scenes/` (currently 1 level + menu).
