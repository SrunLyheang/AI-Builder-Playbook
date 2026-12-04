---
name: spec-unit
description: Write the spec for one unit of a planned build. Reads the context files and build plan, asks about anything unit-specific that is still undecided, and writes context/specs/NN-unit-name.md (goal, design, implementation, out of scope, dependencies, verification checklist). Use when the user asks to spec a unit ("write the spec for unit 3", "spec the next unit", "what unit is next", "plan the next feature") or to add a new feature to the build plan, in a project that already has context/specs/00-build-plan.md. Writes no code; run it before build-unit. Changes to a unit that is being built belong to build-unit.
---

# Spec Unit

Write the complete instruction set for one unit of the build, so the
implementing agent has nothing to guess.

A spec replaces the vague prompt: a vague spec gives vague code, a
detailed one gives predictable code. Specs are written just before a
unit is built, never all upfront, because each unit teaches something
that changes the next.

Second of three skills: `plan-app` plans, `spec-unit` (this one)
specifies one unit, `build-unit` implements it.

## Ground rules

- **Write no application code and install nothing.** The only output is
  one Markdown file in `context/specs/` and small updates to the
  progress tracker and, when the user agrees, other context files.
- **One unit per run.**
- **Decide nothing on the user's behalf.** A product or design decision
  the context files do not settle is a question for the user.
- **Ask in small batches:** one to four related questions that can be
  answered independently. If the agent has a structured question tool
  (for example `AskUserQuestion`), use it for option questions.

## Two voices

- **Status voice (caveman)** for progress updates, file summaries,
  reports, and the recap. Drop articles, filler, pleasantries, and
  hedging. Fragments are fine; `→` for "leads to". Keep exact: paths,
  commands, names, numbers, code. Never drop a fact to save a word.
  Example: "Unit 04 draft: 3 files, 7 checks. Gap: duplicate URL →
  error or open existing? Asking."
- **Plain voice** (full, friendly sentences) for questions, pushback,
  option comparisons, recommendations, and anything the user must
  decide. A terse question gets a vague answer.
- **Files on disk are always plain, complete prose.** Context files and
  specs are instructions for a later session; terse text there gets
  misread.

## The answer rule

A request or answer is vague when two developers could build different
things from it: "add a dashboard", "make onboarding better", "add some
AI". A spec written from it is a guess with headings. Every time, at any
step, do all three before continuing:

1. **Say what is unclear**, in one line.
2. **Ask a sharper question** (what the user clicks, what appears, what
   is stored, what happens on failure).
3. **Give your recommended answer with the reason**, tied to this
   project's context files, so the user can accept, adjust, or reject it.

Keep going until the answer is concrete. When there is a real choice,
show two or three options with trade-offs, recommend one, and say why
the others lose for this project.

## Step 1: Load context

If there is no `context/specs/00-build-plan.md`, stop and tell the user
to run `plan-app` first.

Read, in this order:

1. `context/progress-tracker.md`
2. `context/specs/00-build-plan.md`
3. `context/architecture.md`
4. `context/project-overview.md`
5. `context/code-standards.md`
6. `context/ai-workflow-rules.md` (for the verify commands and protected
   files)
7. `context/ui-context.md`, only if the unit has an interface
8. Any extra context file the entry point (`CLAUDE.md` or `AGENTS.md`)
   lists that this unit touches, such as `data-model.md`

Do not read `context/planning-notes.md` unless a question needs the
history behind a decision. From `context/log.md`, read only the entries
for the units this one depends on (Step 3).

## Step 2: Pick the unit

- If the user named a unit, use it.
- Otherwise, if the tracker's Needs Spec section lists a feature
  approved during the build, offer it first: it gets a unit (Step 4 of
  "Features outside the plan") before the next planned unit.
- Otherwise take the first row of the build plan's Units table that the
  progress tracker does not show as Completed, and confirm it with the
  user. Row order, not the unit number, sets build order.
- If a unit is In Progress (built, not closed), say so and ask whether
  to close it with `build-unit` first.
- Every unit it depends on must be Completed. If one is not, say so and
  ask whether to spec that one instead.
- If a spec file for the unit exists, ask whether to revise it or go
  straight to `build-unit`.

If the user asks for something not in the build plan, or beyond the
unit's planned result, follow "Features outside the plan" first.

## Features outside the plan

This covers a new feature not in the build plan, and extra behavior the
user wants in the current unit that the build plan did not give it. Do
not quietly add either; each one has to earn its place.

1. **Ask detailed questions, in small batches:** what problem it solves
   and for which user; where it sits in the core flow in
   `project-overview.md`; what exactly the user does and sees and what
   data it needs; what happens if the app ships without it; why now
   rather than after the remaining planned units. Apply the answer rule
   to every answer.
2. **Check it against the context files and push back**, with the
   reason, when it is listed as out of scope (quote the line), serves no
   goal or step of the core flow, duplicates something built or planned,
   is much larger than the user thinks (name the units it would take),
   delays a more important unit, or would break an invariant or need a
   stack change. Pushing back means saying so clearly and asking the
   user to respond; the user decides.
3. **Recommend something better when there is something better:** build
   now, build later, or drop, plus an alternative where one fits (a
   smaller version that delivers most of the value, a different feature
   that serves the same goal for less, the same feature after the core
   flow works). Say why it beats the original for this project.

   ```
   You want comments on each project. Two concerns: comments are listed
   as out of scope in project-overview.md, and they need notifications
   and moderation to be useful, which is about three more units.

   What is the need behind it? If it is "leave a note for a teammate",
   I recommend a single notes field on the project instead: one small
   unit, one new column, and it covers that need. Full comments could
   follow once sharing exists.

   Notes field now, full comments later, or full comments now?
   ```

4. **Record the decision.**
   - **Build now:** update scope in `project-overview.md` if it changed,
     add the feature to the build plan as one or more units: rows in the
     right position with dependencies, each with the next free number
     (never renumber a unit that has a spec or is Completed). Remove it
     from Needs Spec in the tracker, then spec the right unit. Extra
     behavior joins the current unit only if it belongs to the same
     visible result and the same boundary.
   - **Later:** add it under Future Ideas in the progress tracker with
     the reason.
   - **Dropped:** add it to Out of Scope in `project-overview.md` so it
     is not proposed again.

## Step 3: Look at what exists

Read the code this unit will touch or build on: files from earlier
units, existing components, routes, schema. The spec must name real
paths and real function or component names, and reuse what is there.
For the units it depends on, read their entries in `context/log.md`:
they record the files actually created and decisions made during the
build, which may differ from the spec.

## Step 4: Close the gaps

List what this unit needs that the context files and build plan do not
answer. Typical gaps: exact form fields, validation rules, empty,
loading, and error states, failure behavior, the precise shape of an
API response, mobile behavior, wording.

Ask about them in small batches, applying the answer rule. Do not ask
about anything the context files already settle; quote the file
instead.

If there are no gaps (common for small units where the build plan and
context files settle everything), say so in one line and go straight to
Step 5. Do not invent questions to fill the step.

If the unit turns out to cross a system boundary or to be too big for
one session, propose a split and update the build plan once the user
agrees. The parts keep the number with a suffix (`04a`, `04b`); nothing
else is renumbered.

## Step 5: Write the spec

Save to `context/specs/NN-kebab-case-name.md`, using
`assets/spec-template.md`. NN is the unit's number in the build plan
(two digits, plus any suffix); the name is the build plan's unit name in
kebab-case, shortened if long. Other skills find the spec by
`context/specs/NN-*.md`, so never create two files with the same NN.

- **Goal:** one or two sentences naming the concrete output. Weak:
  "Create the auth pages." Strong: "Create sign-in and sign-up pages
  using the auth provider's components, two-panel on desktop and
  form-only on mobile, with unauthenticated users redirected to
  /sign-in."
- **Design:** every visual decision for this unit, using token names
  from `ui-context.md`: layout, components, states, responsive
  behavior. The agent should have no visual choice left to make.
- **Implementation:** one sub-section per component, route, or module:
  file path, what it receives, what it returns or renders, how it
  handles errors. Describe behavior; leave the code to `build-unit`.
- **Out of Scope:** what belongs to later units, especially what an
  agent would be tempted to add now.
- **Dependencies:** each package first needed in this unit, with its
  reason, or "None."
- **Verify when done:** one checkable condition per behavior in the
  spec, written as a trigger and a result: "When a signed-out user opens
  /, they are redirected to /sign-in", not "Auth works". Cover the
  failure and empty cases the Design and Implementation sections
  describe. Then the project's verify commands from
  `ai-workflow-rules.md`, written out in full.
- **Tests:** if `ai-workflow-rules.md` or `code-standards.md` expects
  automated tests, list the test files to add under Implementation and
  name what each covers. If the project has no tests in v1, add none.

## Step 6: Check it

Before showing the user, check the spec:

- Does anything break an invariant in `architecture.md`?
- Does every file sit in the folder that owns that responsibility?
- Does it follow `code-standards.md`, and use only tokens and
  components defined in `ui-context.md`?
- Does it stay inside the scope in `project-overview.md`?
- Could a fresh agent implement it without asking a question?

Fix what fails. If the unit cannot be built without changing a context
file, tell the user, and update that file once they agree.

## Step 7: Hand off

In `context/progress-tracker.md`, set Next Up to "Unit NN: [name], spec
written", with the name spelled exactly as in the build plan, and record
any decisions from Step 4 that affect later units.

Then give a recap of what the spec consists of, in the status voice:
the win first, one next action, then one numbered line per spec
section, under about 15 lines in all.

```
**Done:** spec for Unit 04: Save link → `context/specs/04-save-link.md`

**Next:** read the spec (3 min), then paste the prompt below into a
new session.

**Spec has:**
1. Goal — paste URL → normalized, titled, saved, shown in list
2. Design — field under top bar; inline errors in `--state-error`
3. Build — 3 files: `lib/actions/save-link.ts`, `components/save-field.tsx`,
   `lib/normalize-url.ts`
4. Out — tags, read/unread, list styling
5. Deps — zod
6. Checks — 7: duplicate URL, invalid URL, title fallback, + typecheck/lint/build

**Decided this session:** duplicates show "Already saved" with a link.
```

Then give a continuation prompt the user can paste into a new session
to build the unit, in its own fenced block. It must work with no memory
of this conversation:

```
Continue building [project name] in this folder.
Use the build-unit skill (/build-unit in Claude Code) to implement
Unit NN: [name], specified in context/specs/NN-unit-name.md.
Start by reading [CLAUDE.md or AGENTS.md] and context/progress-tracker.md.
[Only if needed: anything a fresh session must know that is not in the
files, such as a manual step the user still has to do first.]
```

Keep it under eight lines, with no secrets or personal details.
Recommend a new session when this one has grown long.

Then stop. The user starts `build-unit` after reading the spec.
