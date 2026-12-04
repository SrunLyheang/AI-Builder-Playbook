# File Guides

What each context file is for, what good looks like, and how it usually
goes wrong. The section structure is in the matching template. Write
every file from `context/planning-notes.md` and the conversation. Do not add decisions the user never made.

General rules for all files:

- Be specific and concrete. "Fast" and "clean" tell an agent nothing.
- Write for a reader with no memory of the conversation.
- Keep each file short enough to be read at the start of every session.
  A file that runs past two screens usually contains explanation that
  belongs in the planning notes.
- Use the same names everywhere. If the overview says "workspace", the
  architecture file does not say "project".

---

## project-overview.md

**Job:** defines what is being built and why. The agent uses it to
resolve ambiguity in a spec.

**Good looks like**

- Goals are measurable: "A user can import a 1,000-row file in under ten
  seconds", not "Make importing easy".
- The user flow has no gaps; every step names what the user does and
  what they see.
- Out of scope is long and explicit. Include the things a reasonable
  agent would add unprompted: dark mode toggle, admin panel, email
  notifications, tests for everything, analytics, internationalization.
- Success criteria can be checked: "A signed-in user can create and open
  a project."

**Common failure:** an out-of-scope section with two vague lines. This
section is what prevents scope creep, so treat it as the most important
part of the file.

## architecture.md

**Job:** defines the stack, the system boundaries, the storage model,
the auth model, and the invariants. This is the most important file;
without it the agent makes reasonable-looking decisions that slowly
corrupt the codebase.

**Good looks like**

- Every technology has a stated role, and pinned major versions where
  the version changes how code is written.
- Boundaries say what a folder owns and what it must not do:
  "`lib/db/` owns all database queries. No other folder imports the
  database client."
- The storage model leaves no doubt about what lives where.
- At least four invariants, written as rules: "Every mutation verifies
  the caller owns the resource before changing it."

**Common failure:** invariants written as preferences ("try to keep
handlers small"). If a violation could not be pointed at in a code
review, rewrite it.

## ui-context.md

**Job:** defines the visual language so the agent never makes a visual
decision by itself.

**Good looks like**

- Every color the app needs is a named token: backgrounds, surfaces,
  text levels, accent and its hover state, border, focus ring, disabled,
  error, success, warning. The template's table is the minimum; add rows,
  never leave one for the agent to invent.
- Layout patterns describe this app's real structure: how the sidebar
  behaves, how modals open, what the navbar holds, what changes on
  mobile.
- States are covered: empty, loading, error.

**Common failure:** a palette with five colors, leaving the agent to
invent a hover color or a disabled state.

Omit this file for projects without an interface, and remove it from the
entry point.

## code-standards.md

**Job:** keeps the code consistent from the first unit to the last, so
unit twenty looks like unit five.

**Good looks like**

- Rules are checkable: "No `any`; use explicit types", "Every route
  validates input with a schema before any logic runs".
- One standard response shape and one error-handling pattern, shown in a
  few lines.
- Naming conventions for files, components, functions, and database
  fields.
- File organization matches the boundaries in `architecture.md` exactly.

**Common failure:** generic advice ("write clean code"). Each rule
should be one the agent could otherwise get wrong in this stack.

## ai-workflow-rules.md

**Job:** makes the agent disciplined: how to scope work, when to split
it, what to do when a requirement is missing, what to verify.

**Good looks like**

- Imperative commands: "Work on one unit at a time."
- The missing-requirements section says exactly what to do: stop, add
  the question to the progress tracker, ask the user.
- Protected files are listed by path.
- The Verify Commands section names this project's real commands; no
  template example survives.

**Common failure:** leaving the template's generic text. The "when to
split" list and the protected files must come from this project.

## progress-tracker.md

**Job:** restores full context at the start of every session. It is the
one file that changes constantly, and it is read every session, so it
must stay short (under about 80 lines). Detail about finished units
moves to `context/log.md` when each unit is closed.

**At the end of planning it should hold**

- Current phase: Planning complete, build not started
- Next up: Unit 01 and its name, spelled as in the build plan
- Needs spec: empty
- Open questions: everything left undecided, each with its working
  assumption
- Architecture decisions: each significant choice with the reason, and
  the options that were rejected and why
- Future ideas: features deferred during the interview, with the reason
- Session notes: anything a fresh session needs to know

**Common failure:** dropping the reasons. "Chose Postgres" is far less
useful to a later session than "Chose Postgres over MongoDB because the
data is relational and the user already knows SQL".

## Entry point (CLAUDE.md / AGENTS.md)

**Job:** the file the agent reads first. It says which context file to
read for which kind of task, so a session loads only what it needs: the
progress tracker and architecture always, the rest when the task touches
them.

Keep it short and keep the template's tiers. List only context files
that exist; the build plan line is always included.
If the file already exists, append this section and leave the rest
untouched.
