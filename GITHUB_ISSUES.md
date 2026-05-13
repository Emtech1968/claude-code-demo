# GitHub Issues — Sprint Board Demo
# Create these 3 issues in your repo before the demo.
# Create the label "agent-ready" in the repo (green color works well).
# During demo: apply the label live to trigger the runner.

================================================================================
ISSUE 1 of 3  |  EASY  |  ~60 sec runtime
================================================================================

Title:
  Add /health endpoint

Body:
  ## What
  Add a health-check endpoint to the API.

  ## Acceptance Criteria
  - GET /health returns HTTP 200
  - Response body is JSON: {"status": "ok"}
  - A passing pytest test covers this endpoint

  ## Notes
  This is a single new route in app.py with one corresponding test in test_app.py.


================================================================================
ISSUE 2 of 3  |  MEDIUM  |  ~90 sec runtime
================================================================================

Title:
  Return 400 when POST /todos is missing the title field

Body:
  ## What
  The current POST /todos endpoint crashes with a KeyError if the request body
  is missing the "title" field. Add proper validation.

  ## Acceptance Criteria
  - POST /todos with no "title" field returns HTTP 400
  - Response body is JSON: {"error": "title is required"}
  - A passing pytest test covers the missing-title case
  - Existing POST /todos tests must still pass

  ## Notes
  Change is isolated to the create_todo() function in app.py.


================================================================================
ISSUE 3 of 3  |  IMPRESSIVE  |  ~2 min runtime
================================================================================

Title:
  Add /todos/search?q= endpoint to filter todos by keyword

Body:
  ## What
  Add a search endpoint so clients can filter todos by keyword in the title.

  ## Acceptance Criteria
  - GET /todos/search?q=<keyword> returns HTTP 200
  - Response is a JSON array of todos whose title contains the keyword (case-insensitive)
  - Returns empty array [] if no match found
  - Returns 400 with {"error": "q parameter is required"} if q is missing
  - At least 3 pytest tests cover: match found, no match, missing q param

  ## Notes
  New route in app.py. Does not touch the existing /todos routes.
