## Application Building Context

This project is built from context files in `context/`. Read only what
the task needs.

**Always, at the start of a session:**

- `context/progress-tracker.md` — current phase, work in progress, open
  questions, next step
- `context/architecture.md` — stack, system boundaries, storage and auth
  model, invariants

**Before the task that needs it:**

- `context/project-overview.md` — product, core flow, scope and out of
  scope; read for any feature or scope question
- `context/code-standards.md` — read before writing or reviewing code
- `context/ui-context.md` — theme, color tokens, components; read before
  any UI work
- `context/ai-workflow-rules.md` — scoping, protected files, verify
  commands; read before starting, splitting, or finishing a unit
- `context/specs/00-build-plan.md` — unit order and dependencies. Each
  unit is specified in `context/specs/NN-unit-name.md` before it is
  built.

**Not loaded by default:** `context/planning-notes.md` (raw planning
decisions) and `context/log.md` (history of finished units). Read them
only when a question needs that history.

Update `context/progress-tracker.md` after each meaningful
implementation change. If implementation changes the architecture,
scope, or standards in a context file, update that file before
continuing.
