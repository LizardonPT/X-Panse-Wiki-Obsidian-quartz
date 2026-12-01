---
tags: [workflow, design]
---
# Changing Gameplay Values and Balancing

Balancing is currently done **directly in the Inspector and ScriptableObjects**. Everything that can be balanced must live in **ScriptableObjects** or serialized fields — never hardcoded.

| I want to adjust… | Where |
|---|---|
| Health / shield | `ShipStats`, `PlayerShield` |
| Speed/turning | `MovementProfile`, `SpaceshipController` |
| Damage, fire rate, range, heat, ammo | `WeaponData`, `GunData`, behaviours |
| AI aggression | weights in `BehaviourProfile`, thresholds in `StateCondition` |
| Level difficulty | `LevelScore`, `ResourcePlanet.capacity`, `AsteroidField` |

Process: change **one** value → test → record the change (note/commit) → playtest ([[Playtests and Feedback]]). You can use *Play Mode* + "Copy/Paste Component Values" to avoid losing tweaks.
