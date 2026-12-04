# Build Plan

Units are built in the order of the rows below. Each unit gets its own
spec file in `context/specs/`, written just before it is built. Status
lives in `context/progress-tracker.md`, not here.

Unit numbers are permanent IDs. Never renumber a unit that has a spec
or is Completed; a new unit takes the next free number, or a suffix
such as `04a` when it splits unit 04.

## Units

| #  | Unit name                          | Boundary | Depends on |
| -- | ---------------------------------- | -------- | ---------- |
| 01 | Project setup and GitHub sign-in   | Auth     | —          |
| 02 | Links schema and queries           | Database | 01         |
| 03 | Title fetcher                      | Server   | 01         |
| 04 | Save link action                   | Server   | 02, 03     |
| 05 | Save field                         | UI       | 04         |
| 06 | Read, unread, and delete actions   | Server   | 02         |
| 07 | Queue and Read views               | UI       | 05, 06     |
| 08 | Tags schema, queries, and actions  | Database | 02         |
| 09 | Tag editing on link rows           | UI       | 07, 08     |
| 10 | Filter and search queries          | Database | 08         |
| 11 | Filter and search bar              | UI       | 09, 10     |

## Unit Details

### Unit 01: Project setup and GitHub sign-in

- **Builds:** `git init` and a first commit; a Next.js 15 app where `/`
  requires a session and `/sign-in` signs in with GitHub.
- **Not in this unit:** any link data, the Queue / Read tabs.
- **New dependencies:** Next.js 15 scaffold (create-next-app), Auth.js
  v5 (next-auth), Tailwind, shadcn/ui, lucide-react.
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

### Unit 04: Save link action

- **Builds:** `lib/actions/save-link.ts` and `lib/normalize-url.ts`: a
  URL is validated, normalized, titled, and stored; duplicates return an
  error naming the existing link.
- **Not in this unit:** any UI.
- **New dependencies:** zod.
- **Done when:** a script calling the action saves a link, rejects a
  duplicate, and rejects an invalid URL.

### Unit 05: Save field

- **Builds:** the save field under the top bar, calling the unit 04
  action, with inline errors; saved links appear in a plain list.
- **Not in this unit:** read/unread, delete, list styling.
- **New dependencies:** none.
- **Done when:** pasting a URL and pressing Save shows it at the top of
  the list; errors show under the field.

### Unit 06: Read, unread, and delete actions

- **Builds:** server actions to mark a link read or unread and to delete
  it, each checking ownership.
- **Not in this unit:** any UI.
- **New dependencies:** none.
- **Done when:** a script exercises each action, and an action on
  another user's link is refused.

### Unit 07: Queue and Read views

- **Builds:** Queue and Read tabs, styled link rows, read/unread and
  delete buttons wired to unit 06, delete confirmation, empty and loading
  states.
- **Not in this unit:** tags, search.
- **New dependencies:** none.
- **Done when:** a link moves between Queue and Read and can be deleted.

### Unit 08: Tags schema, queries, and actions

- **Builds:** tags and link_tags tables, queries, and actions to add and
  remove a tag (lowercase, max 5 per link).
- **Not in this unit:** any UI, filtering.
- **New dependencies:** none.
- **Done when:** a script adds and removes tags and the limit is enforced.

### Unit 09: Tag editing on link rows

- **Builds:** tag chips on each row and an inline editor calling the
  unit 08 actions.
- **Not in this unit:** filtering by tag.
- **New dependencies:** none.
- **Done when:** tags added on a row persist after reload.

### Unit 10: Filter and search queries

- **Builds:** list queries filtered by one tag and by title substring,
  scoped by `userId`.
- **Not in this unit:** any UI.
- **New dependencies:** none.
- **Done when:** with 500 seeded links, both queries return in under
  200 ms.

### Unit 11: Filter and search bar

- **Builds:** a tag filter and a title search above the queue, both
  reflected in the URL query string, using the unit 10 queries.
- **Not in this unit:** search inside page content.
- **New dependencies:** none.
- **Done when:** with 500 seeded links, filter and search respond in
  under one second.
