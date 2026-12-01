---
tags: [workflow, audio]
---
# Workflow — Sounds and Events

Currently, sounds are `AudioClip` references on components (`shootClip` in `GunController`, `_collectClip`/`_deliverClip` for resources, `_breakClip` in `AsteroidField`, and `ShipEngineAudio` for the engine).

1. Import the clip into `SFX/` (in the relevant subfolder: Engine, Explosions, Hits, Reloads, Shots) (mono for 3D, *Vorbis*).
2. Drag it into the component field (or the corresponding field in Game Tools).
3. Test volume/attenuation in-game.

> [!todo] **To be decided:** keep clips on components or create a central audio-event system. Currently, nobody owns audio — assign an owner (see [[Team and Responsibilities]]).
