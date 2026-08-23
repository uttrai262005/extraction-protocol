# Progress Tracker

Update this file after every meaningful implementation change.

## Current Phase

- Not started — context and build plan defined, no units implemented yet.

## Current Goal

- Set up the Unity project structure and get Unit 01 (Project Setup &
  Player Movement Foundation) implemented and verified.

## Completed

- None yet.

## In Progress

- None yet.

## Next Up

- Unit 01: Project Setup & Third-Person Movement Foundation
  (see `context/specs/01-project-setup-and-movement.md`)

## Open Questions

- Exact map layout/blockout for Map01 is not yet designed — will be
  addressed when its spec unit is reached (after core systems are proven
  with primitive/placeholder geometry).
- Final art source for weapon/item models (asset store vs. custom-modeled)
  not yet decided — v1 units use placeholder primitive/greybox models so
  this does not block systems work.

## Architecture Decisions

- Chose no networking in v1; server-authoritative-friendly patterns (single
  source of truth managers, event-driven state transitions) are used
  throughout so Netcode for GameObjects can be layered in during Phase 2
  without rewriting core systems. See `architecture.md`.
- Chose UI Toolkit over uGUI for all interface work, for better long-term
  styling consistency via USS and easier data-binding as inventory/HUD
  complexity grows.
- Chose Unity Input System (new) over legacy Input Manager to keep future
  gamepad/rebinding support (post-v1) free of a rewrite.

## Session Notes

- Project has not been created in Unity yet. Start here: create the Unity 6
  LTS URP 3D project, set up the folder structure defined in
  `architecture.md`, then proceed to Unit 01's spec.
- Full build plan lives in `context/specs/00-build-plan.md` — always check
  it to see what unit comes next and why it's ordered where it is.
