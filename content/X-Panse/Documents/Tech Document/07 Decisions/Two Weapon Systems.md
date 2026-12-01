---
tags:
  - Decisions
---
# Two Weapon Systems (under review)
- **Context:** the player uses `WeaponManager`/`WeaponData`; enemies use `GunController`/`GunData`. `WeaponController` also exists. There is overlapping logic (firing, projectiles, ammunition, aiming).
- **Decision (de facto):** both systems coexist for historical reasons dating back to the prototype.
- **Rationale:** each originated for a different use case.
- **Alternatives:** unify around `WeaponBehaviour` (a single firing path).
- **Consequences:** duplication and bugs that affect only one side (e.g. `MaxAmmo == 0`). **Status: proposed unification pending.**

> [!todo] **Pending:** We have not yet decided whether to unify the systems or document the boundary between them. Revisit later.
