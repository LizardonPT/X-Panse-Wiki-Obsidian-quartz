---
tags: [architecture]
---
# Overview

A 3D space game featuring ships: the player flies, destroys asteroids, collects resources and delivers them to planets to complete the level, while fighting AI-controlled enemy ships. Unity (URP), **new Input System**.

## Principles (the why)

1. **Data in ScriptableObjects** — gameplay behaviour and values live in assets (`ShipStats`, `WeaponData`, `GunData`, `LevelConfig`, `AIState`, `BehaviourProfile`, `MovementProfile`, etc.). Designers can change them without touching code. → [[Data-Driven Architecture]]
2. **Small components communicating through interfaces and events** (`IDamageable`, `IAimLockable`, `OnScoreChanged`, `Damaged`) rather than direct references between systems.
3. **Editor tool for assembling prefabs/scenes** — instead of configuring dozens of components manually. → [[Editor Tool]]
4. **Pools** for frequently spawned and destroyed objects (projectiles, asteroids/fragments).

## High-level diagram

```mermaid
flowchart LR
  Input[ShipInputAdapter / WeaponSlotInput] --> Ship[SpaceshipController]
  Input --> Weapons[WeaponManager]
  Ship --> Cam[CameraFollow]
  Weapons --> Pool[ProjectilePool]
  Aim[AimPositioner / AimAssist / TargetLockSystem] --> Ship
  Aim --> Weapons
  Weapons -->|IDamageable| Targets[(Enemies / Asteroids)]
  AI[AIFSM → SteeringAgent → ShipMovementVelocity] --> Targets
  Targets -->|destroyed| Res[ResourcePickup]
  Res --> Collector[ResourceCollector] --> Delivery[ResourceDelivery] --> Planet[ResourcePlanet]
  Planet --> Score[ScoreManager] --> Level[LevelManager]
  Level --> UI[Victory / Menu]
```
Although the order of events inside a mission is not locked to the one represented here.
See [[Systems and Communication]] and [[Main Game Flow]] for details.
