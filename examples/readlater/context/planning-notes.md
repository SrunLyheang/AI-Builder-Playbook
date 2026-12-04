Status: complete

# Planning Notes

## Product
- Save links from any device and read them later; replaces emailing links to self.

## Users
- One person: the user. No second user type in v1.

## Core flow
- Sign in with GitHub → paste URL → Save → tag → open → mark read.
- Title fetch failure: store the URL as title, never block saving.

## Features and scope
- v1: save, tag, mark read, filter by tag, title search.
- Never: sharing, reader view. Later: browser extension, Pocket import.

## Data
- links, tags, link_tags; unique (user_id, url). No users table: user_id = GitHub id from session.

## Auth
- GitHub only; every record owned by one user.

## Hard parts
- Title fetching: 3 s timeout, server only. Built as an early unit.

## Stack
- Next.js + TS, Tailwind + shadcn, Auth.js, Neon Postgres, Drizzle, Vercel.

## Design
- Dark only, single column, warm amber accent.

## Process
- npm run typecheck / lint / build. Git: no repo yet → unit 01 runs git init. Branch per unit, merge on close.

## Open questions
- Hide old read links? Assumption: no.
