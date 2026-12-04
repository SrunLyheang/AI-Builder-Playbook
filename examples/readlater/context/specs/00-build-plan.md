# Build Plan

Units are built in this order. Each unit gets its own spec file in
`context/specs/`, written just before it is built. Status lives in
`context/progress-tracker.md`, not here.

## Units

| #  | Unit name                        | Boundary       | Depends on |
| -- | -------------------------------- | -------------- | ---------- |
| 01 | Project setup and GitHub sign-in | Auth           | —          |
| 02 | Links schema and queries         | Database       | 01         |
| 03 | Title fetcher                    | Server utility | 01         |
| 04 | Save link action and field       | Action + UI    | 02, 03     |
| 05 | Queue list with read/unread      | UI + action    | 04         |
| 06 | Tags                             | Database + UI  | 05         |
| 07 | Tag filter and title search      | UI + query     | 06         |

## Unit Details

### Unit 01: Project setup and GitHub sign-in

- **Builds:** a Next.js app where `/` requires a session and `/sign-in`
  signs in with GitHub.
- **Not in this unit:** any link data, the top bar's tabs.
- **New dependencies:** next-auth, Tailwind, shadcn/ui init.
- **Done when:** a signed-out visit to `/` lands on `/sign-in`, and
  signing in shows an empty page with the avatar menu.

### Unit 02: Links schema and queries

- **Builds:** Drizzle schema for links and `lib/db/links.ts` with
  create, list, mark read/unread, delete, all scoped by `userId`.
- **Not in this unit:** tags, any UI.
- **New dependencies:** drizzle-orm, drizzle-kit, @neondatabase/serverless.
- **Done when:** the migration applies and a script exercises each query.

### Unit 03: Title fetcher

- **Builds:** `lib/fetch-title.ts`: returns the page title or `null`
  within 3 seconds.
- **Not in this unit:** saving anything.
- **New dependencies:** none.
- **Done when:** a known page returns its title, a dead URL returns
  `null` within 3 seconds.

### Unit 04: Save link action and field

- **Builds:** the save field under the top bar and `lib/actions/save-link.ts`;
  a pasted URL is normalized, titled, stored, and appears in a plain list.
- **Not in this unit:** read/unread, delete, tags, styling of the list.
- **New dependencies:** zod.
- **Done when:** saving a URL shows it with its title; a duplicate shows
  "Already saved"; an invalid URL shows an inline error.

### Unit 05: Queue list with read/unread

- **Builds:** Queue and Read tabs, styled link rows, mark read/unread,
  delete with confirmation, empty and loading states.
- **Not in this unit:** tags, search.
- **New dependencies:** none.
- **Done when:** a link moves between Queue and Read and can be deleted.

### Unit 06: Tags

- **Builds:** tags schema and queries, adding and removing tags from a
  link row (max 5, lowercase).
- **Not in this unit:** filtering by tag.
- **New dependencies:** none.
- **Done when:** tags persist on a link and the limit is enforced.

### Unit 07: Tag filter and title search

- **Builds:** a tag filter and a title search above the queue, both
  reflected in the URL query string.
- **Not in this unit:** search inside page content.
- **New dependencies:** none.
- **Done when:** with 500 seeded links, filter and search respond in
  under one second.
