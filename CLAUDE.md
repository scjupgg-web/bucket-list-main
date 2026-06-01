# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Project

No build step required. Open `index.html` directly in a browser, or serve it with:

```bash
python -m http.server 8000
```

Tailwind CSS is loaded via CDN — no `npm install` needed.

## Architecture

The app is split into two JS files with a clear separation of concerns:

- **`js/storage.js`** — Data layer only. Exports a single `BucketStorage` object literal that owns all LocalStorage reads/writes. Every method calls `load()` at the start and `save()` at the end; there is no in-memory cache.
- **`js/app.js`** — UI layer only. `BucketListApp` class handles DOM events and re-renders the entire list on every state change via `render()`. It delegates all data operations to `BucketStorage`.

`storage.js` must be loaded before `app.js` (enforced in `index.html`). The `app` instance is global (`window.app`) because item buttons call `app.handleToggle()`, `app.openEditModal()`, and `app.handleDelete()` via inline `onclick` attributes.

## Data Model

```js
{
  id: Date.now().toString(),  // unique, timestamp-based
  title: string,
  completed: boolean,
  createdAt: ISO string,
  completedAt: ISO string | null
}
```

Stored in LocalStorage under the key `"bucketList"` as a JSON array, newest items first (`unshift`).

## Key Conventions

- User input rendered into HTML must go through `escapeHtml()` (`app.js:223`) to prevent XSS.
- Filtering is stateless — `getFilteredList(filter)` reads from LocalStorage each call; `currentFilter` state lives only in `BucketListApp`.
- The edit modal uses Tailwind's `hidden`/`flex` class toggling, not `display` style, to show/hide.
