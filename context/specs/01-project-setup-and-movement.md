# Unit 01: Project Setup & Third-Person Movement Foundation

## Goal

Scaffold the Unity 6 LTS URP project with the folder structure defined in
`architecture.md`, set up the Input System action asset, and implement a
third-person camera-relative movement controller (walk, sprint, crouch,
jump) that works cleanly on a greybox test scene with no clipping or
jitter. No combat, inventory, or UI in this unit.

## Design

- Camera: third-person shoulder-style follow camera positioned behind and
  slightly to the side of the player, with basic collision handling
  (raycast or `SpringArm`-equivalent pattern) so it doesn't clip through
  geometry. Mouse look rotates the camera pivot; the player's horizontal
  rotation follows the camera's yaw when moving (movement is
  camera-relative).
- No HUD elements yet — this unit is purely mechanical/feel, verified by
  playing in the Editor.
- Greybox test scene: a flat ground plane plus a handful of simple
  cube/ramp obstacles (varying heights) specifically to test jump and
  crouch clearance and camera collision against walls.

## Implementation

### Project Scaffolding

- Create a new Unity 6 LTS project using the URP 3D template.
- Create the full folder structure under `Assets/_Project/` exactly as
  listed in `architecture.md`'s System Boundaries section (Scripts/Core,
  Scripts/Player, Scripts/Weapons, Scripts/Combat, Scripts/Inventory,
  Scripts/Items, Scripts/Loot, Scripts/Raid, Scripts/UI,
  Scripts/Persistence, Scripts/Utils, Scenes, ScriptableObjects, Prefabs,
  Input), even though most are empty until later units — this keeps every
  future unit's file placement unambiguous.
- Remove/ignore default sample assets not needed (default URP sample
  scenes/scripts if the template includes them) to keep the project clean.
- Initialize a Git repository at the project root (if not already done),
  with a `.gitignore` appropriate for Unity projects (ignore `Library/`,
  `Temp/`, `Obj/`, `Build/`, `Logs/`, `.vs/`, `*.csproj`, `*.sln`, but track
  `Assets/`, `Packages/`, `ProjectSettings/`).

### Input System Setup

- Add the Input System package if not already present.
- Create `Assets/_Project/Input/PlayerControls.inputactions` with an
  action map named `Gameplay` containing at minimum: `Move` (Vector2),
  `Look` (Vector2), `Sprint` (Button), `Crouch` (Button), `Jump` (Button).
  Bind to keyboard/mouse (WASD + mouse delta, Left Shift, Left Ctrl,
  Space) — gamepad bindings are not required in v1 per
  `project-overview.md`'s Out of Scope.
- Generate the C# wrapper class from the action asset and use it in the
  player input script — no raw `Input.GetKey`/`Input.GetAxis` calls
  anywhere in this unit's code, per `architecture.md`'s invariant #1.

### Player Controller (`Scripts/Player/`)

- `PlayerInputHandler` — reads the generated Input System actions and
  exposes simple public properties/events (e.g. `MoveInput`,
  `LookInput`, `OnJumpPressed`, `SprintHeld`, `CrouchHeld`) for the
  movement controller to consume. Contains no movement logic itself.
- `PlayerMovementController` — uses Unity's `CharacterController`
  component (not raw `Rigidbody` physics) for movement. Implements:
  - Camera-relative walk using `MoveInput`, at a defined base speed.
  - Sprint that multiplies speed while `SprintHeld` is true and the player
    is moving forward, with a simple stamina-free implementation for now
    (stamina system, if added, is a later unit — do not build it now).
  - Crouch that reduces `CharacterController.height` smoothly and reduces
    movement speed, toggled or held per `CrouchHeld` (implementer's choice
    of toggle vs. hold, documented in `progress-tracker.md` once decided).
  - Jump using a single jump (no double-jump) with gravity applied
    consistently through the `CharacterController`, triggered on
    `OnJumpPressed` only when grounded.
- `ThirdPersonCameraRig` — a camera pivot/rig prefab parented appropriately
  (not simply a child of the player mesh, to avoid inheriting unwanted
  rotation) that:
  - Rotates based on `LookInput` (yaw on the rig, pitch on the camera
    itself, clamped to a reasonable range, e.g. -40 to +70 degrees).
  - Follows the player position with a small offset (behind + up).
  - Performs a collision check (e.g. `SphereCast` from pivot to desired
    camera position) and pulls the camera closer if blocked by geometry,
    to prevent clipping through walls.
  - Feeds its yaw back so `PlayerMovementController` can move
    camera-relative.

### Greybox Test Scene

- Create `Assets/_Project/Scenes/TestMovement.scene` (a temporary
  verification scene — not the final Map01, which comes in a much later
  unit) with a ground plane and several cube obstacles of varying heights
  to test jump clearance, crouch clearance (a low overhang), and camera
  collision (a wall corner to walk the camera into).
- Place the player prefab (with `CharacterController`,
  `PlayerInputHandler`, `PlayerMovementController`) and the camera rig in
  this scene.

## Dependencies

- Unity Input System package (via Package Manager, if not already
  included in the URP 3D template).
- No third-party assets required for this unit — all placeholder geometry
  is built from Unity primitives.

## Verify when done

- [ ] Project folder structure under `Assets/_Project/` matches
      `architecture.md` exactly.
- [ ] `.gitignore` is in place and `Library/`/`Temp/` etc. are not tracked.
- [ ] Player can walk in all directions relative to camera facing, with no
      raw `Input.*` calls anywhere in the codebase.
- [ ] Sprint increases movement speed while held and moving forward.
- [ ] Crouch smoothly reduces character height/speed and the player fits
      under the low-overhang test obstacle only while crouched.
- [ ] Jump works once per grounded state, with no double-jump and no
      floaty/inconsistent gravity feel.
- [ ] Camera follows the player smoothly with no jitter, and does not clip
      through the test wall corner (pulls in instead).
- [ ] No console errors or warnings during play in the `TestMovement`
      scene.
- [ ] `progress-tracker.md` is updated: Unit 01 moved from Next Up to
      Completed, crouch toggle-vs-hold decision documented, and Unit 02
      set as Next Up.
- [ ] Changes committed to branch `feat/01-project-setup-and-movement` and
      pushed to GitHub.
