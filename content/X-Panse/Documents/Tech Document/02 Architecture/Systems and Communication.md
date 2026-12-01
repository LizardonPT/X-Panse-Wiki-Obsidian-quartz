---
tags: [architecture, systems]
---
# Systems and Communication

We do not list classes individually: we describe **subsystems**, what they do and how they communicate.

## 1. Player ship

- **Core:** `SpaceshipController` (`FlightMode` modes: *FreeReticle* and *DirectNose*), `ShipInputAdapter` (connects Input System → ship), `ShipBoost` + `CameraBoostEffect`.
- **Health/shield:** `PlayerHealth` (+ `ShipStats`), `PlayerShield`, `HitFlash`, UI: `HealthUI`.
- **Camera:** `CameraFollow` (follows the ship; `FocusTarget` rotates the camera towards the locked target while keeping the ship on screen).

## 2. Weapons

- `WeaponManager` manages `WeaponData` (ScriptableObject) slots → runtime `Weapon` instances with pluggable `WeaponBehaviour`: `ProjectileWeaponBehaviour`, `LaserWeaponBehaviour` (uses `LaserBeam`).
- `ProjectilePool` + `Projectile` (`hitMask` defines what can be hit).
- `WeaponSlotInput` (keys/wheel) → `WeaponManager`. UI: `AmmoUI`, `WeaponHeatUI`.
- **Enemies** use `GunController`/`GunData` + `AIGunTrigger`. → [[Two Weapon Systems]]

## 3. Aiming and target locking

- `IAimLockable` + `AimLockRegistry` (lockable targets: `RadarTarget`, `AimLockTarget`).
- `TargetLockSystem` (middle mouse button): selects a target, draws UI and calculates lead with `LeadSolver`.
- `AimPositioner` (actual barrel ray, crosshair), `AimAssist`, `GunAimer`.

## 4. Enemy AI

```mermaid
flowchart LR
  FSM[AIFSM] -- chooses --> State[AIState SO]
  State --> Profile[BehaviourProfile SO]
  Profile --> B[SteeringBehaviour SOs + weights]
  B --> Agent[SteeringAgent]
  Agent --> Move[ShipMovementVelocity]
  Flock[Flock] --> Agent
  Cond[StateCondition SOs] --> FSM
```

- **FSM:** `AIFSM` evaluates `StateTransition` (condition → next state) using a `StateContext` (distance, angle, health, time since damage, etc.).
- **Conditions:** `TargetDistance`, `TargetAngle`, `Health`, `AimedAt`, `RecentlyDamaged`, `StateTimeUp`, `RandomChance`.
- **Steering:** Pursue, Flee, Evade, Orbit, Wander, AimLead, AvoidObstacles, Separation/Alignment/Cohesion (flocking through `Flock` + `Neighbourhood`).
- Data: `MovementProfile` (speeds), `EnemyHealth`.

## 5. Resources, asteroids and planets

`AsteroidField` (config) + `AsteroidPool` + `Asteroid` → fragments and `ResourcePickup` → `ResourceCollector` (physical cable) → `ResourceDelivery` → `ResourcePlanet` (capacity/progress); UI: `ResourcePlanetPrompt`. `SatelliteRing` + `SatelliteRingTrigger` = satellite interaction zone/object.

## 6. Progression and UI

`ScoreManager` (`OnScoreChanged` event) → `LevelManager` (`LevelConfig.LevelScore`) → panels. `ScoreUI`, `RadarUI` (`RadarBlip`, `RadarBlipStyle`), `MainMenu`.

## 7. Editor tools

`GameToolsWindow` — see [[Game Tools (Editor)]].

## Dependency matrix (who talks to whom)

| From → To | Mechanism |
|---|---|
| Weapons → targets | `IDamageable.TakeDamage` |
| Targets → AI | `EnemyHealth.Damaged` event |
| Aiming → UI/camera | `IAimLockable`, `CameraFollow.FocusTarget` |
| Score → Level | `OnScoreChanged` event |
| Resources → Planet | `Reserve` / `Receive` / `Accept` |
| Editor → runtime | `[SerializeField]` fields written by name through `SerializedObject` |

> [!warning] Name-based coupling
> The editor tool writes private fields **by string**. Renaming a `[SerializeField]` without updating the tool silently breaks it. See [[Risks and Limitations]].
