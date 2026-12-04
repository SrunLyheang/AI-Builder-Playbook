# Readlater

## Overview

Readlater lets one person save links from any device, tag them, and
work through them later as a reading queue. It replaces a habit of
emailing links to yourself and losing them in the inbox.

## Goals

1. Saving a link takes one paste and one click, under five seconds.
2. The unread queue opens in under one second with 500 saved links.
3. A link can be found again by tag or by a word in its title.

## Core User Flow

1. User opens the app and signs in with GitHub.
2. First visit: an empty queue with a single "Paste a link" field.
3. User pastes a URL and presses Save. The link appears at the top of
   the queue with the page title fetched from the URL (or the URL
   itself if the title cannot be fetched).
4. User adds one or more tags to the link from the link's row.
5. User opens a link (new tab) and later marks it read. It leaves the
   queue and appears under Read.
6. Return visit: the queue shows unread links, newest first, with a tag
   filter and a title search.

## Features

### Saving

- Save a link by URL; title fetched on the server
- Duplicate URLs are rejected with a message pointing to the existing link

### Organizing

- Tags (free text, lowercase, max 5 per link)
- Mark read / unread, delete

### Finding

- Filter the queue by one tag
- Search titles by substring

## Scope

### In Scope

- Single user per account, GitHub sign-in, web app usable on phone and
  desktop

### Out of Scope

- Browser extension, mobile app, share-sheet integration
- Sharing links or lists with other people
- Full-text article saving, reader view, offline reading
- Highlights, notes, comments
- Email digests, notifications, reminders
- Import from Pocket or other services
- Dark/light toggle (dark only), themes
- Admin panel, analytics, internationalization
- Tests beyond the unit-level checks named in each spec

## Success Criteria

1. A signed-in user can save a link and see it at the top of the queue.
2. Tagging, filtering by tag, and title search work on a 500-link account.
3. Marking a link read moves it from Queue to Read and back.
4. A second account never sees the first account's links.
