# AI Workflow Rules

## Approach

[Describe the development approach — e.g. Build this project
incrementally using a spec-driven workflow. Context files define what
to build, how to build it, and the current state of progress. Always
implement against the specs; do not infer or invent behavior.]

## Scoping Rules

- Work on one unit at a time
- Prefer small, verifiable increments over large speculative changes
- Do not combine unrelated system boundaries in a single step

## When to Split Work

Split an implementation step if it combines:

- [Concern from this project — e.g. UI changes and background job changes]
- [Concern — e.g. Multiple unrelated API routes]
- [Concern — e.g. Behavior not clearly defined in the context files]

If a change cannot be verified end to end quickly, the scope is too
broad — split it.

## Handling Missing Requirements

- Do not invent product behavior not defined in the context files
- If a requirement is ambiguous, stop, add it as an open question in
  `progress-tracker.md`, and ask the user before continuing
- Once answered, write the answer into the relevant context file or spec

## Protected Files

Do not modify the following unless explicitly instructed:

- [Path — e.g. components/ui/* (generated UI library components)]
- [Path — e.g. migrations that have already been applied]

## Keeping Docs in Sync

Update the relevant context file whenever implementation changes:

- System architecture or boundaries
- Storage model decisions
- Code conventions or standards
- Feature scope

## Verify Commands

- Type check: [this project's command, e.g. npm run typecheck / mypy .]
- Lint: [command]
- Test: [command, or "none in v1"]
- Build: [command]

## Before Moving to the Next Unit

1. The current unit works end to end within its defined scope
2. No invariant in `architecture.md` was violated
3. Every verify command above passes
4. `progress-tracker.md` reflects the completed work

## Git

[e.g. One branch per unit, feat/NN-unit-name, merged into main when the
unit is closed. Commit messages start with "unit NN:". Or "No git".]
