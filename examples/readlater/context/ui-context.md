# UI Context

## Theme

Dark only. Quiet and text-first, like a well-kept notebook: one column,
generous line height, a single warm accent for actions.

## Colors

| Role             | Token              | Value       |
| ---------------- | ------------------ | ----------- |
| Page background  | `--bg-base`        | `#111214`   |
| Surface          | `--bg-surface`     | `#1a1b1e`   |
| Raised surface   | `--bg-raised`      | `#232428`   |
| Overlay backdrop | `--bg-overlay`     | `rgba(0,0,0,0.6)` |
| Primary text     | `--text-primary`   | `#ececec`   |
| Muted text       | `--text-muted`     | `#9a9ba1`   |
| Primary accent   | `--accent-primary` | `#e8a23a`   |
| Accent hover     | `--accent-hover`   | `#f0b45a`   |
| Text on accent   | `--accent-fg`      | `#1a1206`   |
| Border           | `--border-default` | `#2c2d32`   |
| Focus ring       | `--focus-ring`     | `#e8a23a`   |
| Disabled         | `--state-disabled` | `#4a4b50`   |
| Error            | `--state-error`    | `#ef5f5f`   |
| Warning          | `--state-warning`  | `#e0c04f`   |
| Success          | `--state-success`  | `#5fbf7f`   |

## Typography

| Role    | Font  | Token         | Sizes used       |
| ------- | ----- | ------------- | ---------------- |
| UI text | Inter | `--font-sans` | 14px, 16px       |
| Titles  | Inter | `--font-sans` | 20px semibold    |
| URLs    | JetBrains Mono | `--font-mono` | 12px  |

## Border Radius

| Context           | Value                 |
| ----------------- | --------------------- |
| Inline / small UI | 4px (`rounded-sm`)    |
| Rows / cards      | 8px (`rounded-lg`)    |
| Dialogs           | 12px (`rounded-xl`)   |

## Component Library

shadcn/ui on Tailwind. Components live in `components/ui/` and are added
with the shadcn CLI, never edited by hand.

## Layout Patterns

- Single centered column, max width 680px, 16px side padding on mobile.
- Top bar: app name left, Queue / Read tabs center, avatar menu right.
- Save field sits directly under the top bar on every queue view.
- Link row: title (opens in new tab), domain in mono below, tags as
  small chips, actions (read, tag, delete) revealed on hover on desktop
  and always visible on mobile.
- Delete asks for confirmation in a dialog.

## States

- Empty queue: "Nothing to read. Paste a link above." in muted text.
- Loading: three skeleton rows the height of a link row.
- Error: inline text in `--state-error` under the field that failed.

## Icons

Lucide, stroke icons only. 16px inline, 18px in buttons.
