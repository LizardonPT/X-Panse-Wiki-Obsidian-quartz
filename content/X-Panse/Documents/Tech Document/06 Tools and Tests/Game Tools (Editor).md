---
tags: [tools]
---
# Game Tools (Editor)

Menu: **Tools ▸ Game Tools** (`GameToolsWindow`). Three tabs:

| Tab | Purpose |
|---|---|
| **Ship Creator** | Sub-tabs: *Enemy, Player, Satellite, Scene, Systems*. Creates prefabs, configures weapons/pools/layers, and instantiates them in the scene. |
| **Asteroid Setup** | Pool, fragments, resources, `AsteroidField`, and linking to existing asteroids. |
| **Planet Setup** | Configures `ResourcePlanet`, delivery, and prompts. |

## How it works
- Defines data (`EnemyDataSettings`, etc.) and **writes private `[SerializeField]` fields by name** (`EditorAssetUtility.SetInt/SetFloat…`).
- Creates base prefabs (`ShipPrefabUtility.CreateBasePrefab`) and applies layers recursively.
- `CreatePool`: **adds** the layers to the projectile prefab's `hitMask` (it does not replace them).
- Satellite: generates a `RingZone` child (BoxCollider trigger + `SatelliteRingTrigger`).

## Limitations
See [[Risks and Limitations]]: string-based coupling, a ~3,500-line file, and name-based filters (`"Asteroid"`, `"Planet"`).
