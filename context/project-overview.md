# Extraction Protocol

## Overview

Extraction Protocol is a single-player (co-op ready architecture) third-person
tactical extraction shooter built in Unity 6 LTS. The player drops into a
contained map with no gear, scavenges weapons and equipment from the
environment, engages threats, and must reach one of several extraction points
before a closing hazard zone forces them out. Dying before extraction means
losing everything carried. Successfully extracting banks that loot into
permanent player progression. The game is built for PC (Steam) as the primary
platform.

This is a solo-developer project built with an AI coding agent (Codex) using
a spec-driven workflow. Every feature is implemented as a scoped, verifiable
unit against a written spec, committed and pushed to GitHub individually.

## Goals

1. Ship a vertical slice where a player can load into one map, loot at least
   4 distinct weapon/equipment types, survive environmental and time
   pressure, and extract successfully or die and lose their loot.
2. Build the core systems (movement, inventory, weapons, extraction, save)
   with production-grade architecture so enemy AI, additional maps, and
   networked co-op can be added later without rewriting foundations.
3. Keep every system testable and observable in the Unity Editor without
   requiring a full playthrough to verify (debug commands, inspector-driven
   testing, clear logging).
4. Maintain a build that compiles and runs with zero console errors at the
   end of every unit.

## Core User Flow

1. Player launches the game and reaches the Main Menu.
2. Player starts a new raid, loading into the map with an empty inventory
   and a starting melee weapon only.
3. Player explores the map, opens loot containers, and picks up weapons,
   ammo, attachments, and consumables from world spawn points.
4. Player manages inventory (equip weapon, use consumable, drop item) via an
   inventory UI.
5. A hazard zone timer counts down; when it expires, an increasingly lethal
   zone begins closing in, pushing the player toward extraction points.
6. Player fights environmental hazards (and, from Phase 2 onward, AI
   enemies) while moving toward an extraction point.
7. Player reaches an extraction point and survives its channel timer to
   extract successfully — loot carried is saved to persistent player
   inventory (stash).
8. If the player dies at any point before extracting, all carried loot for
   that raid is lost.
9. Player returns to Main Menu / Stash screen to review saved progression
   and start another raid.

## Features

### Movement & Camera

- Third-person shoulder-cam controller: walk, sprint, crouch, jump, lean
- Weapon-ready aiming state that narrows FOV and enables aim-down-sights

### Weapons & Combat

- Modular weapon system supporting multiple weapon types (starting with 1
  melee + 3 ranged archetypes: sidearm, rifle, shotgun)
- Hit-scan ranged combat with recoil, spread, and ammo/reload management
- Damage system shared by players, destructible props, and (Phase 2) AI

### Inventory & Loot

- Grid or slot-based inventory with equip/unequip, stacking for consumables
- World loot containers with weighted random spawn tables
- Ground-drop and pickup interactions

### Extraction & Raid Loop

- Hazard zone system with a visible boundary that damages players outside it
  and shrinks on a timer
- Multiple extraction points; channel-based extraction with interrupt on
  damage taken
- Raid outcome resolution: extract (loot saved) vs. die (loot lost)

### Persistence & Progression

- Local save system for persistent stash inventory between raids
- Main menu / stash UI to view saved loot and start new raids

### Phase 2 (documented now, not built in v1)

- Simple AI enemies (state machine: patrol, investigate, engage)
- Networked co-op via Netcode for GameObjects

## Scope

### In Scope (v1 Vertical Slice)

- One playable map (single building/compound-scale area, walkable in 3-5
  minutes end to end)
- Third-person movement, camera, and core traversal (walk/sprint/crouch/jump)
- 4 weapon archetypes (1 melee, 3 ranged) with full pickup/equip/fire/reload
- Grid-based inventory UI with equip, drop, and consumable use
- Loot container spawn system with weighted tables
- Hazard zone that shrinks over time and damages players outside it
- 2-3 extraction points with channel-based extraction
- Win/lose raid resolution (extract vs. die) with loot persistence on
  extraction only
- Local JSON-based save system for stash inventory
- Main menu, in-raid HUD, inventory screen, raid-end screen

### Out of Scope (v1)

- AI enemies of any kind (documented as Phase 2, not implemented in v1)
- Networked multiplayer of any kind (documented as Phase 2, not implemented
  in v1)
- Weapon attachments/customization system beyond fixed archetype stats
- Character progression/skill trees, crafting, or currency/economy systems
- Multiple maps or map selection
- Controller/gamepad support (keyboard/mouse only for v1)
- Localization (English only)
- Steam achievements, cloud saves, or storefront integration
- Sound design beyond placeholder audio cues (final audio pass is a later
  phase)
- Cinematics, cutscenes, or narrative/dialogue systems

## Success Criteria

1. A player can start the game, load into the map, and move using
   walk/sprint/crouch/jump with a third-person camera that has no clipping
   or jitter under normal play.
2. A player can find, pick up, and equip all 4 weapon archetypes, fire them
   with working ammo/reload, and see damage register on a target.
3. A player can open the inventory UI, equip/unequip items, use a
   consumable, and drop an item to the world.
4. The hazard zone visibly shrinks over time, damages the player when
   outside it, and is visible on a HUD indicator/map.
5. A player can reach an extraction point, complete its channel timer
   uninterrupted, and see a raid-success screen with loot banked to stash.
6. A player who dies before extracting sees a raid-failure screen and their
   stash does not include that raid's loot.
7. Stash contents persist after fully closing and relaunching the game.
8. The project builds with zero compiler errors and zero console
   errors/warnings during a full raid playthrough.
