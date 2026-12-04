# Trigger Prompts

Prompts for checking that each skill fires when it should and stays
quiet when it should not. Run them by hand in a fresh session (or with
the `skill-creator` skill's description evaluation) after any change to
a skill's `description`.

"Setup" is the state of the working directory before the prompt.

## plan-app

| Setup | Prompt | Expected |
| ----- | ------ | -------- |
| Empty folder | I want to build an app that tracks my gym workouts. | plan-app |
| Empty folder | Help me plan my app idea before I start coding. | plan-app |
| Empty folder | Let's start coding a habit tracker in Next.js. | plan-app |
| Existing code, no `context/` | Set up context files for this project. | plan-app |
| Any | Write a Python script that renames all .jpg files in a folder. | none |
| Existing code, no `context/` | Fix the typo in the navbar. | none |
| Any | Write a CLAUDE.md for this repo. | none (Claude Code's `/init` covers this) |
| Build plan exists | Plan the next feature. | spec-unit, not plan-app |

## spec-unit

| Setup | Prompt | Expected |
| ----- | ------ | -------- |
| Build plan, unit 01 complete | Write the spec for the next unit. | spec-unit |
| Build plan | Spec unit 4. | spec-unit |
| Build plan | I want to add a dark mode toggle. | spec-unit (feature outside the plan) |
| Build plan | What unit is next? | spec-unit |
| No `context/` | Write a spec for a login page. | none, or plan-app first |
| Build plan | Explain what a spec is. | none |

## build-unit

| Setup | Prompt | Expected |
| ----- | ------ | -------- |
| Spec 03 written | Build unit 3. | build-unit (implement) |
| Spec 03 written | Implement the next unit. | build-unit (implement) |
| Unit 03 in progress | The sidebar doesn't collapse like the spec says. | build-unit (correct) |
| Unit 03 in progress | Unit 3 works, close it out. | build-unit (close) |
| Unit 03 in progress | Also add a search box to the sidebar. | build-unit (request outside the unit) |
| Unit 03 in progress | Add CSV export to the build plan. | spec-unit (new feature for the plan) |
| No spec for unit 05 | Build unit 5. | build-unit stops and points to spec-unit |
| Project without `context/` | Add a search box to the sidebar. | none |

## What to check beyond triggering

- plan-app asks in batches of one to four questions from one topic, and
  asks the pitch and core flow alone.
- plan-app resumes correctly from each `Status:` value in
  `context/planning-notes.md`.
- spec-unit does not read `ui-context.md` for a unit with no interface.
- build-unit reads the build plan before checking dependencies.
- build-unit's close mode moves detail to `context/log.md` and keeps the
  tracker short.
- Every skill ends with a continuation prompt in a fenced block that
  names the next skill, the unit, and the files to read, and works in a
  fresh session (paste it into one to check).
- plan-app gives a resume prompt when the user stops mid-interview.
- plan-app's consistency pass catches a planted mismatch (for example a
  folder in code-standards.md that architecture.md does not define).
- plan-app treats a hand-written `context/` with no planning notes as
  finished when the files and build plan are complete.
- spec-unit skips questions for a unit with no gaps instead of inventing
  them; its checklist items read "When ..., ...".
- Each skill ends with a recap: win first, one next action, numbered
  lines, under about 15 lines, in terse status voice; then the prompt.
- Questions, pushback, and option comparisons stay in full sentences;
  context files and specs stay full prose, never caveman.
- plan-app writes the build plan before the tracker and entry point, and
  the entry point always lists `context/specs/00-build-plan.md`.
- plan-app resumes from `Status: build plan` mid-Step 3.
- After build-unit implements, a fresh session can close the unit using
  only the spec's ticks and the tracker's In Progress line.
- Adding or splitting a unit never renumbers an existing spec.
- A feature approved mid-build appears under Needs Spec and spec-unit
  offers it before the next planned unit.
- build-unit skips commit and merge in a project without git.
- build-unit's review catches a planted out-of-scope change before the
  report.
