# Sprint Board Demo — Todo API

A minimal Flask To-Do API used as the playground codebase for the
**Sprint Board Coding Conductor** agentic AI demo.

## Setup

```bash
pip install -r requirements.txt
pytest test_app.py -v
```

All tests should pass on a clean clone.

## Existing Endpoints

| Method | Route         | Description              |
|--------|---------------|--------------------------|
| GET    | /todos        | Return all todos         |
| POST   | /todos        | Create a new todo        |
| GET    | /todos/<id>   | Return a single todo     |

## Demo Issues

See `GITHUB_ISSUES.md` for the three pre-written issues to create in GitHub
before the demo session.
