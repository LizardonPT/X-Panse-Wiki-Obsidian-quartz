---
tags: [architecture, migrations]
reviewed: 2026-11-30
---
# Pending Migrations

List of work still required for the code to comply with the rules agreed by the team. Once migrated, each item should be removed from this list and added to [[Code Patterns]].

## Agreed rules, not yet migrated

These rules have been **agreed**, but are **not yet implemented in the code**: the current scripts must be migrated.

| # | Agreed rule | Status |
|---|---|---|
| I1 | Serialized fields use `_camelCase` | To migrate: 25 scripts (aiming, camera, player weapons, UIs, `SpaceshipController`, etc.). Use `[FormerlySerializedAs]` to preserve prefab values, and update Game Tools (writes fields by name). |
| I8 | **TextMeshPro everywhere** | To migrate: `HealthUI`, `RadarUI`, `WeaponHeatUI`, `ResourcePlanetPrompt`, `TargetLockSystem`. |
| I9 | **UI must always exist in a scene/prefab**, never be created in code | To migrate: `RadarUI`, `ResourcePlanetPrompt`, `TargetLockSystem`. |
| I14 | **`[Tooltip]` on every serialized field**, in Portuguese | To migrate: only 3 scripts use them (`AimAssist`, `CameraFollow`, editor tool); the other serialized fields do not have tooltips. |
| I15 | **`/// <summary>`** in Portuguese on methods, events and similar members (not on classes or members that already have `[Tooltip]`) | To migrate: currently there are only 2 `///` lines (in `CameraFollow`). |
| I16 | **Enums and structs should live alongside the systems that use them** | To migrate: move `FlightMode`, `ComparisonMode`, `RadarBlipStyle`, `StateContext`, `SteeringContext`, `Neighbourhood`, `TargetInfo`, `StateTransition` out of `Scripts/Enum` and `Scripts/Struct` (exact current locations to be confirmed). |
| I10 | Events use the **`On`** prefix (`OnDamaged`, `OnDied`, etc.) | To migrate: `Damaged`, `Died`, `Changed`, `HealthChanged`, `CountChanged`, `Delivered`, `Rejected`, `Started`, `Ended`. |
| I2–I4 | **Use ScriptableObjects for anything with variants or balanceable values**; references and runtime state remain in the component | Migrate by priority: 1) player ship (`SpaceshipController`, ~28 inline values); 2) asteroids (`Asteroid`/`AsteroidField` repeat fields); 3) planets and resources (later, as there is only 1 level). |
| I6 | **Use only the new Input System, with Project-Wide Actions**; read actions through `InputActionReference` (exception: Esc and cursor); *Active Input Handling* = Input System Package (New) | To migrate: use Project-Wide Actions (currently there is only an unused `"Player/Attack"` constant in `GunController`, plus references to action assets) and update `TargetLockSystem` (middle mouse button), `WeaponSlotInput` (mouse buttons), and the fallback E key in `ResourceDelivery`. |
| I7 | **`LevelManager` is solely responsible** for victory, defeat, restart and `timeScale`; `PlayerHealth` only emits `OnDied` | To migrate: remove `RestartLevel`, `ReturnToMainMenu`, cursor handling and coroutine from `PlayerHealth`; `MainMenu` keeps only its startup reset. |
| I12 | **Use a single `Game/...` root** in `CreateAssetMenu` (`Game/Weapons`, `Game/AI`, `Game/Ships`, `Game/Levels`) | To migrate: change the SO `menuName` values. |

> These rules are also listed in [[Code and Naming Conventions]].

## Observations without a decision (current state)

| # | Area | Observation |
|---|---|---|
| I1 | Serialized field names | 38 scripts use `_camelCase` (AI, resources, SOs, satellites, `ShipStats`); 25 use `camelCase` (aiming, camera, `GunController`, `WeaponManager`, UIs, `SpaceshipController`). `PlayerHealth` mixes both. |
| I2 | Player vs enemy data | Enemies store movement data in an SO (`MovementProfile`); the player's `SpaceshipController` has ~28 values directly in the component. |
| I3 | Asteroid data | `Asteroid` and `AsteroidField` repeat the same fields (fragments, spread, resources); `Asteroid` reads from its parent `AsteroidField` when present. No SO exists. |
| I4 | Resource/planet data | `ResourcePlanet`, `ResourceCollector`, `ResourceDelivery`, `SatelliteRing` store values in the component (not in SOs). |
| I5 | Weapon systems | Player: `WeaponManager` (SO). Enemies: `GunController` (`GunData`). `WeaponController` and `WeaponSlotInput` also exist for firing. `AmmoUI` reads `GunController`, while `WeaponHeatUI` reads `WeaponManager`. |
| I6 | Input | There are `InputActionReference` fields (`ShipInputAdapter`, `GunController`, `WeaponController`, `ResourceDelivery`) and direct `Mouse.current`/`Keyboard.current` reads (`TargetLockSystem`, `WeaponSlotInput`, `ShipInputAdapter` for Esc/click, `ResourceDelivery` fallback E key). |
| I7 | End of game | `PlayerHealth` and `LevelManager` duplicate `RestartLevel`, `ReturnToMainMenu`, cursor handling and the `timeScale` coroutine. `MainMenu` also resets `timeScale`. |
| I8 | UI text | `AmmoUI` and `ScoreUI` use TextMeshPro; `HealthUI`, `RadarUI`, `WeaponHeatUI`, `ResourcePlanetPrompt` and `TargetLockSystem` use `UnityEngine.UI.Text`. |
| I9 | UI created in code | `RadarUI`, `ResourcePlanetPrompt` and `TargetLockSystem` build canvases and text at runtime; the other UIs are in scenes. |
| I10 | Event names | `Damaged`, `Died`, `Changed`, `HealthChanged`, `CountChanged`, `Delivered` (no prefix) vs `OnScoreChanged`, `OnAmmoChanged`, `OnHeatChanged`, `OnSelectedWeaponChanged` (with `On`). |
| I11 | Automatic startup | Only `TargetLockSystem` creates itself (`RuntimeInitializeOnLoadMethod`); other systems must be in the scene. `AimPositioner` is the only one with a static `Instance`. |
| I12 | Creation menus | `CreateAssetMenu` uses 4 different roots: `Ships/...`, `ScriptableObjects/...`, `Weapons/...`, `Game/...`. |
| I13 | Script folders | Organized by type rather than system (see [[Folders and Modules]]). |
