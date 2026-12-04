---
applyTo: "app/**"
description: Framework, coding, and UI rules for the Task Manager app
---

# Task Manager app rules

## Backend (Python, Flask)

- Use Python 3.10+ and Flask. Do not add new packages without asking.
- Keep the API in `app/backend/app.py` and define routes with `@app.get`, `@app.post`, `@app.put`, or `@app.delete`.
- Keep tasks in the in-memory `tasks` dictionary and wrap every change to `tasks` or `next_id` in `with lock:`.
- Return JSON with `jsonify`. Return errors as `jsonify(error="message")` with `400` for invalid input and `404` for missing tasks.
- Validate every request body and query parameter before use.
- Reuse the `ASSIGNEES`, `AREAS`, and `PRIORITIES` constants; never hard-code allowed values.
- Keep `openapi.py` in sync with every route, parameter, and response.

## Tests (pytest)

- Name tests `test_<action>_<condition>`, for example `test_list_tasks_with_invalid_page_returns_400`.
- Use the `client` and `valid_task` fixtures from `tests/conftest.py`.
- Never change or delete existing tests to make them pass.

## Frontend (HTML, CSS, vanilla JavaScript)

- Use plain HTML, CSS, and JavaScript; no frameworks, libraries, or build tools.
- Call the API only through the `request()` helper and the `API` constant in `app.js`.
- Never change the line `const API_BASE = window.API_BASE_URL || "";`; a test depends on it.
- Render task data with `textContent` (for example `cell()` and `badgeCell()`); never with `innerHTML`.
- Give every control a visible label or `aria-label`, and disable buttons that cannot be used.
- Show API errors in the `#message` element and reuse the styles in the `<style>` block of `index.html`.
