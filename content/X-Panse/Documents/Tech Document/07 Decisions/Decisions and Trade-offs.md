---
tags:
  - Decisions
reviewed: 2026-11-30
---
# Decisions and Trade-offs

For each important project decision: **the problem it causes** (verified in the code) and **why it remains**. The "Why it remains" column is the **probable** rationale, to be confirmed by the team (marked with `?`).

> [!question] Review
> Each "Why it remains" entry was inferred from the code. The team should correct any entries that do not reflect the actual reasons (see [[Documentation Maintenance]]).

## D1 — Game Tools writes private fields by name
- **Decision:** components keep `[SerializeField] private` fields; the tool writes to them by *string* (`EditorAssetUtility.SetInt(gun, "maxAmmo", …)`).
- **Problems:** renaming a field silently breaks the tool. This has already happened: enemies created by the tool had `MaxAmmo` set to 0 and never fired; the `ShipEngineAudioSource` class name did not match the file name; the `Projectile`'s `debugLogs` field was renamed.
- **Why it remains (?):** avoids exposing public *setters* solely for the editor and preserves encapsulation; creating a public configuration API would be more work for a prototype.
- **Mitigation:** `[FormerlySerializedAs]` and review the tool whenever a field is renamed (see [[Code and Naming Conventions]]).

## D2 — AI using FSM + steering with a weighted sum of vectors
- **Decision:** [[FSM with Steering]].
- **Problems:** the sum of forces does not guarantee "hard" behaviors: collision avoidance can lose out to target pursuit (see B2 in [[Risks and Limitations]]). The result depends on manually tuning weights.
- **Why it remains (?):** it is simple, everything is a ScriptableObject (designers can combine behaviors without code), and it produces natural movement with few building blocks.

## D3 — `Time.timeScale` for victory/defeat slow-motion
- **Decision:** slow down time using coroutines in `PlayerHealth` and `LevelManager` until `timeScale = 0`.
- **Problems:** the coroutine stops if the object running it is disabled (the defeat panel never appeared); several systems need to check `timeScale <= 0` (`AimAssist`, `TargetLockSystem`); the logic is duplicated in two scripts.
- **Why it remains (?):** provides a cheap dramatic effect without a game-state system.
- **Decision made:** only `LevelManager` handles the end of the game ([[Pending Migrations]], I7).

## D4 — Two weapon systems (player vs. enemies)
- **Decision:** [[Two Weapon Systems]] (open).
- **Problems:** duplicated logic (firing, projectiles, ammunition); `AmmoUI` reads `GunController` while `WeaponHeatUI` reads `WeaponManager`; fixes on one side do not reach the other.
- **Why it remains (?):** each originated for a different use case (player with heat, multiple slots, and lasers; enemies with ammunition and reloading).

## D5 — Static `All` lists and registries instead of searching the scene
- **Decision:** `ResourcePlanet.All`, `ResourcePickup.All`, `RadarTarget.All`, `AimLockRegistry.All`.
- **Problems:** static state survives between scenes and, if Unity's *domain reload* is disabled, also survives between Play Mode runs. Only `ResourcePlanetPrompt` resets itself (`RuntimeInitializeOnLoadMethod`); the other lists do not. Objects destroyed without `OnDisable` leave invalid entries.
- **Why it remains (?):** avoids calling `FindObjectsByType` every frame, which would be slower.

## D6 — `TargetLockSystem` creates itself at startup
- **Decision:** `RuntimeInitializeOnLoadMethod` creates the object if a ship and camera exist and the system does not already exist.
- **Problems:** hidden dependency (it does not appear in the scene); it is only created if `SpaceshipController` and `CameraFollow` exist; difficult to debug for someone who does not know about it.
- **Why it remains (?):** avoids having to place the system in every scene.

## D7 — Data stored in components instead of ScriptableObjects (player ship, asteroids, planets, resources)
- **Decision:** values are stored on the component itself.
- **Problems:** duplication (`Asteroid` and `AsteroidField` repeat fields); variants are harder to create; the player has 28 values in `SpaceshipController`, while enemies use `MovementProfile`.
- **Why it remains (?):** it was the fastest approach for the prototype and there is only one level.
- **Decision made:** migrate to ScriptableObjects by type of thing ([[Pending Migrations]], I2–I4).

## D8 — Asteroid pool shared by fragments and resources
- **Decision:** `AsteroidPool` serves `Asteroid`, fragments, and `ResourcePickup`.
- **Problems:** the name is misleading (resources are not asteroids) and it couples systems; changing the pool affects both.
- **Why it remains (?):** avoids creating a second, identical pool.

## D9 — Player Rigidbody without continuous collision detection
- **Decision:** `SpaceshipController` only sets `interpolation`; continuous collision detection (`ContinuousDynamic`) is set by the tool only for enemies.
- **Problems:** the fast-moving ship can pass through thin triggers (see B1).
- **Why it remains (?):** continuous detection is more expensive and has not been needed so far.

## D10 — No namespaces
- **Decision:** all scripts are in the global namespace.
- **Problems:** class names must be unique; there is a risk of conflicts with future packages.
- **Why it remains (?):** simplicity in a small project.
