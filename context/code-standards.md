# Code Standards

## General

- Keep classes small and single-purpose. If a MonoBehaviour is doing input
  handling, business logic, and rendering decisions all at once, split it.
- Fix root causes. Do not add a null-check or try/catch to silence a bug
  without first understanding why the null or exception occurred.
- Do not mix unrelated concerns in one script — a weapon script does not
  also manage inventory UI state.
- Prefer composition over deep inheritance chains. Use interfaces
  (`IDamageable`, `IInteractable`) over base-class hierarchies where
  behavior varies more than it's shared.
- No magic numbers in gameplay logic — expose tunable values as
  `[SerializeField]` fields or ScriptableObject data with clear names.

## C# Conventions

- Use explicit access modifiers on every field and method — never rely on
  the implicit default.
- Private serialized fields use `_camelCase` with `[SerializeField]`; public
  properties use `PascalCase`. Do not expose public fields — use properties
  or serialized private fields with a public accessor if external read
  access is needed.
- Use `event Action<T>` (or a small typed delegate) for cross-system
  notifications, not polling every `Update()` unless the check is trivial
  and cheap (e.g. distance checks already required for other logic).
- Avoid `GetComponent` calls inside `Update()` or any per-frame method.
  Cache references in `Awake()`/`Start()`.
- Null-conditional and `TryGetComponent` are preferred over unchecked
  `GetComponent` calls when a component's presence isn't guaranteed.
- Avoid `static` mutable state outside of the designated Core
  manager singletons defined in `architecture.md`. Do not introduce new
  singletons without adding them to `architecture.md` first.

## Unity Conventions

- One `MonoBehaviour` class per file; filename matches class name exactly.
- Use `Awake()` for internal setup (cache components, initialize internal
  state), `Start()` for setup that depends on other objects being ready,
  `OnEnable`/`OnDisable` for event subscription symmetry — every `+=` has a
  matching `-=`.
- Use `[RequireComponent]` to declare hard dependencies between components
  on the same GameObject instead of null-checking for them at runtime.
- ScriptableObjects are used for all static/design-time data (weapon stats,
  loot tables, item definitions). Never store per-raid mutable state on a
  ScriptableObject instance — copy values into a runtime class/struct
  instead.
- Physics checks use layers and `LayerMask` filtering explicitly — never
  rely on tag comparisons for collision filtering.
- Coroutines are acceptable for time-based sequences (channel timers, zone
  shrink ticks) but must be stopped in `OnDisable`/`OnDestroy` if the
  GameObject can be disabled mid-sequence.

## Input System

- All input goes through the shared `PlayerControls.inputactions` asset.
  New actions are added to this asset, not read via legacy `Input.*` calls.
- Input callbacks translate input into intent (e.g. `OnSprintPressed`) and
  hand off to gameplay code — they do not contain gameplay logic
  themselves.

## UI (UI Toolkit)

- Each screen (HUD, Inventory, MainMenu, RaidEnd) has its own `.uxml` +
  `.uss` pair plus one controller `MonoBehaviour`/class that binds data to
  the visual tree. Controllers do not contain gameplay rules — they read
  state and format it for display.
- Query visual elements once and cache references; do not call
  `.Q<T>()` repeatedly in per-frame update paths.

## Data & Persistence

- All save/load logic is isolated in `Scripts/Persistence/`. Other systems
  request saves/loads through a `SaveService` API — they never touch
  `System.IO` directly.
- Save data uses plain serializable data classes (DTOs) separate from
  runtime gameplay classes. Never serialize a MonoBehaviour or
  ScriptableObject directly to disk.
- Any change to the save data shape must be additive where possible
  (nullable/optional new fields) so old save files don't hard-crash the
  loader; if a breaking change is unavoidable, document it in
  `progress-tracker.md` under Architecture Decisions.

## Damage & Combat

- All damage flows through `IDamageable.ApplyDamage(DamageInfo)`. No
  system decrements a health value it does not own.
- Weapon scripts own firing logic (raycast/projectile, ammo, recoil, fire
  rate) and hand off the *result* (a hit + damage amount) — they do not
  know or care what happens after `ApplyDamage` is called.

## File Organization

- `Assets/_Project/Scripts/<System>/` — one folder per system boundary as
  defined in `architecture.md`. Do not create new top-level folders
  without updating `architecture.md`.
- `Assets/_Project/ScriptableObjects/<System>/` — data assets grouped to
  match their owning system (e.g. `ScriptableObjects/Weapons/`,
  `ScriptableObjects/LootTables/`).
- `Assets/_Project/Prefabs/<System>/` — prefabs grouped to match their
  owning system.
- Test scripts (if/when added) mirror the folder structure under
  `Assets/_Project/Tests/`.

## Git & Spec Workflow

- One branch per spec unit: `feat/NN-feature-name`, matching the spec
  filename in `context/specs/`.
- Commit messages reference the unit number, e.g.
  `feat(unit-03): weapon pickup and equip system`.
- Do not open a PR / push a "complete" branch until the unit's verification
  checklist in its spec file is fully satisfied.
