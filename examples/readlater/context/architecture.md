# Architecture Context

## Stack

| Layer      | Technology                         | Role |
| ---------- | ---------------------------------- | ---- |
| Framework  | Next.js 15 (App Router), TypeScript | Pages, server actions, route handlers |
| UI         | Tailwind CSS 4 + shadcn/ui         | Styling and base components |
| Auth       | Auth.js with GitHub provider       | Sign-in and session |
| Database   | Postgres on Neon (free tier)       | Users, links, tags |
| ORM        | Drizzle ORM                        | Schema, migrations, queries |
| Hosting    | Vercel (hobby tier)                | Deploys from the main branch |

## System Boundaries

- `app/` — routes and pages only. Calls functions in `lib/`; never
  imports the database client.
- `components/` — UI components. No data fetching, no server actions.
- `lib/db/` — owns every database query and the Drizzle schema. Nothing
  else imports the database client.
- `lib/actions/` — server actions. Validate input, check the session,
  then call `lib/db/`.
- `lib/fetch-title.ts` — the only code that makes outbound HTTP
  requests to saved URLs.

## Storage Model

- **Postgres:** users (from Auth.js), links (url, title, read_at,
  created_at, user_id), tags (name, user_id), link_tags (link_id,
  tag_id). Unique (user_id, url).
- **No file storage.** Nothing but text is stored.

## Auth and Access Model

- Every page except `/sign-in` requires a session.
- Every link and tag belongs to exactly one user.
- Every query in `lib/db/` takes `userId` and filters by it.

## Invariants

1. Every query on links or tags filters by the session user's id.
2. Every server action validates its input with zod before any logic.
3. Only `lib/db/` imports the database client.
4. Title fetching times out after 3 seconds and never blocks saving: on
   failure the URL is stored as the title.
5. Components use color tokens from `ui-context.md`, never raw values.
