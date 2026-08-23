## Application Building Context

This is a Unity 6 LTS (URP) game project: **Extraction Protocol**, a
third-person tactical extraction shooter. Built solo, with this AI agent,
using a spec-driven workflow — one scoped unit at a time, each committed
and pushed to GitHub individually.

Read the following files in order before implementing or making any
architectural decision:

1. `context/project-overview.md` — product definition, goals, features,
   and scope (including what is explicitly out of scope for v1)
2. `context/architecture.md` — system structure, folder/system boundaries,
   storage model, and invariants the code must never violate
3. `context/ui-context.md` — theme, colors, typography, and UI layout
   conventions
4. `context/code-standards.md` — C#/Unity implementation rules and
   conventions
5. `context/ai-workflow-rules.md` — development workflow, scoping rules,
   and delivery approach — **read this fully before writing any code**
6. `context/progress-tracker.md` — current phase, completed work, open
   questions, and what to build next
7. `context/specs/00-build-plan.md` — the full ordered list of units for
   this project
8. The specific spec file in `context/specs/` for the unit you are
   currently implementing

## Working Rules Summary

- Implement exactly one unit from `context/specs/` at a time, exactly as
  specified. Do not add scope, do not implement future units early, do not
  invent behavior not defined in the context files or the active spec.
- Before starting, confirm the previous unit is marked complete in
  `context/progress-tracker.md`. If it isn't, finish/verify that one first.
- Update `context/progress-tracker.md` after each meaningful implementation
  change — not just at the end of a unit.
- If implementation reveals a needed change to the architecture, scope, or
  standards documented in the context files, update the relevant file
  before continuing, and note why in `progress-tracker.md`.
- Before considering a unit done: build compiles with zero errors, zero new
  console errors/warnings, the unit's Verification checklist is fully
  satisfied by actually testing in Play Mode, changes are committed to
  `feat/NN-feature-name`, and pushed to GitHub.
- If a requirement is ambiguous or missing, follow the resolution process
  in `context/ai-workflow-rules.md` — do not guess silently.
