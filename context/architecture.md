# Architecture Context

## Stack

| Layer               | Technology                                   | Role                                                          |
| -------------------- | --------------------------------------------- | -------------------------------------------------------------- |
| Engine               | Unity 6 LTS (URP)                             | Rendering, physics, scene/game loop                            |
| Language             | C# (.NET Standard 2.1)                        | Gameplay and systems code                                      |
| Input                | Unity Input System (new)                      | Device-agnostic input, action maps, rebinding-ready            |
| Rendering            | Universal Render Pipeline                     | Stylized low-poly rendering, lighting, post-processing         |
| UI                   | Unity UI Toolkit (UI Documents)                | HUD, inventory, menus                                          |
| Persistence          | Local JSON via `System.IO` + `JsonUtility`/`System.Text.Json` | Stash save/load between sessions              |
| Version Control      | Git + GitHub                                   | One branch/PR per spec unit                                     |
| AI Coding Agent      | Codex (via CLI/IDE integration)                | Implements units against specs in `context/specs/`              |
| Future (Phase 2)     | Netcode for GameObjects                       | Networked co-op — not wired in v1, architecture must not block it |

## System Boundaries

Project code lives under `Assets/_Project/` (the underscore keeps project
code sorted above third-party/plugin folders in the Project window).

- `Assets/_Project/Scripts/Core/` — game-wide singletons and bootstrapping
  (GameManager, RaidManager, SceneLoader). Owns raid lifecycle state
  (not-started / in-raid / extracted / dead) and scene transitions. No
  gameplay logic (movement, combat) lives here.
- `Assets/_Project/Scripts/Player/` — player controller, camera rig, player
  input handling, player stats/health. Owns everything about "what the local
  player is and can do." Does not own inventory data model or weapon
  balance data — it reads those from Items/Weapons.
- `Assets/_Project/Scripts/Weapons/` — weapon behavior (fire, reload,
  recoil, hit detection), weapon data (ScriptableObjects). Owns damage
  application via the shared `IDamageable` interface, not the health system
  itself.
- `Assets/_Project/Scripts/Combat/` — shared damage/health system
  (`IDamageable`, `Health` component, damage types). Any entity that can
  take damage (player, props, future AI) implements this. Weapons call into
  this; this layer never calls back into Weapons.
- `Assets/_Project/Scripts/Inventory/` — inventory data model, slot logic,
  stacking rules, equip/unequip logic. Pure C# where possible (no
  MonoBehaviour dependency for the data model itself) so it is unit
  testable and serializable.
- `Assets/_Project/Scripts/Items/` — item definitions as ScriptableObjects
  (weapon stats, consumable effects, item metadata/icons). This is data,
  not behavior. Behavior that acts on items lives in Inventory or Weapons.
- `Assets/_Project/Scripts/Loot/` — world loot containers, spawn tables,
  weighted random selection logic. Owns "what spawns where," not what
  happens after pickup (that's Inventory).
- `Assets/_Project/Scripts/Raid/` — hazard zone (shrinking safe-zone logic),
  extraction point behavior (channel timer, interrupt-on-damage), raid
  outcome resolution. Coordinates with Core/RaidManager for
  win/lose transitions.
- `Assets/_Project/Scripts/UI/` — HUD, inventory screen, main menu,
  raid-end screen. UI Toolkit `UXML`/`USS` plus controller scripts. UI
  scripts read state from other systems; they do not own gameplay state.
- `Assets/_Project/Scripts/Persistence/` — save/load service, JSON
  serialization of stash data. Only this layer touches disk I/O.
- `Assets/_Project/Scripts/Utils/` — small stateless helpers (math, extension
  methods). No gameplay rules belong here.
- `Assets/_Project/Scenes/` — one scene per major context (MainMenu,
  Map01). Scene-specific setup scripts stay in the scene, not in shared
  system folders.
- `Assets/_Project/ScriptableObjects/` — data assets instantiated from the
  definitions in `Scripts/Items/` (actual weapon/consumable data instances).
- `Assets/_Project/Prefabs/` — prefab assets, organized in matching
  subfolders (`Prefabs/Weapons/`, `Prefabs/Loot/`, `Prefabs/Player/`, etc.).

## Storage Model

- **Runtime scene state**: Lives entirely in memory during a raid (player
  position, inventory contents mid-raid, zone timer, enemy state in Phase
  2). Nothing about an in-progress raid is persisted to disk.
- **Persistent stash data**: Saved to a local JSON file in
  `Application.persistentDataPath` via the Persistence layer. This is the
  only data that survives between application sessions in v1 — it
  represents the player's banked stash inventory.
- **Static game data**: Weapon stats, consumable effects, and loot table
  weights live as ScriptableObject assets shipped with the build. These are
  design-time data, not save data — never write to them at runtime.
- **No database, no cloud, no blob storage** in v1. This is a fully local,
  offline game.

## Input & Camera Model

- All input is read through Unity Input System action maps defined in a
  single `InputActions` asset (`Assets/_Project/Input/PlayerControls.inputactions`).
  Gameplay scripts never read `Input.GetKey` directly — they subscribe to
  actions from this asset.
- The camera is a third-person rig parented to (not a child transform
  hack of) the player, using a spring-arm-style follow with collision
  handling to prevent clipping through geometry.

## Combat & Damage Model

- Any damageable entity implements `IDamageable` (`ApplyDamage(DamageInfo
  info)`). Weapons never modify health fields directly — they always call
  `IDamageable.ApplyDamage`.
- `DamageInfo` carries amount, damage type, source, and hit point/normal so
  future systems (armor, AI aggro) can consume it without changing the
  interface.

## Raid Lifecycle Model

- `RaidManager` (Core) is the single source of truth for raid state:
  `NotStarted -> InRaid -> Extracted` or `InRaid -> Dead`. No other system
  mutates this state directly; systems raise events
  (`OnPlayerDied`, `OnExtractionCompleted`) that `RaidManager` listens to
  and resolves.
- Loot persistence to stash happens exactly once, in `RaidManager`, on the
  transition to `Extracted`. It never happens on `Dead`.

## Invariants

1. Gameplay code never reads raw `Input` APIs — only the Input System
   action asset. This keeps input rebinding and future controller support
   free of rewrites.
2. Weapons and any future AI apply damage only through `IDamageable` — never
   by reaching into another object's health fields directly.
3. Disk I/O (save/load) happens only inside `Scripts/Persistence/` — no
   other script calls `System.IO` or writes files directly.
4. Raid state transitions (`NotStarted/InRaid/Extracted/Dead`) are owned
   exclusively by `RaidManager` in Core. Other systems signal intent via
   events; they never set raid state directly.
5. Loot is written to persistent stash exactly once per raid, only on a
   successful extraction transition — never on death, never more than once.
6. ScriptableObject data assets (weapon stats, loot tables, item
   definitions) are never modified at runtime. Runtime state is always a
   separate instance/copy, never a mutation of the shared asset.
7. No gameplay system directly references the UI layer's internal state.
   UI reads from gameplay systems via public properties/events; the
   dependency direction is UI -> Gameplay, never Gameplay -> UI.
8. Every new MonoBehaviour that represents a distinct system boundary goes
   in its matching folder under `Scripts/`. Nothing gameplay-relevant lives
   directly in `Assets/_Project/Scripts/` root.
