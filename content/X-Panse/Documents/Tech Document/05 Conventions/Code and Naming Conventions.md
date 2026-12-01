---
tags: [conventions]
---
# Code and Naming Conventions

Practical examples of variables, enums, structs and comments in [[Code Writing Guide]].

- **Language:** **code and identifiers in English; comments in Portuguese** (team decision). UI text: Portuguese.
- **Classes/methods:** `PascalCase`; **serialized private fields:** `_camelCase` with `[SerializeField]` (rule decided on 29/11/2026; some code still uses `camelCase`, see [[Pending Migrations]]); public read-only properties expose fields (`public int X => _x;`).
- **One file = one class**, with the same name (there was previously a `ShipEngineAudioSource` class in a file named `ShipEngineAudio.cs`).
- **Renaming serialized fields:** use `[FormerlySerializedAs("oldName")]` (as in `BehaviourProfile`) to avoid losing prefab data.
- **No `Debug.Log` per frame/hit** in gameplay code; diagnostic logs should be behind a *flag* (`logHits`).
- **No `FindFirstObjectByType` in `Update`** — cache a reference or use a *throttle*/singleton.
- **Gameplay values** must never be hardcoded → serialized fields/SO.
- **Fake null:** compare Unity interface references using `is Object o && o == null`.
- **Editor:** anything that uses `UnityEditor` belongs in `Editor/`.

## Rules decided on 29/11/2026
The current code does not yet comply with all of them: the migration list is in [[Pending Migrations]].
- **C# events:** use the `On` prefix (`OnDamaged`, `OnDied`, `OnScoreChanged`).
- **Input:** use **only the new Input System package**, with **Project-Wide Actions**; *Active Input Handling* must be set to **Input System Package (New)**. Do not use the old `Input` API or *Both*. *Decided on 30/11/2026.*
- **UI text:** always use **TextMeshPro** (`TMP_Text`).
- **UI:** always in a **scene or prefab**, never created in code (`new GameObject` + `Canvas`).
- **Data:** use **ScriptableObject** when there are multiple variants or values need balancing; scene references and runtime state remain in the component.
- **Input:** use only `InputActionReference`; exception: Esc and cursor.
- **Game ending:** victory, defeat, restart and `timeScale` are the responsibility of **`LevelManager` alone**; other systems emit events (`OnDied`).
- **XML documentation:** `/// <summary>` in Portuguese, mandatory on methods, events and similar members (not on the class itself, or on fields that already have `[Tooltip]`). See [[Code Writing Guide]].
- **Tooltips:** `[Tooltip]` on all serialized fields.
- **Enums and structs:** in their own file, alongside the system that uses them.
- **`CreateAssetMenu`:** use a single root `Game/...` (`Game/Weapons`, `Game/AI`, `Game/Ships`, `Game/Levels`).
