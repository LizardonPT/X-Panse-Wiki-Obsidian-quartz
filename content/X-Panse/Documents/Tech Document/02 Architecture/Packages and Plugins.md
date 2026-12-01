---
tags: [architecture, packages]
reviewed: 2026-11-30
---
# Packages and Plugins

Unity **6000.3.10f1**. **We do not use external packages** (third-party plugins or Asset Store assets): only official Unity packages, as listed in `Packages/manifest.json`. Versions are pinned in `Packages/packages-lock.json` (both files are included in the repository and `Source.zip`).

**Rationale:** without external dependencies there is no risk from licensing, discontinued packages or version incompatibilities.

## Packages actually used by the project

| Package | Version | Purpose |
|---|---|---|
| `com.unity.inputsystem` | 1.18.0 | New Input System: actions (`InputActionReference`), rebinding, mouse, keyboard and gamepad |
| `com.unity.render-pipelines.universal` | 17.3.0 | URP graphics pipeline; asteroid shader (includes Shader Graph and SRP core) |
| `com.unity.ugui` | 2.0.0 | UI (`Canvas`, `Image`, `Text`) and **TextMeshPro** (in Unity 6, TMP is part of uGUI; used in `AmmoUI` and `ScoreUI`) |
| Essential `com.unity.modules.*` | 1.0.0 | Physics, audio, animation, particles, UI, IMGUI (used by editor windows) |

## Template-default packages not used by the code

The code was searched: there are no references to `NavMesh`, `Timeline`/`PlayableDirector` or `VisualScripting`.

| Package | Version | Note |
|---|---|---|
| `com.unity.ai.navigation` | 2.0.10 | Not used (AI uses custom steering; see [[FSM with Steering]]) |
| `com.unity.timeline` | 1.8.10 | Not used |
| `com.unity.visualscripting` | 1.9.9 | Not used |
| `com.unity.multiplayer.center` | 1.0.1 | Not used |
| `com.unity.collab-proxy` | 2.11.3 | Unity Version Control (Plastic); not used, the repository is on GitHub |
| `com.unity.ide.rider` / `ide.visualstudio` | 3.0.39 / 2.0.26 | IDE integration; the team uses Visual Studio and VS Code |
| `com.unity.test-framework` | 1.6.0 | Available for automated tests, but no tests exist yet (see [[Testing and Validation]]) |
| `com.unity.2d.sprite` and modules (`vr`, `xr`, `terrain`, `cloth`, `wind`, `vehicles`, `tilemap`, `unityanalytics`, `physics2d`, etc.) | 1.0.0 | Included by default; not used |

> [!todo] Decide whether to remove unused packages (less import time, smaller error surface). Removal is still a pending change: it only becomes a rule once decided.

## Relevant indirect dependencies (from `packages-lock.json`)

`burst` 1.8.28, `collections` 2.6.2, `mathematics` 1.3.3, `searcher`, `nuget.mono-cecil`, `test-framework.performance`: included as dependencies of URP and the test framework; not used directly by the code.
