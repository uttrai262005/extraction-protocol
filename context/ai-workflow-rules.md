# AI Workflow Rules

## Approach

Build this project incrementally using a spec-driven workflow. The context
files define what to build, how to build it, and the current state of
progress. Always implement against the spec file for the current unit —
never infer or invent gameplay behavior, system boundaries, or visual
decisions that are not defined in the context files or the active spec.

## Scoping Rules

- Work on exactly one unit from `context/specs/` at a time.
- Prefer small, verifiable increments over large speculative changes. If a
  spec seems to require touching more than 2-3 system folders defined in
  `architecture.md`, stop and flag it rather than proceeding.
- Do not combine unrelated system boundaries in a single implementation
  step (e.g. do not touch Weapons and UI and Persistence in one pass unless
  the spec explicitly requires wiring across them).
- Do not start work on the next unit until the current unit's verification
  checklist is fully satisfied and `progress-tracker.md` reflects it as
  complete.

## When to Split Work

Split an implementation step into smaller pieces if it combines:

- Gameplay logic changes and UI changes that could each be verified
  independently
- Changes to more than one system boundary from `architecture.md` that
  don't have a direct dependency on each other
- A new system plus a save/load change for that system (implement the
  system first, verify it in-memory, then add persistence as a follow-up
  step)
- Behavior that is not clearly and specifically defined in the current spec
  file

If a change cannot be play-tested and verified in the Unity Editor within a
few minutes, the scope is too broad — split it.

## Handling Missing or Ambiguous Requirements

- Do not invent product or gameplay behavior that is not defined in
  `project-overview.md`, `architecture.md`, or the active spec file.
- If a requirement is ambiguous (e.g. an exact numeric value, a specific
  interaction detail), choose the most conservative interpretation
  consistent with the invariants in `architecture.md`, implement it, and
  explicitly note the assumption in the commit message and in
  `progress-tracker.md` under Open Questions.
- If a requirement is missing entirely (the spec references something that
  doesn't exist yet and isn't part of a prior completed unit), stop and add
  it as an open question in `progress-tracker.md` rather than guessing at
  the missing system's design.
- Never silently add scope from `project-overview.md`'s "Out of Scope"
  section (e.g. do not start adding AI enemies or networking "while you're
  in there") even if it would be convenient.

## Protected Files

Do not modify the following unless explicitly instructed in a spec:

- `context/*.md` — context files are updated deliberately, not as a
  side-effect of implementation (see "Keeping Docs in Sync" below for the
  one exception: `progress-tracker.md`, which is updated after every unit).
- Any ScriptableObject data asset values that were manually tuned by the
  developer (e.g. hand-balanced weapon damage values) — code structure
  around them may change, but don't silently overwrite tuned values.
- `Assets/_Project/Input/PlayerControls.inputactions` — only modify to add
  actions explicitly required by the current spec; do not restructure
  existing action maps.

## Keeping Docs in Sync

Update the relevant context file whenever implementation changes:

- If a new system boundary or folder is introduced, add it to
  `architecture.md` before or immediately after implementing it.
- If a new coding convention is established during implementation (e.g. a
  new pattern for a recurring problem), add it to `code-standards.md`.
- If scope changes — something planned turns out to be out of scope, or
  something out-of-scope becomes necessary — update
  `project-overview.md`'s Scope section and note why in
  `progress-tracker.md`.
- `progress-tracker.md` is updated after every meaningful implementation
  change, not just at the end of a unit — this is the one file that
  changes constantly.

## Before Moving to the Next Unit

1. The current unit works end to end within its defined scope, verified by
   actually entering Play Mode and testing the behavior described in the
   spec's Verification checklist.
2. No invariant defined in `architecture.md` was violated.
3. `progress-tracker.md` reflects the completed work, including any
   assumptions made or open questions raised.
4. The project compiles with zero errors and the Console shows zero errors
   or new warnings introduced by this unit.
5. Changes are committed to a branch named `feat/NN-feature-name` matching
   the spec, with commit message(s) referencing the unit number, and pushed
   to GitHub.
6. Only after all of the above is true should the agent report the unit
   complete and move to the next spec file.

## When Things Go Wrong

If the agent's output drifts from the spec, or a fix attempt introduces a
second unrelated problem, do not keep patching forward. Stop, and either:

- Re-read the spec file and `architecture.md` and re-implement the specific
  broken piece from scratch, or
- Flag it in `progress-tracker.md` under Open Questions for the developer
  to revise the spec or architecture decision, rather than guessing further.

The developer (acting as architect) resolves spec or architecture problems
by editing the spec or context files — not by asking the agent to
improvise a workaround in code.
