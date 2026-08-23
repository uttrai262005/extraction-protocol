# Build Plan — Extraction Protocol v1 Vertical Slice

This is the full ordered list of units for the v1 vertical slice. Each unit
gets its own spec file (`NN-feature-name.md`) once it's the next unit up in
`progress-tracker.md`. Units are ordered so each one only depends on work
already completed by a previous unit.

Ordering principles applied (see `README` methodology this project follows):
dependencies first, core/manager systems before the features that use them,
backend/data/logic before UI wiring, UI shells with placeholder data before
real data hookup, and dependencies installed just-in-time per unit.

## Units

1. **Project Setup & Third-Person Movement Foundation**
   Unity 6 URP project scaffolding, folder structure, Input System asset,
   third-person camera rig, walk/sprint/crouch/jump on a greybox test
   scene. No combat, no UI yet.
   _Depends on: nothing (first unit)._

2. **Core Game/Raid State Management**
   `GameManager` and `RaidManager` singletons in Core. Raid lifecycle state
   machine (`NotStarted -> InRaid -> Extracted/Dead`) with events other
   systems will hook into later. Scene loading between MainMenu and a raid
   scene. No real menu UI yet — a debug key can trigger transitions.
   _Depends on: Unit 1 (needs a scene/player to load into)._

3. **Damage & Health System**
   `IDamageable` interface, `DamageInfo` struct, `Health` component usable
   by the player (and later by props/AI). Player can take damage from a
   simple test trigger and die, raising the event `RaidManager` listens
   for.
   _Depends on: Unit 2 (needs `RaidManager` to react to player death)._

4. **Item & Weapon Data Foundation**
   ScriptableObject definitions for items (weapon stats, consumable
   effects, metadata) per `architecture.md`. No pickup/inventory behavior
   yet — just the data layer and a handful of authored data assets for the
   4 v1 weapon archetypes + at least one consumable.
   _Depends on: nothing new, but informs Units 5-6; sequenced here so
   Inventory and Weapons both build against real data from the start._

5. **Inventory System (Data + UI Shell)**
   Inventory data model (slots, stacking, equip/unequip logic) as
   plain C# classes per `architecture.md`, plus the Inventory UI Toolkit
   screen wired to placeholder/test data (not yet to world pickups).
   _Depends on: Unit 4 (needs item data to populate slots)._

6. **Weapon System — Equip, Fire, Reload**
   Weapon behavior scripts (fire via hit-scan raycast, recoil, spread, ammo
   count, reload) for all 4 archetypes, wired to the player's equipped
   slot from Unit 5's inventory. Damage on hit goes through Unit 3's
   `IDamageable`.
   _Depends on: Units 3, 4, 5._

7. **World Loot Containers & Pickup**
   Loot container prefabs/behavior with weighted spawn tables (using Unit 4
   item data), interaction/pickup that adds items into the Unit 5
   inventory system. Ground-drop of items back to the world.
   _Depends on: Units 4, 5._

8. **Hazard Zone System**
   Shrinking safe-zone logic (timer-driven radius shrink), damage-over-time
   to players outside the zone via `IDamageable`, and a HUD-visible timer
   placeholder (full HUD polish comes in Unit 10).
   _Depends on: Unit 3 (damage), Unit 2 (raid timer/state)._

9. **Extraction Points & Raid Outcome**
   Extraction point trigger volumes with channel timers (interrupted by
   damage taken), success wired to `RaidManager`'s `Extracted` transition;
   confirms death (from Unit 3/8) correctly wires to the `Dead` transition.
   _Depends on: Units 2, 3, 8._

10. **HUD (Health, Ammo, Zone Timer, Reticle)**
    Full in-raid HUD UI Toolkit screen per `ui-context.md`, reading live
    data from Health (Unit 3), the equipped weapon (Unit 6), and the hazard
    zone (Unit 8). Replaces any debug placeholders from earlier units.
    _Depends on: Units 3, 6, 8._

11. **Persistence — Stash Save/Load**
    `SaveService` in `Scripts/Persistence/`, JSON serialization of stash
    inventory DTOs. Wired so a successful extraction (Unit 9) banks loot
    into the persistent stash, and stash loads correctly on next launch.
    _Depends on: Units 5, 9._

12. **Main Menu, Stash Screen & Raid-End Screen**
    Remaining UI Toolkit screens per `ui-context.md`: Main Menu (start
    raid), Stash screen (view persistent inventory from Unit 11),
    Raid-End screen (success/death outcome summary). Wires the full loop
    from launch to raid to result and back.
    _Depends on: Units 9, 10, 11._

13. **Map01 Blockout & Loot/Extraction Placement**
    Real greybox-to-blockout level geometry for the v1 map (single
    building/compound, 3-5 minute traversal), with loot container and
    extraction point placement using Units 7 and 9's systems in a real
    layout instead of a test scene.
    _Depends on: Units 7, 9 (needs both systems working before placing
    real content that uses them)._

14. **Polish Pass — Audio Cues, Juice, Bug Fixes**
    Placeholder audio cues (gunfire, footsteps, zone warning, extraction
    complete), minor feedback polish (hit markers, HUD pulses per
    `ui-context.md`), and a full playthrough bug-fixing pass against the
    Success Criteria in `project-overview.md`.
    _Depends on: all previous units (this is the final v1 unit)._

## Phase 2 (Not Part of This Build Plan)

Documented in `project-overview.md` as out of scope for v1. Will get its
own build plan once v1 ships:

- Enemy AI (state machine: patrol/investigate/engage)
- Networked co-op (Netcode for GameObjects)

## Validation Notes

- Each unit produces one visible, testable result in the Unity Editor.
- No unit requires jumping ahead to a later unit's system to be verified.
- Units 4-7 are sequenced so data (4) exists before the two systems that
  consume it (5 inventory, 6 weapons) and before the world-facing feature
  that ties them together (7 loot).
- Security/lifecycle-equivalent systems (Core raid state in Unit 2, damage
  in Unit 3) are built before the features that depend on them (extraction
  outcome, hazard zone), mirroring "security before functionality."
- UI is consistently sequenced after the data/logic it displays (Unit 5's
  inventory UI uses placeholder data as a shell; Unit 10's HUD and Unit
  12's menus wire to real, working systems) — never the reverse.
