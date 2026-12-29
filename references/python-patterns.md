# Python Patterns Library

**Deep** coverage of Python projects. Recognize framework, patterns, modern packaging, architectural consequences.

## Contents

Long file: do not read it whole. `Grep "^## "` to find the section of the detected stack, then `Read` with offset on that one only.

1. [Packaging & dependency management](#packaging--dependency-management)
2. [Web frameworks](#web-frameworks)
3. [Django specifics](#django-specifics)
4. [FastAPI specifics](#fastapi-specifics)
5. [Flask specifics](#flask-specifics)
6. [Database & ORM](#database--orm)
7. [Async patterns](#async-patterns)
8. [Task queues & background jobs](#task-queues--background-jobs)
9. [Data validation](#data-validation)
10. [Testing](#testing)
11. [Linting / formatting / type checking](#linting--formatting--type-checking)
12. [Data science / ML patterns](#data-science--ml-patterns)
13. [CLI tools](#cli-tools)
14. [Antipattern detection](#antipattern-detection)

---

## Packaging & dependency management

### Modern (PEP 621 + lockfile)
- **uv** (Astral, recommended 2024+): `pyproject.toml` + `uv.lock`. Very fast, drop-in replacement for pip + virtualenv + pip-tools
- **Poetry**: `pyproject.toml` + `poetry.lock`. Mature, virtualenv built-in
- **PDM**: `pyproject.toml` + `pdm.lock`. PEP 621-first
- **Hatch**: `pyproject.toml` + isolated environment. Official PyPA tool

Indicators in pyproject.toml:
```toml
[tool.uv]                # → uv
[tool.poetry]            # → Poetry
[tool.pdm]               # → PDM
[tool.hatch]             # → Hatch
```

### Legacy (still common)
- **pip + requirements.txt**: no real lockfile (unless pip-tools / `requirements.txt` with hashes)
- **pipenv**: `Pipfile` + `Pipfile.lock`
- **conda**: `environment.yml` (typical of data science / scientific computing)

### Layout
- **src-layout**: `src/<package>/` (recommended for libraries)
- **flat-layout**: `<package>/` directly in the root (more typical for apps)

### When to document it in the map
- Which tool is in use (uv/poetry/pip/...) → different install/sync command
- Lock file present or not → reproducibility
- src vs flat layout → import path

---

## Web frameworks

### Quick detection

| Import / file | Framework |
|---|---|
| `from django import` / `manage.py` | **Django** (sync default, incremental async) |
| `from fastapi import FastAPI` | **FastAPI** (async-first) |
| `from flask import Flask` | **Flask** (sync) |
| `from starlette import` | **Starlette** (FastAPI deps) or used standalone |
| `from litestar import` | **Litestar** (Starlette successor, async) |
| `from sanic import` | **Sanic** (async, perf-focused) |
| `from aiohttp import web` | **aiohttp.web** (async) |
| `from tornado import` | **Tornado** (legacy async) |
| `from bottle import` | **Bottle** (single-file, micro) |

### Architectural consequences

| Framework | Routing | Validation | DI | Async | OpenAPI |
|---|---|---|---|---|---|
| Django | urls.py | forms / DRF serializers | not built-in (custom DI patterns) | async views + async ORM (`aget`, `acreate`…) | drf-spectacular |
| FastAPI | decorators + APIRouter | Pydantic | Depends() | native | built-in |
| Flask | decorators + Blueprint | Marshmallow / pydantic addon | flask-injector / custom | limited | flasgger / apispec |
| Litestar | decorators + Router | msgspec / Pydantic | native DI | native | built-in |

---

## Django specifics

### Detection
- `manage.py` in the root
- `<project>/settings.py` or `<project>/settings/` (split)
- `<project>/urls.py`, `<project>/asgi.py`, `<project>/wsgi.py`

### Typical structure

```
<project_root>/
├── manage.py                       # CLI entry
├── <project>/                      # Project package
│   ├── settings/                   # Split settings (base.py, dev.py, prod.py, test.py)
│   ├── urls.py                     # Root URL conf
│   ├── asgi.py / wsgi.py
│   └── celery.py                   # If Celery
└── apps/                           # Convention: one folder per app
    ├── users/                      # Custom User model — almost always
    ├── ...
```

For every Django app:
```
apps/<name>/
├── models.py                       # ORM models
├── views.py / viewsets.py          # Views (function/class/viewset DRF)
├── serializers.py                  # DRF
├── urls.py                         # App URL conf
├── admin.py                        # Admin registration
├── apps.py                         # AppConfig
├── signals.py                      # Signals
├── tasks.py                        # Celery tasks
├── services/                       # Service layer (best practice)
├── migrations/                     # DB migrations
└── tests/
```

### Settings split (best practice)
- `settings/base.py` — shared
- `settings/dev.py` — DEBUG=True, sqlite
- `settings/prod.py` — DEBUG=False, real DB, secrets
- `settings/test.py` — pytest-django, in-memory DB

The `DJANGO_SETTINGS_MODULE` env var selects one.

### Critical patterns
- **Custom User model from day 1** (`AUTH_USER_MODEL = "users.User"`)
- **Service layer** in `services/` for business logic (NOT in views/models)
- **Signals sparingly** — prefer explicit calls
- **Migrations**: every model change → a committed migration. Never `--fake` in prod
- **Class-Based Views (CBV)** vs Function-Based Views (FBV) → see which one prevails

### REST API
- **Django REST Framework (DRF)** is almost a standard
- Detection: `from rest_framework`
- ViewSets vs APIView vs generic views
- Permissions: `IsAuthenticated`, custom permissions
- Pagination: PageNumberPagination, CursorPagination
- Authentication: SessionAuth, TokenAuth, JWT (dj-rest-auth, simple-jwt)
- Versioning: URL prefix `/api/v1/`, header-based

### Async views
- `async def view(request)` works
- Async ORM: `await Model.objects.aget(...)`, `acreate(...)`, etc.
- Careful: one sync middleware in the chain forces Django to switch thread at every request, and the async advantage is lost

### Admin
- Default admin: often heavily extended
- **django-unfold** (modern), **django-jet**, **django-grappelli** — admin themes
- Custom admin actions in `admin.py`

---

## FastAPI specifics

### Detection
- `from fastapi import FastAPI, APIRouter, Depends`
- Typical entry point: `app = FastAPI()` in `main.py` or `app/main.py`
- Start: `uvicorn app.main:app --reload` or `gunicorn -k uvicorn.workers.UvicornWorker`

### Typical structure (several layouts)

#### Layout "single file" (small)
```
main.py                  # everything here
```

#### Layout "feature" (medium)
```
app/
├── main.py              # FastAPI app + include_router
├── api/
│   ├── v1/
│   │   ├── users.py     # APIRouter users
│   │   ├── orders.py
│   │   └── deps.py      # Shared dependencies
├── core/
│   ├── config.py        # Pydantic Settings
│   ├── security.py      # JWT, password hashing
│   └── database.py      # SQLAlchemy session
├── models/              # SQLAlchemy ORM
├── schemas/             # Pydantic DTO request/response
├── services/            # Business logic
├── crud/                # Repository pattern (alternative to services)
└── workers/             # Celery / arq tasks
```

### Critical patterns
- **Dependency Injection** via `Depends()`
- **Pydantic Settings** for config: `BaseSettings` from `pydantic_settings`
- **Async first**: `async def` everywhere, async ORM (SQLAlchemy async, Tortoise, asyncpg)
- **Automatic OpenAPI** at `/docs` (Swagger) and `/redoc`
- **Background tasks** lightweight: `BackgroundTasks` parameter
- **Lifespan events**: `@asynccontextmanager async def lifespan(app)` (deprecated: `@app.on_event`)

### Validation
- **Pydantic v2** almost always (v1 still in old projects)
- Request body: `body: SchemaIn`, query: `Annotated[..., Query(...)]`, path: `path_param: int`
- Response models: `response_model=SchemaOut`

### Auth common patterns
- OAuth2 password flow: `OAuth2PasswordBearer`
- JWT: `python-jose` + `passlib` (legacy) or `pyjwt`
- Session-based: cookie via SecureCookie / itsdangerous

---

## Flask specifics

### Detection
- `from flask import Flask`
- Typical entry: `app.py` or `wsgi.py`
- Start: `flask run` or `gunicorn app:app`

### Typical structure
```
app/
├── __init__.py          # App factory: create_app()
├── extensions.py        # db = SQLAlchemy(), migrate = Migrate(), etc.
├── config.py            # Config classes (dev/prod/test)
├── blueprints/
│   ├── auth/
│   │   ├── __init__.py  # bp = Blueprint(...)
│   │   ├── routes.py
│   │   └── forms.py
│   └── api/
└── models.py
run.py                   # entry script
```

### Critical patterns
- **App factory pattern**: `create_app(config)` instead of a module-level app
- **Blueprints** for modularity (`Blueprint("name", __name__)`)
- **Extensions**: Flask-SQLAlchemy, Flask-Migrate, Flask-Login, Flask-WTF, Flask-Restx, Flask-Admin
- **Application/Request context**: `current_app`, `g`, `request`

### Async support
- `async def view()` supported but with limits (needs async-friendly extensions)

---

## Database & ORM

### SQLAlchemy
- **1.x vs 2.x style**: significantly different API. 1.x style = `declarative_base()`, `Column(...)`, `session.query(...)`; 2.x style = `DeclarativeBase`, `Mapped[...]` + `mapped_column(...)`, `select(...)`. `sessionmaker` exists in both: it does not tell them apart. A project can mix them: note which one prevails
- **Async**: `AsyncSession` / `async_sessionmaker` from `sqlalchemy.ext.asyncio`, always with `select()`
- **Declarative**: `class Model(Base)` with `__tablename__`
- **Alembic** for migrations

### SQLModel (modern FastAPI)

Detection: `from sqlmodel import SQLModel, Field, Session, select`

- **Created by Sebastián Ramírez** (author of FastAPI). Combines SQLAlchemy + Pydantic in a single class.
- **Dominant pattern in modern FastAPI** (2024+). See `full-stack-fastapi-template` as the canonical reference.

#### Pattern Base/Create/Update/Public (multi-class DTO)

Very strong convention in SQLModel projects:

```python
class UserBase(SQLModel):
    """Fields shared by Create/Update/Read"""
    email: EmailStr = Field(unique=True, index=True)
    full_name: str | None = None

class UserCreate(UserBase):
    """Input schema for POST /users"""
    password: str

class UserUpdate(SQLModel):
    """Input schema for PATCH /users (everything optional)"""
    email: EmailStr | None = None
    password: str | None = None

class User(UserBase, table=True):
    """ORM model (table=True creates the DB table)"""
    id: uuid.UUID = Field(primary_key=True)
    hashed_password: str

class UserPublic(UserBase):
    """Output schema for response_model — NO password!"""
    id: uuid.UUID
```

**When to document it in the map**:
- Recognize the convention and describe it in topic 5 Domain Models as "SQLModel pattern: Base/Create/Update/Public for every entity"
- Count the models with `table=True` for the list of entities
- Count the models without `table=True` for the list of DTOs

#### Migrations
- Typically **Alembic** itself (SQLModel is compatible)
- Configuration: `alembic.ini` + `alembic/env.py`
- Auto-generate model imports: `from app.models import SQLModel` for metadata

#### Async
- SQLModel works sync by default. For async use `from sqlmodel.ext.asyncio.session import AsyncSession`
- Modern pattern in FastAPI: `Depends(get_session)` with a sync session via `with Session(engine) as session`

### Django ORM
- `models.Model` subclass
- Migrations via `makemigrations` / `migrate`
- Querysets: `.filter()`, `.exclude()`, `.annotate()`, `.aggregate()`

### Tortoise ORM
- Django-like but async
- `from tortoise.models import Model`

### Prisma (Python client)
- `prisma generate` generates the client
- Async-first

### Drizzle / sqlc style (rare in Python)
- Schema-first, codegen
- Typically Go/TS, Python ports exist

### pgvector
- Postgres extension for embedding storage (RAG, similarity search)
- Detection: `from pgvector` in the imports
- Consequence: probable use of an embedding model + retrieval

---

## Async patterns

### asyncio
- Standard library
- `async def` + `await`
- Event loop: `asyncio.run()`, `asyncio.get_event_loop()` (deprecated)

### Concurrency primitives
- `asyncio.gather()` — parallel
- `asyncio.create_task()` — fire and forget
- `asyncio.Semaphore` — rate limit
- `asyncio.Queue` — producer/consumer

### Alternative event loops
- **uvloop** (Linux/macOS): look for `import uvloop` or `--loop uvloop` in the start command
- **anyio**: abstraction over asyncio + trio (FastAPI uses it internally)
- **trio**: structured concurrency

### Async ORM gotchas
- Do not mix a sync ORM with async views
- Async SQLAlchemy goes through a greenlet adapter: the `MissingGreenlet` error points at lazy I/O outside `await`

---

## Task queues & background jobs

### Celery
- Detection: `from celery import Celery` + `celery_app = Celery(...)`
- Tasks: `@app.task` decorator
- Brokers: Redis, RabbitMQ
- Beat: scheduler
- Pattern: workers separate from the web process

### RQ (Redis Queue)
- `from rq import Queue`
- Lighter than Celery, Redis-only

### dramatiq
- Pythonic alternative to Celery

### arq (async Celery)
- Async-first, Redis-only
- `from arq import Worker`

### Background tasks "lightweight"
- FastAPI `BackgroundTasks`: in-process, no broker
- Django `django-background-tasks`: poll-based

### APScheduler
- In-process scheduler (cron, interval)
- Not distributed (no multi-worker)

---

## Data validation

### Pydantic v2
- De facto standard since 2023
- `from pydantic import BaseModel`
- Field validators: `@field_validator`
- Model validators: `@model_validator(mode="before"/"after")`
- Settings: `from pydantic_settings import BaseSettings`

### Pydantic v1 (legacy)
- `from pydantic import BaseModel` but a different API
- v1→v2 migration often WIP

### msgspec
- Performance-focused, Litestar default
- `from msgspec import Struct`

### marshmallow / attrs
- More legacy, still common in pre-Pydantic projects

### dataclasses + dataclasses-json
- stdlib + third-party libraries

### Instructor (LLM structured output)
- `import instructor` + wrapped LLM client (`instructor.from_…` / `instructor.patch`: the API changed between versions, read the project's own)
- Wraps Pydantic to force structured LLM output

---

## Testing

### pytest (de facto standard)
- File: `test_*.py` or `*_test.py`
- Fixtures: `conftest.py`
- Markers: `@pytest.mark.slow`, `@pytest.mark.integration`

### Common pytest plugins
- `pytest-django` — Django integration
- `pytest-asyncio` — async test
- `pytest-cov` — coverage
- `pytest-mock` — mocker fixture
- `pytest-xdist` — parallel test
- `factory-boy` + `Faker` — test data fixtures
- `freezegun` — time travel
- `respx` / `vcrpy` — HTTP mocking
- `playwright` / `selenium` — browser e2e

### Coverage
- `coverage.py` + HTML/XML report

### Property-based testing
- `hypothesis` library

### Promptfoo (LLM testing)
- File `promptfooconfig.yaml`
- Regression tests for prompts

---

## Linting / formatting / type checking

### ruff (modern, recommended)
- Single linter + formatter (replaces black + isort + flake8 + pylint + pyflakes)
- `[tool.ruff]` in pyproject.toml
- Config: `select`, `ignore`, `line-length`

### mypy / pyright / pytype
- **mypy**: standard Python type checker
- **pyright**: Microsoft, faster, default in VSCode (via Pylance)
- **pytype**: Google, infers types
- `[tool.mypy]` in pyproject.toml
- Plugin: `django-stubs`, `pydantic-mypy`

### black + isort (legacy, replaced by ruff)

### pre-commit
- `.pre-commit-config.yaml`
- Hook that runs linter/formatter pre-commit

---

## Data science / ML patterns

### Detection
- `requirements.txt` or `environment.yml` with: `numpy`, `pandas`, `scikit-learn`, `torch`, `tensorflow`, `jupyter`, `notebook`
- File `*.ipynb` (Jupyter notebooks)
- `notebooks/` or `analysis/` folder

### Typical stacks

#### Classic ML
- `numpy`, `pandas`, `scikit-learn`
- `matplotlib`, `seaborn`, `plotly` (viz)

#### Deep Learning
- **PyTorch**: `import torch`, `torch.nn`, `torch.optim`
- **TensorFlow / Keras**: `import tensorflow`, `from keras import`
- **JAX**: `import jax`, `jax.numpy`

#### Modern data
- **polars**: faster pandas alternative
- **DuckDB**: in-process OLAP
- **PyArrow**: columnar format

#### Pipelines
- **Airflow**: `from airflow import DAG`
- **Prefect**: `from prefect import flow, task`
- **Dagster**: `from dagster import asset, op`
- **Kedro**: opinionated framework
- **Metaflow**: Netflix's pipeline tool

#### Experiment tracking
- **MLflow**: `import mlflow`
- **Weights & Biases**: `import wandb`
- **Neptune**, **CometML**

#### LLM
- `anthropic`, `openai`, Google SDK (`google-genai`; `google-generativeai` in older projects)
- **LangChain** / **LangGraph**: orchestration
- **LlamaIndex**: RAG
- **Instructor**: structured output
- **Langfuse** / **LangSmith**: observability

### Notebook gotchas
- Notebooks are NOT tested code: they often replicate logic that should live in `src/`
- Cell ordering matters: notebooks can hide stateful bugs

---

## CLI tools

### Detection
- `if __name__ == "__main__"` with CLI args parsing
- `[project.scripts]` in pyproject.toml → entry points

### Frameworks
- **argparse** (stdlib)
- **Click**: `@click.command`, `@click.option`
- **Typer**: builds on Click, type-hint-driven
- **Fire**: Google, auto-generates CLI from class
- **Rich**: pretty terminal output (often used with CLIs)
- **Textual**: TUI framework

---

## Antipattern detection

Patterns to report in the map ("Lessons / NOT touch" topics) **neutrally**, for awareness:

### Wildcard imports
- `from module import *` — loses the namespace, breaks IDE

### Mutable default arguments
- `def f(x=[])` — classic bug

### God modules
- `utils.py` >500 lines with multiple responsibilities → often a candidate for a split

### Monolithic settings.py
- All Django settings in a single file with `if DEBUG:` — prefer a split

### Async/sync mixing
- `requests` (sync) called from `async def view()` blocks the event loop. Use async `httpx`

### Bare except
- `except:` without naming an exception → hides bugs

### print debugging in production
- `print()` instead of `logging` / `structlog`

### requirements.txt without a lockfile
- Non-reproducible builds

### secrets in repo
- API key / password committed → security risk

### Tests in production code path
- `if __name__ == "__main__": test_function()` mixes tests with code
