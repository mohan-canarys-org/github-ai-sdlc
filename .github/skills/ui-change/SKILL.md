---
name: ui-change
description: Procedure to add or change the Task Manager web UI in app/frontend, from checking the API contract to verifying in the browser. Use when a task changes what users see or do in the browser.
---

# Procedure: change the web UI

1. Read the endpoint in `app/backend/openapi.py` to confirm the parameters and response fields the UI needs.
2. Add or change the controls in `app/frontend/index.html`.
3. Update `app/frontend/app.js` to call the API, render the result, and handle control states and errors.
4. Run `pytest -v` in `app/backend` to confirm the app still serves the frontend.
5. Start the app with `.\run.ps1`, open `http://localhost:5000`, try the change, and check the browser console for errors. Stop the app with Ctrl+C.
6. Report what changed in each file and what you checked in the browser.