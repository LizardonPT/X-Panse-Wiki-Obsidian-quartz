---
tags: [architecture, patterns]
reviewed: 2026-11-29
---
# Code Patterns

Only rules that the **code already follows** (verified in the scripts) are listed here. Anything that is not yet a rule but should be is in [[Pending Migrations]] and only moves here once the team has decided.

## P1 — Behaviour data lives in ScriptableObjects

- **Ship health:** `ShipStats` (read by `PlayerHealth` and `EnemyHealth`).
- **Enemy movement:** `MovementProfile` (read by `ShipMovementVelocity`).
- **AI:** `AIState`, `BehaviourProfile`, all `StateCondition` and all `SteeringBehaviour` assets are ScriptableObjects.
- **Player weapons:** `WeaponData` + `WeaponBehaviour` (`ProjectileWeaponBehaviour`, `LaserWeaponBehaviour`).
- **Enemy weapons:** `GunData`.
- **Level:** `LevelConfig` (points required to win).

> A new behaviour type (weapon, condition, steering) must be created as a **new ScriptableObject subclass** of the abstract base, never using `if`/`switch` by type.

## P2 — Strategy through an abstract base class

Three families use the same design: an abstract ScriptableObject base + concrete subclasses.

| Base | Method | Subclasses |
|---|---|---|
| `SteeringBehaviour` | `Calculate(in SteeringContext)` | Pursue, Flee, Evade, Orbit, Wander, AimLead, AvoidObstacles, Separation, Alignment, Cohesion |
| `StateCondition` | `Evaluate(in StateContext)` | TargetDistance, TargetAngle, Health, AimedAt, RecentlyDamaged, StateTimeUp, RandomChance |
| `WeaponBehaviour` | `StartFiring / StopFiring / Tick` | Projectile, Laser |

Contexts (`SteeringContext`, `StateContext`) are passed by `in` and are `struct`s to avoid per-frame memory allocations.

## P3 — ScriptableObjects are read-only

Fields are `[SerializeField] private` and exposed through `=>` properties without `set`. No ScriptableObject is modified at runtime.

## P4 — Damage always goes through `IDamageable`

Damage sources (`Projectile`, `LaserBeam`) look for `GetComponentInParent<IDamageable>()` and call `TakeDamage`. Damage receivers (`PlayerHealth`, `EnemyHealth`, `Asteroid`) implement the interface, including the `Damaged` event. What a projectile or laser **can** hit is defined by a `LayerMask hitMask`.

## P5 — Target locking through an interface + registry

- Lockable targets implement `IAimLockable` (`AimLockTarget`, `RadarTarget`).
- They register with `AimLockRegistry` in `OnEnable` and unregister in `OnDisable`.
- `TargetLockSystem` only knows the interface, not the concrete types.

## P6 — Static `All` lists for finding objects

`ResourcePlanet.All`, `ResourcePickup.All`, `RadarTarget.All` and `AimLockRegistry.All` follow the same pattern: add in `OnEnable`, remove in `OnDisable`. This avoids `FindObjectsByType`. Other systems use serialized references, `GetComponent` or (in a few cases) throttled `FindFirstObjectByType`.

## P7 — Dedicated pools for frequently spawned and destroyed objects

`ProjectilePool` and `AsteroidPool` (the latter also serves fragments and `ResourcePickup`). Pooled objects receive their pool through `SetPool(...)` and return to it; they never call `Destroy`.

## P8 — AI chain with `RequireComponent`

`AIFSM` → `SteeringAgent` → `ShipMovementVelocity` → `Rigidbody`, each link using `[RequireComponent]` for the next.

- **FSM** chooses the state and profile.
- **SteeringAgent** combines weighted behaviours.
- **ShipMovementVelocity** applies movement.

## P9 — Notifications through C# events

State and progress are announced through `event Action<...>` (not direct references between systems): `Damaged`, `Died`, `HealthChanged`, `OnScoreChanged`, `CountChanged`, `Delivered`, etc. Subscribers subscribe in `OnEnable` and unsubscribe in `OnDisable`. (`UnityEvent` only appears in `SatelliteRing`.)

## P10 — Input through the new Input System

All code uses `UnityEngine.InputSystem`; never the old `Input` API.

## P11 — No namespaces

All scripts are in the global namespace. Therefore, class names must be unique across the entire project.

## P12 — Editor tool writes fields by name

Game Tools creates prefabs and configures components by writing private `[SerializeField]` fields **by string**. Renaming one of these fields requires updating the tool. See [[Game Tools (Editor)]].

## Maintaining this note

When creating a new system, check whether it fits these patterns. If it intentionally deviates from a pattern, record the reason in an ADR (see [[ADR Template]]).
