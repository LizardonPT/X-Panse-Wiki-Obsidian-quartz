---
tags:
  - Decisions
---
# AI: FSM + Steering Behaviors
- **Context:** enemies need readable and varied behaviors (chase, flee, orbit, flock).
- **Decision:** `AIFSM` switches between `AIState`s; each state points to a `BehaviourProfile` (weighted sum of `SteeringBehaviour`s). Flocking is handled through `Flock`.
- **Rationale:** emergent behaviors from a small set of building blocks; designers combine weights and conditions in assets.
- **Alternatives:** behavior trees (too heavyweight for the scope); scripts per enemy.
- **Consequences:** weights need tuning; transitions depend on `StateContext` (now a `struct`, with no per-frame allocation).
