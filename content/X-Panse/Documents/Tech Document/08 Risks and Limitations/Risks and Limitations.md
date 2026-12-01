---
tags: [risks]
---
# Risks and Limitations

## Technical Debt
| Item                                                                                          | Impact                        | Suggestion                                                    |
| --------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------- |
| Two weapon systems ([[Two Weapon Systems]])                                                   | duplicated bugs               | unify                                                         |
| `PlayerHealth` and `LevelManager` with similar end-of-game logic (panel, `timeScale`, cursor) | duplication                   | base class / `GameStateService`                               |
| `GameTools.cs` ~3500 lines (God class)                                                        | hard to maintain              | split by window/file                                          |
| Tool writes private fields by string                                                          | silent breakage               | constants/`nameof`/tests                                      |
| Mix of PT/EN in names and comments                                                            | inconsistency                 | single convention                                             |
| Legacy `UnityEngine.UI.Text` (TMP already imported and unused)                                | inconsistency                 | migrate to TMP                                                |
| `Delete Later/` and `TutorialInfo/` folders in the project                                    | clutter, onboarding confusion | delete or archive                                             |
| Scripts organized by type (`Controllers`, `Managers`…) and not by system                      | hard to find a whole system   | follow the map in [[Systems and Communication]] or reorganize |

## Process
| Item | Impact | Suggestion                                                                   |
|---|---|---|
| Everyone commits to `main` (5 people) | conflicts in scenes/prefabs, broken `main` | short branches + PR, or `pull` rules and scene warnings                      |
| `unityyamlmerge` may not be configured on the machines (only in `.gitattributes`) | more conflicts in scenes and prefabs | configure on all computers ([[Version Control]])                             |
| Unused template packages (`ai.navigation`, `timeline`, `visualscripting`…) | slower import | remove, to be decided ([[Packages and Plugins]])                             |
| Source model files (`.blend`) outside the repository | loss of art work | store in a shared folder or in LFS (`.blend` is already in `.gitattributes`) |
| Duplicated assets (`FuelAndAmmo_Fill2.png` = `combustivelmeter.png`) and template junk (`TutorialInfo`) | confusion and unnecessary weight | delete duplicates and the `TutorialInfo` folder                              |
| Only informal playtests | feedback lost | formalize ([[Playtests and Feedback]])                                       |
| No owner for audio and UI | gaps | assign ([[Team and Responsibilities]])                                       |
| Weapon decision pending | technical debt | decide ([[Two Weapon Systems]])                                              |

## Systems to Watch
- **`Time.timeScale` + coroutines:** slowdowns die if the object is deactivated (fixed in `PlayerHealth`; review `LevelManager`).
- **Fake null in interfaces** (`IAimLockable`): use `IsAlive`.
- **hitMask:** `SetupLayers` does not include the asteroid layer; the tool adds, does not replace.
- **Name-based lookups in the tool** (`"Asteroid"`, `"Planet"`).

## Performance
`FindFirstObjectByType` already limited to 0.5 s in lock/prompt; watch for new uses in `Update`.

## Temporary / Incomplete (placeholders)
| Item | Status | What's Missing |
|---|---|---|
| **Meteor resource model** (`ResourcePickup`) | Placeholder | Final model from the artists; replace the resource prefab (Game Tools creates it in *Asteroid Setup*) |
| **Skybox** | Placeholder | Final skybox; apply in the scene's *Lighting Settings* |

> [!todo] Confirm whether there are more placeholders (sounds, UI, enemy models).

## Known Bugs
Reported by the team. The "Probable Cause" column comes from code analysis and **are hypotheses to be confirmed**, not diagnoses.

### B1 — Satellite trigger detects the player but does not give boost, sometimes
| | |
|---|---|
| **Where** | `SatelliteRingTrigger` → `SatelliteRing.OnZoneEntered` → `ShipBoost.Activate` |
| **Probable Causes** | 1) **Silent cooldown:** during `_cooldown` (5 s by default), entering again does nothing and gives no warning. With `_oneShot` enabled, the ring deactivates after the 1st time. 2) **Laser movement limit:** `LaserWeaponBehaviour` calls `SetMovementLimit(0, …)` while firing and `SetMovementLimit(1 - charge, …)` when charging; if using the laser, the speed limit may cancel the boost (the boost activates, but the ship does not gain speed). 3) **Passing through the trigger without detecting it:** the player ship's `RigidBody` does not set `collisionDetectionMode` (enemies use `ContinuousDynamic`, created by the tool); the zone is only `max(2, radius×0.25)` m deep, and with boost the ship may skip the trigger between two physics steps. 4) **Already inside the zone** when the cooldown ends: `OnTriggerEnter` only fires once (there is no `OnTriggerStay`). |
| **How to Confirm** | Add temporary log in `OnZoneEntered` (cooldown/one-shot/null boost) and in `ShipBoost.Activate`; test passing without firing the laser; test with `ContinuousDynamic` on the ship. |
| **Status** | Open |

### B2 — Enemies do not avoid colliding with each other or with the player
| | |
|---|---|
| **Where** | `AvoidObstaclesBehaviour`, `SeparationBehaviour`, `Flock`, `SteeringAgent` |
| **Probable Causes** | 1) **Obstacle mask:** `AvoidObstaclesBehaviour` only detects the layers in `_obstacleMask`, which Game Tools sets with **a single layer** (`1 << obstacle`). If the enemy and player layers are not there, it never sees them. 2) **Separation only within a `Flock`:** a `SteeringAgent` without a flock receives an empty `Neighbourhood`, so `SeparationBehaviour` returns zero; and even in a flock it only sees other agents, never the player. 3) **Vector sum:** steering sums weighted behaviors; the avoidance force (`normal × urgency`) can be dominated by the `Pursue` weight when the target is ahead. 4) **`SphereCast` starts inside colliders:** objects already overlapping the starting point are not detected. |
| **How to Confirm** | Check the mask in the enemy's `*_Avoid` asset and the enemy/player layers; test with their layer included; test one enemy inside a `Flock` and another outside; increase `AvoidWeight` in testing. |
| **Status** | Open |

## Parts Nobody Wants to Touch
> [!todo] The team did not indicate any. If one exists (for example, a fragile or very large class), record it here with the reason. Candidates by size: `GameTools.cs` (~3500 lines), `SpaceshipController` (~380 lines, 28 values), `TargetLockSystem` (~580 lines).

## Risks to Objectives
- Lack of automated tests → regressions.
- Knowledge concentrated in one person (see [[Team and Responsibilities]]).