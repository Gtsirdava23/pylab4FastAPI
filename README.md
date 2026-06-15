# GeoTrace Workspace

GeoTrace is a protected IP geolocation workspace built with FastAPI, Jinja2, MongoDB, and `uv`. It combines a JSON API, cookie-backed authentication, server-rendered pages, and persisted lookup history in one compact project.

## What changed

- Reworked the frontend into a cleaner academic/product UI with a stronger visual hierarchy, responsive tables, clearer result pages, and consistent form/button states.
- Split the web layer into presenters, typed view models, session helpers, and shared rendering utilities instead of keeping all page logic inside one router.
- Added a dedicated saved-record detail flow for both the web UI and the API.
- Migrated the project setup to `uv` with a proper `pyproject.toml`, a reproducible `.venv`, and basic smoke tests for the new presentation/session logic.

## Stack

- Python 3.12
- FastAPI
- Jinja2
- Motor / MongoDB
- HTTPX
- PyJWT + bcrypt
- uv

## Quick start

1. Create the virtual environment:

```powershell
uv venv .venv
```

2. Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```powershell
uv sync --all-groups
```

4. Create your local environment file:

```powershell
Copy-Item .env.example .env
```

5. Update `.env` with a real MongoDB connection string and a JWT secret that is at least 32 characters long.

6. Start the application:

```powershell
uv run uvicorn app.main:app --reload
```

7. Open the app:

- Web UI: `http://127.0.0.1:8000/`
- Swagger UI: `http://127.0.0.1:8000/docs`

## Useful commands

Run tests:

```powershell
uv run pytest
```

Run Ruff:

```powershell
uv run ruff check .
```

## Project structure

```text
.
|-- app
|   |-- api
|   |-- core
|   |-- models
|   |-- repositories
|   |-- schemas
|   |-- services
|   |-- static
|   |   |-- css
|   |   `-- js
|   |-- templates
|   |   |-- components
|   |   |-- layouts
|   |   `-- pages
|   `-- web
|       |-- presenters.py
|       |-- rendering.py
|       |-- session.py
|       `-- view_models.py
|-- tests
|-- .env.example
|-- pyproject.toml
`-- README.md
```

## Environment variables

| Variable | Description |
| --- | --- |
| `JWT_SECRET_KEY` | Secret key used to sign JWT access tokens. Must be at least 32 characters. |
| `MONGODB_URI` | MongoDB connection string. |
| `MONGODB_DB_NAME` | MongoDB database name. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Cookie/JWT lifetime in minutes. |
| `GEOLOCATION_BASE_URL` | Upstream geolocation provider base URL. |
| `REQUEST_TIMEOUT_SECONDS` | Timeout used for outbound HTTP requests. |
| `LOG_LEVEL` | Application log level. |

## Notes

- The latest successful lookup is stored in the session for fast navigation back to the result page.
- Every successful lookup is also persisted in MongoDB and can now be opened directly by record ID.
- The frontend remains server-rendered, but the UI is now composed from reusable templates and typed presentation models.
