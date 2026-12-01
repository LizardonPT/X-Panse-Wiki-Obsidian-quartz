---
tags: [workflow]
---
# Workflow — New Enemy

1. **Model** ready (see [[3D Assets and Animations]]).
2. `Tools ▸ Game Tools ▸ Ship Creator ▸ Enemy`: choose the model and configure `EnemyDataSettings` (health, **maximum ammo, reload time**, weapon, speed) → *Create*.
3. **Behaviour:** assign the initial `AIState` in `AIFSM` and a `BehaviourProfile`; create new states/conditions as SOs (`Create ▸ Ships ▸ AI`).
4. **Layers/hitMask:** make sure the enemy's layer is included in the projectile's `hitMask` (the tool adds it; it does not replace existing layers).
5. **Scene:** add it through `Ship Creator ▸ Scene` (spawn) or drag the prefab into the scene.
6. **Validate:** use the checklist in [[Testing and Validation]] (does it fire? die? attack the player? appear on the radar?).
7. Commit following [[Submitting Changes]].
