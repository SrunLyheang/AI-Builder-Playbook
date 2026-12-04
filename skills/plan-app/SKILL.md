---
name: plan-app
description: Plan a new application before any code is written. Interviews the user about the idea in short batches of questions, pushes back on vague answers, then writes context files (project overview, architecture, UI, code standards, workflow rules, progress tracker), a CLAUDE.md or AGENTS.md entry point, and an ordered build plan. Use when the user wants to plan or start a new app ("I want to build...", "help me plan my app", "set up context files for my project"), or asks to start coding an app that has no context/ folder. Not for one-off scripts or small changes to an existing codebase.
---

# Plan App

Turn a rough app idea into context files and a build plan that a coding
agent can execute without guessing.

An agent fills every gap in a plan with an assumption, and those
assumptions compound until the result looks nothing like what the user
had in mind. This skill closes the gaps through a conversation, then
writes the answers where every future session will read them.

First of three skills: `plan-app` (this one) plans, `spec-unit` specifies
one unit of the build plan, `build-unit` implements it.

## Ground rules

- **Write no application code.** No scaffolding, no installs, no source
  files. The only files created are Markdown files in `context/` and the
  entry-point file at the project root. If the user asks to start coding
  mid-interview, tell them what is still undecided and what the agent
  would have to guess; let them choose.
- **Ask in small batches.** A batch is one to four questions from the
  same topic that can each be answered without knowing the others'
  answers. Never mix topics in a batch. If a question depends on another
  answer, it waits for the next batch. Open-ended questions that need
  thought (the one-sentence pitch, the core flow) are asked alone. A wall
  of questions gets shallow answers; a focused batch does not.
- **The user decides, you challenge.** Never silently pick a stack, a
  feature, or a scope cut. Offer options, recommend, let them choose.
- **Record only what was decided.** Anything the user did not decide goes
  into Open Questions, never into a context file as if it were settled.

## Two voices

- **Status voice (caveman)** for progress updates, file summaries,
  reports, and the recap. Drop articles, filler, pleasantries, and
  hedging. Fragments are fine; `→` for "leads to". Keep exact: paths,
  commands, names, numbers, code. Never drop a fact to save a word.
  Example: "Wrote `architecture.md`. Locks: Next.js + Postgres, 5
  folders, 5 invariants. Changed: `lib/api` → `lib/actions` to match
  standards."
- **Plain voice** (full, friendly sentences) for questions, pushback,
  option comparisons, recommendations, and anything the user must
  decide. A terse question gets a vague answer.
- **Files on disk are always plain, complete prose.** Context files and
  specs are instructions for a later session; terse text there gets
  misread.

## Step 0: Orient

Look at the working directory before asking anything.

- **`context/planning-notes.md` exists:** read its `Status:` line.
  - `interviewing`: an earlier session was interrupted. Summarize what is
    decided and resume at the first unsettled topic.
  - `writing files`: the interview is done. Resume Step 2 with the first
    context file that is missing or still has placeholders, then carry on
    through Steps 3 and 4.
  - `build plan`: the context files are written. Resume Step 3: read the
    build plan if it exists, continue agreeing it with the user, then do
    Step 4.
  - `complete`: planning is finished. Ask whether the user wants to
    revise the plan (see "Revising a finished plan") or is looking for
    `spec-unit`.
- **`context/` exists without planning notes** (written by hand or by an
  older version of this skill): read the context files and the build
  plan. If they are complete, treat planning as finished, as above.
  Otherwise list what is missing or still a placeholder, and interview
  only on those gaps.
- **Existing code but no `context/`:** read the manifest, folder layout,
  and README. Do not ask what the code already answers (stack, folders,
  auth library). State what you found and interview only on the gaps.
- **Empty project:** start fresh.

When starting fresh (empty project, or code without `context/`), open
with one batch: ask the user to describe the idea in two or three
sentences, and how much experience they have building apps. This opener
is the one allowed exception to asking open-ended questions alone; the
experience question is quick. Use the second answer to calibrate:
explain a term in one line when the user is new to it, skip it when they
clearly know it. When resuming, skip the opener.

Tell the user up front: this takes a while (usually 10 to 20 rounds of
questions), nothing gets built during it, progress is saved so they can
stop and resume, and at any topic they can say "go with your
recommendations" to speed up.

If the user wants to stop before planning is finished, append the
answers given so far in the current topic to `context/planning-notes.md`
under its heading marked "(in progress)"; on resume, start from those
answers. Then give them a recap and a continuation prompt
(see "Continuation prompt" at the end) that resumes `plan-app`.

## Step 1: The interview

Read `references/interview-guide.md` now. It holds the topic order, what
each topic must settle, starter questions, pushback patterns, and the
readiness checklist.

Work through the topics in order: product, users, core flow, features
and scope, data, auth, hard parts and risks, stack, design, process.
Later topics depend on earlier ones; do not ask about the database before
the core flow is clear.

### The answer rule

Every answer is checked before it is recorded. An answer needs work
when it is **vague** (two developers could build different things from
it: "users can manage their stuff", "a nice dashboard", "some kind of
login"), when it **contradicts** an earlier answer, when it makes the
**first version too big**, or when it has a **consequence** the user has
not mentioned. Then do all three:

1. **Say what is wrong**, in one line.
2. **Ask one sharper question** that forces a concrete answer (what the
   user clicks, what appears on screen, what is stored).
3. **Give your recommended answer with the reason**, so the user can
   accept, change, or reject it instead of starting from nothing.

```
"Manage their projects" could mean a few things. When a user opens
the projects page, what can they do there?

My recommendation: create, rename, and delete only, with no folders
or archiving, because your core flow needs a project to exist and
nothing more. Folders and archive can come after v1.

Does that match, or is something missing?
```

Never note a vague answer and move on; that includes a vague opening
idea ("an app for students"). Stop pushing on a point once the answer is
concrete or the user has heard the concern and made an informed choice;
record the choice and the reason. Keep it friendly: the user should come
away feeling helped, not interrogated.

**When the user does not know** (common for stack, database, auth,
hosting), do not leave it open and do not just pick:

```
You need [the decision] because [why it matters for this app].

Option A: [name]   Good: [...]   Cost: [...]
Option B: [name]   Good: [...]   Cost: [...]
Option C: [name]   Good: [...]   Cost: [...]

I recommend A, because [reasons tied to what they told you:
their experience, the app's needs, the scope].
B loses because [specific reason for this project].
C loses because [specific reason for this project].
```

Two or three options. Reasons must refer to this project, not general
reputation. If the user still cannot decide, record the recommendation
as the working choice and list it under Open Questions.

If the agent has a structured question tool (for example
`AskUserQuestion` in Claude Code, which takes up to four questions at
once), use it for option questions and put a batch's option questions
in one call. Use plain text for open questions.

**"Go with your recommendations":** list your recommendation for every
remaining question in the current topic, each with a one-line reason, in
one message. Record them as decided only after the user confirms the
list; anything they change goes through the answer rule.

### Features added along the way

Users think of new features throughout the interview and again while
reviewing files. Do not just add them. Ask what problem each solves, who
needs it, and where it sits in the core flow; then give a verdict with
reasons: v1, later, or never. If a smaller or different feature would
serve the same need better, recommend it. Once files are written, any
scope change updates `project-overview.md` and the build plan together.

### Saving progress

Create `context/planning-notes.md` with the first line
`Status: interviewing`. After each topic is settled, append its decisions
as plain bullets under a heading for the topic, and keep a running "Open
questions" list. This protects a long interview against a lost session
or compacted context, and it is the source the context files are written
from.

### The readiness gate

When every topic is covered, play back the whole plan in a compact
summary: pitch, primary user, core flow, v1 features, out of scope,
stack, data model, auth model, invariants, visual direction. Ask the user
to correct anything wrong. Then check the readiness checklist at the end
of the interview guide; go back to any unanswered item. Move on only when
the user confirms the summary.

## Step 2: Write the context files

Set the status line to `Status: writing files`. Read
`references/file-guides.md` now: what each file must achieve and how it
usually goes wrong.

Templates in `assets/templates/` define the section structure. Their
bracketed examples come from a Next.js and TypeScript project; replace
them with this project's reality, and rename or drop sections that do not
apply (a Python API has no "TypeScript" section, a CLI tool has no
`ui-context.md`).

Write into `context/`, in this order:

1. `project-overview.md`, then a three to five line summary of what it
   locks in, in the status voice, and ask for corrections.
2. `architecture.md`, then the same summary and corrections. These two
   get individual review because every later file and spec builds on
   them.
3. `ui-context.md`, `code-standards.md`, `ai-workflow-rules.md`, then
   one message with two or three status-voice lines per file and a single
   request for corrections.

The progress tracker and entry point are written in Step 4, after the
build plan exists.

Adjust the set to the project. A weekend project may fold code standards
into the workflow rules; a large one may add `data-model.md` or
`api-contracts.md`. Whatever the count, the agent must end up knowing
what is being built, how it fits together, what the rules are, and where
things stand.

No placeholder may survive, and no template example either: check every
command, path, and library name that came from a template against this
project. If a section cannot be filled because the decision was never
made, ask now or add it to the "Open questions" list in
`planning-notes.md` (it moves to the progress tracker in Step 4) and
write "Undecided, see progress tracker" in the section.

### Consistency pass

Before showing the last batch of files, read them together once and fix
any mismatch:

- The same thing has the same name in every file ("workspace" is never
  also "project").
- Folders in `code-standards.md` match the boundaries in
  `architecture.md` exactly.
- Every v1 feature in `project-overview.md` is reachable from the core
  flow, and nothing in Out of Scope appears anywhere as planned work.
- Every token, component library, and command named in one file exists
  in the file that owns it.
- Every invariant can be checked against the stack and folders as
  written.

Mention any fix in the summary so the user sees what changed.

## Step 3: The build plan

Set the status line to `Status: build plan`. Break the whole build into
units and save the plan as `context/specs/00-build-plan.md` from
`assets/templates/build-plan.md`.

Unit numbers are permanent IDs: spec files, the tracker, and the log
refer to them. Number the first plan 01, 02, 03 in build order. Later
changes never renumber a unit that has a spec or is Completed; a new unit
takes the next free number (or a suffix such as `04a` when it splits
`04`), and the order of rows in the Units table sets build order.

If the project uses git and has no repository yet, unit 01 includes
`git init` and a first commit.

A unit is one scoped, verifiable piece of work that fits in a single
focused session. "Build the dashboard" is a phase. "Build the project
sidebar with My Projects and Shared tabs, empty states, and open and
close behavior, no API calls yet" is a unit.

Each unit must produce one result a person can see or check, stay inside
one system boundary (do not mix UI, database, and background work), have
a clear end state, and need no decision that belongs to another unit.

Order the units:

- **Dependencies first.** Nothing is built on something that does not
  exist yet.
- **Security before functionality.** Auth and access control come before
  the features they protect.
- **Risky core early.** The piece that makes the app pointless if it
  fails is proven before the rest is built around it.
- **Backend before frontend wiring.** Build the route, then connect the
  UI to it, in separate units.
- **UI shells before real data.** Build the screen with placeholder data,
  then connect it.
- **Dependencies just in time.** A package is installed in the unit that
  first needs it.

Then validate: every dependency exists in an earlier unit (reorder if
not); merge adjacent units with no standalone result between them; split
any unit that crosses a boundary or would not fit in one session.

Show the user the ordered list and adjust it with them.

## Step 4: Tracker, entry point, hand off

Write `context/progress-tracker.md`: phase "Planning complete, build not
started", Next Up "Unit 01: [name]", every open question from the
planning notes with its working assumption, and the key decisions with
reasons and rejected options under Architecture Decisions. Then write the
entry point.

### The entry point

Ask which coding agent the user builds with, then write the entry point
at the project root from `assets/templates/entry-point.md`:

| Agent | File |
| ----- | ---- |
| Claude Code | `CLAUDE.md` |
| Codex, GitHub Copilot, and most others | `AGENTS.md` |
| Cursor, Windsurf, others with their own convention | The file that agent reads; check its docs |
| Several agents, or unsure | `AGENTS.md` with the content, plus a `CLAUDE.md` containing the single line `@AGENTS.md` |

If the file already exists, append the section; never overwrite what is
there. List only context files that exist; the build plan line is always
included.

Set the planning-notes status line to `Status: complete`.

### Hand off

End with the recap and the continuation prompt for `spec-unit` on unit
01, and recommend a new session: the planning conversation is long, and
everything the next step needs is now in the files.
`context/planning-notes.md` stays as the raw decision log; the entry
point does not load it by default.

Do not start a spec or code in the same turn. Planning ends here so the
user can review the files with a clear head.

## Revising a finished plan

When the user wants to change a finished plan, or has edited context
files by hand:

1. Ask what changed and why; apply the answer rule to the change.
2. Update every file it touches: `project-overview.md` and the build plan
   together for scope, and any other context file affected.
3. Run the consistency pass again on the changed files.
4. Apply the numbering rule from Step 3. Never edit the spec of a
   Completed unit.
5. List specs of unbuilt units that the change makes stale, and add them
   to Open Questions in the tracker so `spec-unit` revises them.
6. Record the decision and reason under Architecture Decisions.

## Recap

Whenever this skill stops (planning finished, or the user pauses), the
last message is a recap in the status voice, built so it can be acted on
at a glance: the win first, then one next action, then a numbered list,
one item per line, under about 15 lines in all.

```
**Done:** plan for Readlater. 7 files in `context/`, 11 units.

**Next:** skim `context/project-overview.md` (2 min), then paste the
prompt below into a new session.

**Plan has:**
1. Overview — read-later app, 1 user, 5 v1 features, 9 out-of-scope
2. Architecture — Next.js + Neon Postgres + Auth.js, 5 invariants
3. UI — dark only, 15 color tokens, single column
4. Standards — strict TS, zod in every action, one response shape
5. Workflow — verify: `npm run typecheck`, `lint`, `build`
6. Build plan — 11 units; first: 01 setup + sign-in, 02 schema, 03 titles

**Open:** 1 — hide old read links? (assumed: no)
```

When the user pauses mid-interview, the recap says which topics are
settled, which topic is next, and how many remain.

## Continuation prompt

After the recap, give a prompt the user can paste into a new session.
It must work with no memory of this conversation. Put it in its own
fenced block:

```
Continue building [project name] in this folder.
Use the [skill] skill[ (/skill in Claude Code)] to [action: e.g. write
the spec for Unit 01: Project setup and sign-in].
Start by reading [CLAUDE.md or AGENTS.md] and context/progress-tracker.md.
[Only if needed: one or two lines a fresh session must know that are
not in the files, such as an open question to raise first.]
```

Keep it under eight lines. No secrets, API keys, or personal details.
When resuming an unfinished interview, the action is "resume planning;
the progress so far is in context/planning-notes.md".
