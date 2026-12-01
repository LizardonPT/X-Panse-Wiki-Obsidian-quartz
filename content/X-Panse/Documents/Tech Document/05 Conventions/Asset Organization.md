---
tags: [conventions, assets]
---
# Asset Organization

Proposed prefixes/suffixes:
| Type | Pattern | Example |
|---|---|---|
| Prefab | `Name` | `EnemyFighter` |
| ScriptableObject | `Type_Name` | `Weapon_Laser`, `State_Chase` |
| Material | `M_Name` | `M_AsteroidRock` |
| Texture | `T_Name_Suffix` | `T_Ship_Albedo` |
| Audio | `SFX_Name` / `MUS_Name` | `SFX_Laser` |
| Scene | `Level_NN` | `Level_01` |

Avoid duplicate assets: search by name before importing. Folders are described in [[Folders and Modules]].
