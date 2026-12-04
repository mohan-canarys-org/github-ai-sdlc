---
name: api-change
description: Procedure to add, change, or fix an API endpoint in app/backend, from reading the current code to a summarized test run. Use when a task changes the Task Manager API.
---

# Procedure: change an API endpoint

1. Read the related route in `app/backend/app.py`, its entry in `app/backend/openapi.py`, and its tests in `app/backend/tests/test_api.py`.
2. Implement the route change in `app.py`.
3. Update `openapi.py` with the new or changed parameters, responses, and errors.
4. Add unit tests to `tests/test_api.py` for the success case, default values, and each error case.
5. Run the tests:

   ```powershell
   Push-Location app\backend
   pip install -r requirements.txt -r requirements-dev.txt
   pytest -v
   Pop-Location
   ```

6. Fix failures caused by the change and run the tests again. Report unrelated failures instead of fixing them.
7. Summarize the test run: total, passed, and failed counts; the new tests; and each failing test with its reason.