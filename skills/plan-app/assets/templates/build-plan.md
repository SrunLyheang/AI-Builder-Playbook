# Build Plan

Units are built in the order of the rows below. Each unit gets its own
spec file in `context/specs/`, written just before it is built. Status
lives in `context/progress-tracker.md`, not here.

Unit numbers are permanent IDs. Never renumber a unit that has a spec
or is Completed; a new unit takes the next free number, or a suffix
such as `04a` when it splits unit 04.

## Units

| #  | Unit name | Boundary                          | Depends on |
| -- | --------- | --------------------------------- | ---------- |
| 01 | [name]    | [e.g. UI / API / database / auth] | —          |
| 02 | [name]    | [boundary]                        | 01         |

## Unit Details

### Unit 01: [Unit name]

- **Builds:** [The one visible, verifiable result this unit produces]
- **Not in this unit:** [What is deliberately left for a later unit]
- **New dependencies:** [Packages first needed here, or "none"]
- **Done when:** [One-line end state a person can check]

### Unit 02: [Unit name]

- **Builds:**
- **Not in this unit:**
- **New dependencies:**
- **Done when:**
