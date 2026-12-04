# Code Standards

## General

- One responsibility per module; files under about 200 lines.
- Fix root causes; no workarounds layered on top.

## TypeScript

- `strict: true`. No `any`; use explicit types or `unknown` plus a zod
  parse.
- Types for database rows come from the Drizzle schema, never redefined.

## Next.js

- Server components by default; `"use client"` only for interactivity.
- Mutations go through server actions in `lib/actions/`, not route
  handlers.

## Styling

- Tailwind classes that map to the tokens in `ui-context.md`; no raw
  hex values in components.

## Server Actions

- Order: parse input with zod → read session → call `lib/db/`.
- Return shape: `{ ok: true, data } | { ok: false, error: string }`.
- Never throw to the client; return `{ ok: false, error }` with a
  message the UI can show.

## Naming

- Files: kebab-case. Components: PascalCase. Functions: camelCase verbs.
- Database tables and columns: snake_case.

## Data and Storage

- All schema changes go through Drizzle migrations.
- URLs are stored normalized (lowercase host, no trailing slash, no
  `utm_*` parameters).

## File Organization

- `app/` — routes and pages
- `components/` — UI components; `components/ui/` for shadcn
- `lib/db/` — schema and queries
- `lib/actions/` — server actions
- `lib/fetch-title.ts` — outbound title fetching
- `auth.ts`, `middleware.ts` (root) — auth config and route protection
