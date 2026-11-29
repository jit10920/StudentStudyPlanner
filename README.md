# Student Study Planner

A simple Flask + SQLite project for the CSE 3206 Software Engineering Sessional reflection assignment.

## Modules
- Course Management
- Task Management
- Deadline Management (`/deadlines`)
- Progress Tracking (`/progress`)
- Activity Log (`/activity`, filled by the Observer pattern)
- Dashboard
- Docker support (`Dockerfile`, `docker-compose.yml`)

## Design patterns
Factory (`factories/`), Strategy (`strategies/`), Observer (`events/`). See `docs/REPORT.md` for the UML diagram and rejected alternatives.

## Setup (Windows PowerShell)

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000

## Run with Docker

```powershell
docker compose up --build
```

Open http://127.0.0.1:5000. Data is kept in a Docker volume, so it survives restarts. Run the unit tests inside the container:

```powershell
docker build -t study-planner .
docker run --rm study-planner pytest --ignore=tests/e2e -q
```

## Tests

Install the required packages first:

```powershell
pip install -r requirements.txt
```

Run the unit tests with coverage:

```powershell
pytest --ignore=tests/e2e --cov
```

Run the browser tests (needs Chrome):

```powershell
pytest tests/e2e
```

CI (GitHub Actions) runs both on every push and pull request.

## Documentation
- `docs/REPORT.md` – requirements, process model, patterns, UML, tests, new tool
- `docs/REFLECTION.md` – learning log and reflection essay

## Git workflow for the final increment
Branch names: `feature/deadline-progress`, `feature/observer-activity-log`, `feature/docker`, `feature/selenium-ci`. Each feature is merged into `main` through a pull request.
