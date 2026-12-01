---
tags: [architecture, flow]
---
# Main Game Flow (Technical Overview)

1. **Main menu** (`MainMenu`) — `PlayGame()` resets `Time.timeScale = 1` and loads the scene configured in `sceneToLoad`.
2. **Game scene startup**
   - `LevelManager.Start()` resets `timeScale` and validates `LevelConfig` and `ScoreManager`.
   - `TargetLockSystem` and `AimAssist` are created automatically (`RuntimeInitializeOnLoadMethod`) if the scene contains `SpaceshipController` + `CameraFollow`.
   - Pools (`ProjectilePool`, `AsteroidPool`) prepare their objects.
3. **Gameplay loop**
   - Input → `SpaceshipController` (movement) and `WeaponManager` (firing/weapon selection).
   - Aiming: `AimPositioner` calculates the actual barrel ray; `AimAssist`/`TargetLockSystem` adjust aim and calculate lead (`LeadSolver`).
   - Damage: projectiles/lasers → `IDamageable` (`EnemyHealth`, `PlayerHealth`, `Asteroid`).
   - Destroyed asteroid → fragments (`AsteroidField` defines generations) + `ResourcePickup`.
   - `ResourceCollector` picks up and tows resources (cable) → `ResourceDelivery` (key **E**) sends them to `ResourcePlanet`.
   - Delivery increases the score (`ScoreManager`).
4. **End of game**
   - **Victory:** `ScoreManager.OnScoreChanged` → `LevelManager.CheckLevelCompletion` → panel + disables behaviours + slows down `timeScale` (coroutine).
   - **Defeat:** `PlayerHealth.Die()` → `DefeatSequence` → panel + `timeScale = 0`.
   - `RestartLevel()` / `ReturnToMainMenu()` reset `timeScale = 1` and reload the scene.

> [!warning] `Time.timeScale`
> Victory and defeat slow down time using coroutines. A coroutine stops if the GameObject running it is disabled — see [[Risks and Limitations]].
