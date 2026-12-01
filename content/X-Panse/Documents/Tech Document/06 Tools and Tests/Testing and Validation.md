---
tags: [testing]
---
# Testing and Validation

There are currently no automated tests — validation is **manual, using a checklist** (sufficient for the delivery). Automated tests are a possible future improvement.

## Smoke test (before each merge)
- [ ] Console has no errors when entering Play Mode
- [ ] Ship moves; camera follows; boost works
- [ ] All weapons fire; ammunition/heat values update
- [ ] Lock onto a target (middle mouse button) and verify correct *lead*; destroying the target releases the lock
- [ ] Enemy attacks, takes damage, and dies; reloads ammunition
- [ ] Asteroid breaks into fragments and drops resources
- [ ] Collect → deliver (E) → score increases
- [ ] Victory: panel appears; menu/restart work (`timeScale` returns to 1)
- [ ] Defeat: complete sequence and panel

## Automated test ideas
- *Edit Mode:* `LeadSolver`, `StateCondition`s, `ResourcePlanet.Reserve/Receive`.
- *Play Mode:* instantiate an enemy + projectile and verify damage.
