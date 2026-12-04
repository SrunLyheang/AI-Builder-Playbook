# UI Context

## Theme

[Describe the visual language — e.g. Dark only, no light mode. A dark
technical workspace: near-black backgrounds, layered surfaces, and vivid
accent colors for interactive elements.]

## Colors

All components use these tokens; no hardcoded color values. This table
is the minimum: add a row for any other color the app needs.

| Role             | Token              | Value    |
| ---------------- | ------------------ | -------- |
| Page background  | `--bg-base`        | `#[hex]` |
| Surface          | `--bg-surface`     | `#[hex]` |
| Raised surface   | `--bg-raised`      | `#[hex]` |
| Overlay backdrop | `--bg-overlay`     | `[rgba]` |
| Primary text     | `--text-primary`   | `#[hex]` |
| Muted text       | `--text-muted`     | `#[hex]` |
| Primary accent   | `--accent-primary` | `#[hex]` |
| Accent hover     | `--accent-hover`   | `#[hex]` |
| Text on accent   | `--accent-fg`      | `#[hex]` |
| Border           | `--border-default` | `#[hex]` |
| Focus ring       | `--focus-ring`     | `#[hex]` |
| Disabled         | `--state-disabled` | `#[hex]` |
| Error            | `--state-error`    | `#[hex]` |
| Warning          | `--state-warning`  | `#[hex]` |
| Success          | `--state-success`  | `#[hex]` |

## Typography

| Role      | Font              | Token         | Sizes used        |
| --------- | ----------------- | ------------- | ----------------- |
| UI text   | [e.g. Geist Sans] | `--font-sans` | [e.g. 14px, 16px] |
| Headings  | [font]            | [token]       | [sizes]           |
| Code/mono | [e.g. Geist Mono] | `--font-mono` | [sizes]           |

## Border Radius

| Context           | Value                              |
| ----------------- | ---------------------------------- |
| Inline / small UI | [e.g. 4px, or Tailwind rounded-sm] |
| Cards / panels    | [value]                            |
| Modals / overlays | [value]                            |

## Component Library

[e.g. shadcn/ui on top of Tailwind. Components live in components/ui/.
Add new ones with the CLI rather than writing them from scratch.]

## Layout Patterns

- [Pattern — e.g. Main view: left sidebar, center content]
- [Pattern — e.g. Sidebar: fixed width with border separator; collapses
  to a drawer on mobile]
- [Pattern — e.g. Modals: centered overlay on --bg-overlay]
- [Pattern — e.g. Navbar: top bar with bottom border]

## States

- Empty: [what an empty list or page shows]
- Loading: [e.g. skeletons matching the final layout]
- Error: [e.g. inline message in --state-error with a retry action]

## Icons

[e.g. Lucide. Stroke icons only. 16px inline, 20px in buttons.]
