---
tags: [conventions, code]
reviewed: 2026-11-30
---
# Code Writing Guide

How to write variables, enums, structs and comments. The examples come from the project's actual code. Anything not yet decided is marked.

## 1. Serialized variables (`[SerializeField]`)
**Rule:** a `private` field, named `_camelCase`, with `[SerializeField]`, and a public read-only property (`=>`) when other scripts need to read it. **Never use public fields** (there are none in the project).

```csharp
[Header("Boost")]
[Tooltip("Maximum speed multiplier during boost (1 = no boost).")]
[SerializeField, Min(1f)] private float _speedMultiplier = 3f;
[Tooltip("Boost duration, in seconds.")]
[SerializeField, Min(0.1f)] private float _boostDuration = 4f;

public float SpeedMultiplier => _speedMultiplier;
```

- **Group using `[Header("...")]`** by topic (used in 33 scripts).
- **`[Tooltip("...")]` on all serialized fields** (decided on 30/11/2026), in Portuguese: explain what the value does, its **unit** (seconds, metres, degrees), and, if useful, the effect of increasing or decreasing it. This helps artists and designers adjust the Inspector without opening the code. *(The current code barely uses them: see [[Pending Migrations]].)*
- **Inspector constraints** using `Min(...)` or `Range(a, b)` in the same `[SerializeField, ...]` (prevent invalid values).
- **Default value** in the declaration (`= 3f`).
- **Multiple attributes:** on the same line when short (`[SerializeField, Min(1f)]`); on separate lines if it gets long.
- **References to other components** are also `[SerializeField] private` (e.g. `[SerializeField] private SpaceshipController _ship;`).
- **Renaming an existing field:** use `[FormerlySerializedAs("oldName")]` to avoid losing its value in prefabs. Also update Game Tools if it writes to that field ([[Game Tools (Editor)]]).
- **ScriptableObjects:** same rule; read-only through properties, never modified at runtime ([[Code Patterns]], P3).
- **Runtime state** (not serialized): `private`, also named `_camelCase`, without `[SerializeField]`.

> The `_camelCase` convention was decided on 29/11/2026; some code still uses `camelCase` ([[Pending Migrations]], I1).

## 2. Enums
**Rule (already followed by the code):** each enum in its **own file**, with the filename matching the enum name, and not nested inside another class.

File `FlightMode.cs`:
```csharp
public enum FlightMode
{
    FreeReticle,
    DirectNose
}
```
Examples in the project: `FlightMode`, `ComparisonMode`, `RadarBlipStyle`.

- **Names:** `PascalCase` for the type and its values.
- **Exception:** types that only make sense inside a class and are not used externally may be `private` and nested (e.g. the `Tab` inside the Game Tools editor window).

## 3. Structs
**Rule (already followed):** each struct in its **own file**. Data structs passed between systems are **`readonly struct`** with `{ get; }` properties and a constructor, and are passed using **`in`** to avoid copying.

Pattern (simplified example from `StateContext.cs`):
```csharp
public readonly struct StateContext
{
    public float TimeInState { get; }
    public float DistanceToTarget { get; }

    public StateContext(float timeInState, float distanceToTarget)
    {
        TimeInState = timeInState;
        DistanceToTarget = distanceToTarget;
    }
}

// usage
public abstract bool Evaluate(in StateContext context);
```
Examples in the project: `StateContext`, `SteeringContext`, `Neighbourhood`, `TargetInfo`.

- **Why `struct` and `readonly`:** they are created every frame for each enemy; structs do not generate garbage for the garbage collector. `readonly` prevents accidental changes.
- **Current exceptions:** `StateTransition` is a serializable `struct` (it appears in the Inspector, so it uses `[SerializeField]` fields rather than properties), and `BehaviourProfile.Entry` is **nested** in `BehaviourProfile` because it only makes sense there. Nested structs are acceptable when they serve only the class that contains them.

**Location (decided on 30/11/2026):** **alongside the system that uses them**, not in separate `Enum/` and `Struct/` folders. Example: `FlightMode.cs` goes with the ship scripts; `StateContext.cs` goes with the AI scripts. *(The project currently has `Scripts/Enum` and `Scripts/Struct` folders: migration still pending, see [[Pending Migrations]].)*

## 4. Comments
### XML documentation (`/// <summary>`), decided on 30/11/2026
- **Mandatory** on **methods, events and similar members** (for example, public properties used by other scripts).
- **Not required** on: the **class itself**, and anything that **already has `[Tooltip]`** (serialized fields). In those cases, the Tooltip replaces the summary.
- **Language:** Portuguese.
- Explain *what it does* and, if relevant, what it returns (`<returns>`) and any usage conditions. Use `<param name="...">` only when parameters are not self-explanatory.

```csharp
/// <summary>Activates boost for <paramref name="duration"/> seconds.</summary>
/// <param name="speedMultiplier">Speed multiplier (minimum 1).</param>
public void Activate(float speedMultiplier, float duration) { ... }

/// <summary>Fired when boost starts.</summary>
public event Action OnStarted;
```
*(Examples illustrate the rule; the current code still does not have them: there are only 2 `///` lines in the project, in `CameraFollow`.)*

### `//` comments
They remain in **Portuguese** and explain *why*, not what:
```csharp
// IAimLockable may be a destroyed Object (fake null): interface == null does not detect it.
private static bool IsAlive(IAimLockable lockable) => ...
```

> Rule of thumb: field with `[Tooltip]` → no `summary`; method, event and public property → with `summary`.
