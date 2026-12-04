# Architecture Context

## Stack

| Layer     | Technology                  | Role   |
| --------- | --------------------------- | ------ |
| Framework | [e.g. Next.js + TypeScript] | [Role] |
| UI        | [e.g. Tailwind + shadcn/ui] | [Role] |
| Auth      | [e.g. Clerk]                | [Role] |
| Database  | [e.g. Prisma + PostgreSQL]  | [Role] |
| [Layer]   | [Technology]                | [Role] |

## System Boundaries

- `[folder]/` — [What this folder owns, and what it must never do]
- `[folder]/` — [Owns ... Must not ...]
- `[folder]/` — [Owns ... Must not ...]
- `[folder]/` — [Owns ... Must not ...]

## Storage Model

- **[Storage type, e.g. Database]:** [What lives here — e.g. metadata,
  ownership, relationships]
- **[Storage type, e.g. File storage]:** [What lives here — e.g.
  uploads, generated files]

## Auth and Access Model

- [How authentication works — e.g. Every user signs in via Clerk]
- [How ownership works — e.g. Every project has a single owner]
- [How access control works — e.g. Only the owner can mutate a project]

## Invariants

1. [Rule the codebase must never violate — e.g. Request handlers never
   run long background work]
2. [Invariant two]
3. [Invariant three]
4. [Invariant four]
