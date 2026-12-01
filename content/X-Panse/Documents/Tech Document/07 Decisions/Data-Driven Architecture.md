---
tags:
  - Decisions
---
# Data-Driven Architecture (ScriptableObjects)
- **Context:** multiple types of weapons, AI states, ships, and levels; designers need to iterate without code changes.
- **Decision:** values and behaviors are pluggable through ScriptableObjects (`WeaponData`+`WeaponBehaviour`, `AIState`, `BehaviourProfile`, `LevelConfig`…).
- **Rationale:** faster iteration, reuse, less code per variant, and easier merging than scenes.
- **Rejected alternatives:** `enum` + `switch` by type (rigid); hardcoded values.
- **Consequences:** many assets to manage; references can break if fields are renamed (use `FormerlySerializedAs`).
