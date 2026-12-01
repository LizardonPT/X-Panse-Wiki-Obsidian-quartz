---
tags: [workflow, weapons]
---
# Workflow — New Weapons and Abilities

**Player weapon**

1. `Create ▸ …` a `WeaponData` and assign a `WeaponBehaviour` (`ProjectileWeaponBehaviour` or `LaserWeaponBehaviour`; new behaviours require a new `WeaponBehaviour` subclass).
2. Put the `WeaponData` in a `WeaponManager` slot (or use `Ship Creator ▸ Player`).
3. Projectile: use a prefab with `Projectile`, register it in `ProjectilePool`, and set `hitMask` to the correct layers.
4. Check the UI (`AmmoUI`, `WeaponHeatUI`) and aiming lead (`TargetLockSystem` reads speed/range from the behaviour).

**Enemy weapon:** `GunData` + `GunController` (note: `MaxAmmo` > 0 is mandatory). See [[Two Weapon Systems]].

**Abilities:** `ShipBoost` and `PlayerShield` follow the component + serialized fields pattern.
