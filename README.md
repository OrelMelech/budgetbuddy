# BudgetBuddy — Task 1 starter

Local educational demo. FastAPI owns data and calculations; Flask renders the web interface. SQLite persists transactions. Amounts are integer agorot (100 = 1 NIS). The savings goal is a request parameter, not a persisted account setting.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pip check
python -m pytest -v
```

Run in two terminals from the project root, activating the virtual environment in each:

```bash
python -m uvicorn backend.main:app --port 8000
```

```bash
python -m flask --app frontend.app run --port 5000
```

Open http://127.0.0.1:5000 and API docs at http://127.0.0.1:8000/docs.

## Learning order

1. Repository and environment
2. Backend imports, app and health endpoint
3. Transaction model and validation
4. SQLite and parameterized SQL
5. CRUD endpoints (review and commit each logical change)
6. Monthly summary and savings calculation
7. Flask routes and HTTP requests
8. Jinja template, Bootstrap and category bars
9. Automated tests and clean-clone verification

## Limitations

No authentication or CSRF protection; local demo only, use fictional data. No bank integration. Goal is not persisted. Monthly surplus is not proof of actual savings. SQLite is not shared across replicas. Bootstrap uses a CDN; category bars do not require JavaScript chart libraries. Dependency versions are proposed pins, not a fully locked or security-audited environment. Terraform, Docker and CI/CD are deliberately deferred to later tasks. Confirm alternate app and architecture with instructor. Do not publish real financial data.
