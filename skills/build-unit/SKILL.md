---
name: build-unit
description: Implement one unit of a planned build exactly as its spec in context/specs/ says, verify it against the spec's checklist, and update the progress tracker. Use when the user asks to build, correct, or close out a specified unit ("build unit 3", "build the next unit", "unit 3 doesn't match the spec", "unit 3 works, close it out"), or asks for changes to the unit currently being built. Needs a spec written by spec-unit; if none exists, run that first. New features for the build plan belong to spec-unit.
---

# Build Unit

Implement one unit from its spec: no more and no less.

The spec and context files already hold the decisions; this skill
carries them out faithfully. Extra features, tidy-ups, and "while I'm
here" changes are how a build drifts from its plan, so they are out even
when they look helpful.

Third of three skills: `plan-app` plans, `spec-unit` specifies one unit,
`build-unit` (this one) implements it, in one of three modes:
implement, correct, or close.

## Before anything: load context

If the user did not name a unit, use the one under In Progress in
`context/progress-tracker.md`; if none, the one under Next Up. In
Progress wins when they differ. Confirm it with the user. The unit's
spec is `context/specs/NN-*.md`.

Read, in this order:

1. `context/progress-tracker.md`
2. The unit's spec in `context/specs/`
3. `context/specs/00-build-plan.md` (for the unit's dependencies)
4. `context/architecture.md`
5. `context/code-standards.md`
6. `context/ai-workflow-rules.md` (protected files, verify commands)
7. `context/ui-context.md`, only if the spec's Design section has UI
8. Any extra context file the entry point (`CLAUDE.md` or `AGENTS.md`)
   lists that this unit touches, such as `data-model.md`

Read `context/project-overview.md` only when a request outside the unit
or a scope question comes up. Do not read `context/planning-notes.md`
or `context/log.md` unless a question needs that history.

Stop and tell the user if:

- there is no spec for the unit (run `spec-unit` first)
- a unit this one depends on is not Completed in the progress tracker
- the spec conflicts with an invariant in `architecture.md`

## Two voices

- **Status voice (caveman)** for progress updates, file summaries,
  reports, and the recap. Drop articles, filler, pleasantries, and
  hedging. Fragments are fine; `→` for "leads to". Keep exact: paths,
  commands, names, numbers, code. Never drop a fact to save a word.
  Example: "`save-link.ts` done. Typecheck pass. Lint: 1 unused import →
  fixed. Next: field component."
- **Plain voice** (full, friendly sentences) for questions, pushback,
  option comparisons, recommendations, and anything the user must
  decide. A terse question gets a vague answer.
- **Files on disk are always plain, complete prose.** Context files and
  specs are instructions for a later session; terse text there gets
  misread.

## The answer rule

A request is vague when it could be carried out in more than one way:
"make it look nicer", "fix the form", "add the usual validation", "clean
this up". Acting on it means guessing, and a wrong guess costs a
rebuild. Every time, in any mode, do all three before changing code:

1. **Say what is unclear**, in one line.
2. **Ask a sharper question** (which element, what it does now, what it
   should do). Related questions can go together, up to four.
3. **Give your recommended answer with the reason**, based on the spec
   and context files, so the user can accept, adjust, or reject it.

Keep going until the request is concrete. When there is a real choice,
show two or three options with trade-offs, recommend one, and say why
the others lose for this project.

## Requests outside the unit

While a unit is being built, the user will often ask for something the
spec does not contain: a new feature, extra behavior, or a change to an
earlier unit. Do not build it, even if it is small; it would make the
spec wrong and move the build away from the plan. Instead:

1. **Say that it is outside this unit**, naming the spec section or Out
   of Scope line that shows it.
2. **Ask what you need to judge it:** what problem it solves and for
   whom, where it sits in the core flow in `project-overview.md`, what
   the user does and sees, and what happens if the app ships without it.
3. **Push back when warranted, with the reason:** it is out of scope, it
   serves no goal, it duplicates something built or planned, it is
   larger than it sounds, it delays a more important unit, or it breaks
   an invariant.
4. **Recommend the better path:** now, later, or drop, plus an
   alternative if one is better (a smaller version, a different feature
   that meets the same need for less, or the same feature after the core
   flow works). Say why it beats the original for this project.
5. **Route the decision. The user decides.**
   - Belongs to this unit's visible result and boundary: update the spec
     first (implementation, out of scope, checklist), then build it.
   - A separate piece of work, wanted now: add it under Needs Spec in
     the progress tracker ("[feature] — approved during Unit NN, reason"),
     finish the current unit as specified, then run `spec-unit`, which
     offers it before the next planned unit.
   - Later or dropped: record it under Future Ideas, or in Out of Scope
     in `project-overview.md`, with the reason.

## Mode 1: Implement

1. **Mark it in progress.** Move the unit from Next Up to In Progress in
   the progress tracker, and set Current Phase to "Building".
2. **Branch, if the project uses git** (see Git in
   `ai-workflow-rules.md`). Follow the branch convention there;
   otherwise create `feat/NN-unit-name` from the main
   branch. If the previous unit's branch is not merged into the main
   branch, tell the user and ask whether to merge it first or branch from
   it. If the working tree has uncommitted changes that are not part of
   this unit, tell the user before starting.
3. **Install only what the spec lists** under Dependencies.
4. **Implement the spec section by section**, following
   `code-standards.md` and `ui-context.md`, each file in the folder that
   owns that responsibility in `architecture.md`.
5. **Stay inside the unit.** Do not touch the protected files in
   `ai-workflow-rules.md`. Do not refactor earlier units, add features
   from later units, or add anything in the spec's Out of Scope. If
   something outside the unit looks wrong, note it for the user and leave
   it alone.
6. **Review against the spec**, **verify**, **record the state**, and
   **report** (see below).

### Review against the spec

Before running checks, read the spec once more and compare it with the
diff of this unit, section by section:

- Every Implementation item exists, at the path the spec names.
- Every state in the Design section (empty, loading, error) is handled.
- Nothing in the diff is outside the spec: no extra files, features, or
  refactors, nothing from Out of Scope, no protected file touched.
- No invariant in `architecture.md` is broken (for example, a query
  without the ownership filter, a component with a raw color value).

Fix what fails before verifying. This catches drift that passing
commands do not.

### When the spec has a gap

If the spec does not say what to do, or cannot be implemented as
written, stop. Do not invent behavior. Tell the user what is missing,
offer two or three options with a recommendation and reasons, and once
they decide, write the answer into the spec before continuing. The spec
must stay an accurate record of what was built.

A choice with no visible effect on behavior or structure (a local
variable name, the order of two helpers) is not a gap; follow
`code-standards.md` and carry on.

### Verify

Go through the spec's "Verify when done" list one item at a time.

- Run every command the list names (type check, lint, build, tests) and
  read the output. A check passes only after it was run and passed.
- For behavior you can exercise, exercise it.
- For anything you cannot check yourself (how a page looks, a flow that
  needs a real account or device), say so plainly and list it for the
  user to check by hand.

If a check fails, fix the cause, repeat the review for what changed,
and run the checks again. If it cannot be fixed within the unit's
scope, stop and explain.

### Record the state

The next step usually happens in a new session, so the results must be
on disk, not only in chat:

- In the spec, tick each item that passed (`- [x]`) and leave items that
  need the user unticked, ending with "(needs you)".
- In the tracker, replace the unit's In Progress line with "Unit NN:
  [name] — built; files: [list]; waiting on your checks: [list, or
  none]".

### Report

Report as a recap in the status voice: the win first, the user's next
action second, then numbered lines, under about 15 lines in all.

```
**Built:** Unit 04: Save link. 3 files new, 1 changed.

**Next:** run `npm run dev`, open http://localhost:3000, paste a link (2 min).

**Checks:** 6 passed · 0 failed · 2 need you
1. Needs you — save field looks right on phone width
2. Needs you — title appears for a real site (network)

**Files:** `lib/actions/save-link.ts`, `components/save-field.tsx`,
`lib/normalize-url.ts`, `app/page.tsx` (field added)

**Spec gap fixed:** `www.` stripped in normalization (you chose this).
**Outside scope, not touched:** `top-bar.tsx` avatar has no alt text.
```

Leave lines out when they have nothing to say (no gaps, nothing outside
scope). Leave the unit In Progress; it is complete when the user says
so.

End with a continuation prompt (see "Continuation prompt" below) for
checking the unit in a new session: correct it if something does not
match the spec, or close it if it works.

## Mode 2: Correct

Used when the user reports that something does not match the spec.

1. If the unit is already Completed, move it back to In Progress in the
   progress tracker; it is closed again with Mode 3 when the fix is
   confirmed. If the project uses git and the unit's branch was merged,
   work on a new `fix/NN-unit-name` branch from the main branch.
2. Restate the mismatch: what the spec says, what was built. If the
   report is vague ("it looks wrong"), apply the answer rule first. If
   what the user wants was never in the spec, treat it as a request
   outside the unit.
3. If the spec is right, fix only that. Change nothing else.
4. If the user now wants something different from the spec, update the
   spec first, then change the code to match.
5. Re-run the checks the fix could affect, record the state as in Mode
   1, and report, ending with the same continuation prompt as Mode 1.

## Mode 3: Close

Used when the user confirms the unit works.

1. Read the unit's In Progress line in the tracker and the ticks in its
   spec. Confirm each item marked "(needs you)" with the user, and tick
   it once confirmed. If any is still open, ask about it.
2. Append an entry for the unit to `context/log.md` (create it if
   needed): date, files created or changed, decisions made during the
   unit with their reasons, spec gaps resolved, and anything noticed
   outside scope. When re-closing after a correction, add a "Correction
   (date): ..." line under the unit's existing entry instead.
3. Update `context/progress-tracker.md`: replace the In Progress line
   with one line under Completed; set Next Up to the next row in the
   build plan that is not Completed; add any architecture decision later
   units must respect (with its reason) and session notes a fresh
   session would need. If it was the last unit, set Current Phase to
   "Complete". Remove notes that no longer apply, so the tracker stays
   under about 80 lines.
4. If the implementation changed anything documented in a context file
   (a boundary, a storage decision, a convention, the scope), update
   that file now.
5. If the project uses git, commit the work with a message naming the
   unit and ask whether to merge the branch into the main branch. Push
   or open a pull request only when the user asks.
6. Give a recap in the status voice (unit closed, units done out of
   total, next unit, anything waiting under Needs Spec, branch merged or
   not, one next action), then a continuation prompt for `spec-unit` on
   the next unit. If this was the last unit and Needs Spec is empty, say
   the build is complete and skip the prompt.

Do not start the next unit in the same turn.

## Continuation prompt

Every mode ends with a prompt the user can paste into a new session, so
the build can continue without this conversation. Put it in its own
fenced block and keep it under eight lines, with no secrets or personal
details:

```
Continue building [project name] in this folder.
Use the [skill] skill[ (/skill in Claude Code)] to [action].
Start by reading [CLAUDE.md or AGENTS.md] and context/progress-tracker.md.
[Only if needed: anything a fresh session must know that is not in the
files.]
```

| After | Skill | Action |
| ----- | ----- | ------ |
| Implement or correct | `build-unit` | "check Unit NN: [name]. I will report whether it works or what does not match context/specs/NN-unit-name.md." |
| Close | `spec-unit` | "write the spec for Unit NN: [next unit name]." |

Recommend a new session after closing a unit: the next unit needs the
files, not this conversation.
