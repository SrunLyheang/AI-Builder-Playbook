# Code Standards

Section headings below are examples from a TypeScript and Next.js
project. Rename them for this project's stack and drop any that do not
apply.

## General

- [Principle — e.g. Keep modules small and single-purpose]
- [Principle — e.g. Fix root causes; do not layer workarounds]

## [Language — e.g. TypeScript]

- [Rule — e.g. Strict mode everywhere]
- [Rule — e.g. No any; use explicit types]
- [Rule — e.g. Validate external input at system boundaries]

## [Framework — e.g. Next.js]

- [Convention — e.g. Default to server components]
- [Convention — e.g. Add "use client" only for browser interactivity]

## Styling

- [Rule — e.g. Use color tokens from ui-context.md; no hardcoded values]
- [Rule — e.g. Use the border radius scale in ui-context.md]

## [API Routes / Handlers]

- [Rule — e.g. Validate input with a schema before any logic runs]
- [Rule — e.g. Check auth and ownership before any mutation]
- Response shape: [the one standard shape, shown in a few lines]
- Errors: [the one error-handling pattern]

## Naming

- Files: [e.g. kebab-case.ts]
- Components / classes: [e.g. PascalCase]
- Functions: [e.g. camelCase verbs]
- Database fields: [e.g. snake_case]

## Data and Storage

- [Rule — e.g. Metadata belongs in the database]
- [Rule — e.g. Large files go to file storage, never the database]

## File Organization

Must match the boundaries in `architecture.md` exactly.

- `[folder]/` — [What belongs here]
- `[folder]/` — [What belongs here]
