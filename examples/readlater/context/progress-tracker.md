# Progress Tracker

Read at the start of every session, so keep it under about 80 lines.
When a unit is closed, move its detail to `context/log.md` and leave one
line under Completed. Write unit names exactly as in the build plan.

## Current Phase

- Planning complete, build not started

## Completed

- None yet.

## In Progress

- None yet.

## Next Up

- Unit 01: Project setup and GitHub sign-in, spec written

## Needs Spec

- None yet.

## Open Questions

- Should read links older than a year be hidden? Working assumption: no,
  Read shows everything.

## Architecture Decisions

- Postgres on Neon over SQLite: Vercel has no persistent disk; Neon's
  free tier covers one user. Rejected Supabase: brings its own auth,
  which duplicates Auth.js.
- Auth.js with GitHub only: the user already has GitHub; no password
  storage to secure. Rejected email magic link: needs an email service.
- Server actions over an API: no other client exists in v1.

## Future Ideas

- Browser extension — deferred until the web flow is proven.
- Import from Pocket — deferred; no user need in v1.

## Session Notes

- The user is new to Drizzle; explain migration commands when first used.
