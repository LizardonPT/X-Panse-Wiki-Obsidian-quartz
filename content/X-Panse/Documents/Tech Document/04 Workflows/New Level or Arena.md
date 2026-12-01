---
tags: [workflow]
---
# Workflow — New Level / Arena

> Current state: there is 1 level (+ menu). This workflow is for creating future levels.

1. Duplicate an existing level scene.
2. Create a `LevelConfig` (`Create ▸ Game ▸ Level Config`) and set `LevelScore`.
3. In `LevelManager`, assign `LevelConfig`, `ScoreManager`, victory panel, behaviours to disable, and menu scene.
4. **Asteroids:** `Game Tools ▸ Asteroid Setup` (pool, fragments, resources, `AsteroidField`).
5. **Planets:** `Game Tools ▸ Planet Setup` (`ResourcePlanet`, capacity, delivery radius).
6. **Satellites/enemies/player:** use `Ship Creator`.
7. Add the scene to *Build Settings* (and set the menu's `sceneToLoad`).
8. Check that `LevelScore` is achievable with the available resources (total planet capacity × value per delivery).
