# Unit 01: Project setup and GitHub sign-in

## Goal

Create the git repository and a Next.js 15 app with Tailwind,
shadcn/ui, and the color tokens, where every page except `/sign-in`
requires a session and `/sign-in` signs in with GitHub through Auth.js
v5.

## Design

- `/sign-in`: centered card on `--bg-base`, max width 360px,
  `--bg-surface`, radius 8px. App name (20px semibold), one line in
  `--text-muted` ("Save links. Read them later."), and a full-width
  "Continue with GitHub" button in `--accent-primary` with
  `--accent-fg` text and the Lucide `Github` icon at 18px.
- `/`: top bar with "Readlater" on the left and the avatar menu on the
  right (avatar 28px, menu with "Sign out"). Below it, the empty-state
  text "Nothing to read. Paste a link above." in `--text-muted`. No save
  field yet.
- Sign-in error (GitHub denied or failed): inline message in
  `--state-error` under the button: "Sign-in failed. Try again."

## Implementation

### Setup

Run `git init`. Scaffold with `npx create-next-app@15` (TypeScript, App
Router, Tailwind, ESLint, no `src/` folder), add `typecheck`
(`tsc --noEmit`) to the package scripts, initialize shadcn/ui, and make
a first commit before the unit's own work.

### Tokens

`app/globals.css`: every token from `ui-context.md` as a CSS custom
property, mapped into Tailwind's theme so classes such as `bg-surface`
and `text-muted` exist.

### Auth

`auth.ts` at the root: Auth.js v5 with the GitHub provider, reading
`AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET` from the environment, JWT
sessions, and `pages: { signIn: "/sign-in", error: "/sign-in" }` so
failures return to the sign-in page with `?error=`. The session exposes
the GitHub account id as `session.user.id`. Export `auth`, `signIn`,
`signOut`.

`middleware.ts` redirects any request without a session to `/sign-in`.
Its `matcher` excludes `/sign-in`, `/api/auth/*`, `/_next/static/*`,
`/_next/image/*`, and `/favicon.ico`, so the sign-in page loads its
styles and scripts.

### Pages

- `app/sign-in/page.tsx`: the card above; the button submits a server
  action calling `signIn("github", { redirectTo: "/" })`. Reads
  `?error=` to show the error line.
- `app/page.tsx`: server component; renders `components/top-bar.tsx`
  and the empty state.
- `components/top-bar.tsx`: receives `user: { name, image }`; avatar
  menu uses shadcn `DropdownMenu`; "Sign out" calls `signOut`.

### Environment

`.env.example` listing `AUTH_SECRET`, `AUTH_GITHUB_ID`,
`AUTH_GITHUB_SECRET`, with a comment on where to create the GitHub
OAuth app.

## Out of Scope

- Database and any persistence beyond the Auth.js JWT session
- Queue / Read tabs, the save field
- Any sign-in method other than GitHub

## Dependencies

- Next.js 15 scaffold via create-next-app (next, react, typescript,
  tailwindcss, eslint) — the app itself
- next-auth v5 — GitHub sign-in and sessions. v5 may be published under
  a pre-release tag; install the current v5 release and record the exact
  version in the log
- shadcn/ui (button, dropdown-menu, avatar) — base components
- lucide-react — icons

## Verify when done

- [ ] The project is a git repository with a first commit
- [ ] When a signed-out user opens `/`, they are redirected to `/sign-in`
- [ ] When `/sign-in` loads, its styles apply (no unstyled page)
- [ ] When sign-in with GitHub succeeds, `/` shows the avatar and the empty state
- [ ] When the user picks "Sign out", they land on `/sign-in`
- [ ] When the user denies access on GitHub, the error line appears under the button
- [ ] No raw hex values in `components/` or `app/` outside `globals.css`
- [ ] No console or runtime errors
- [ ] `npm run typecheck` passes
- [ ] `npm run lint` passes
- [ ] `npm run build` passes
