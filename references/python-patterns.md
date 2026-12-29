# Python Patterns Library

Coverage **deep** per progetti Python. Riconosci framework, pattern, packaging moderno, conseguenze architetturali.

## Indice

File lungo: non leggerlo intero. `Grep "^## "` per trovare la sezione dello stack rilevato, poi `Read` con offset su quella sola.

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
- **uv** (Astral, raccomandato 2024+): `pyproject.toml` + `uv.lock`. Velocissimo, drop-in replacement per pip + virtualenv + pip-tools
- **Poetry**: `pyproject.toml` + `poetry.lock`. Maturo, virtualenv built-in
- **PDM**: `pyproject.toml` + `pdm.lock`. PEP 621-first
- **Hatch**: `pyproject.toml` + ambiente isolato. Tool ufficiale PyPA

Indicatori nel pyproject.toml:
```toml
[tool.uv]                # → uv
[tool.poetry]            # → Poetry
[tool.pdm]               # → PDM
[tool.hatch]             # → Hatch
```

### Legacy (ancora comuni)
- **pip + requirements.txt**: senza lockfile vero (a meno di pip-tools / `requirements.txt` con hash)
- **pipenv**: `Pipfile` + `Pipfile.lock`
- **conda**: `environment.yml` (tipico data science / scientific computing)

### Layout
- **src-layout**: `src/<package>/` (consigliato per library)
- **flat-layout**: `<package>/` direttamente in root (più tipico per app)

### Quando documentare nella mappa
- Quale tool è in uso (uv/poetry/pip/...) → comando install/sync differente
- Lock file presente o no → riproducibilità
- src vs flat layout → import path

---

## Web frameworks

### Detection rapida

| Import / file | Framework |
|---|---|
| `from django import` / `manage.py` | **Django** (sync default, async incrementale) |
| `from fastapi import FastAPI` | **FastAPI** (async-first) |
| `from flask import Flask` | **Flask** (sync) |
| `from starlette import` | **Starlette** (FastAPI deps) o usato standalone |
| `from litestar import` | **Litestar** (Starlette successor, async) |
| `from sanic import` | **Sanic** (async, perf-focused) |
| `from aiohttp import web` | **aiohttp.web** (async) |
| `from tornado import` | **Tornado** (legacy async) |
| `from bottle import` | **Bottle** (single-file, micro) |

### Conseguenze architetturali

| Framework | Routing | Validation | DI | Async | OpenAPI |
|---|---|---|---|---|---|
| Django | urls.py | forms / DRF serializers | non built-in (DI patterns custom) | async views + ORM async (`aget`, `acreate`…) | drf-spectacular |
| FastAPI | decoratori + APIRouter | Pydantic | Depends() | nativo | built-in |
| Flask | decoratori + Blueprint | Marshmallow / pydantic addon | flask-injector / custom | limitato | flasgger / apispec |
| Litestar | decoratori + Router | msgspec / Pydantic | DI nativo | nativo | built-in |

---

## Django specifics

### Detection
- `manage.py` nel root
- `<project>/settings.py` o `<project>/settings/` (split)
- `<project>/urls.py`, `<project>/asgi.py`, `<project>/wsgi.py`

### Struttura tipica

```
<project_root>/
├── manage.py                       # CLI entry
├── <project>/                      # Project package
│   ├── settings/                   # Split settings (base.py, dev.py, prod.py, test.py)
│   ├── urls.py                     # Root URL conf
│   ├── asgi.py / wsgi.py
│   └── celery.py                   # Se Celery
└── apps/                           # Convenzione: una cartella per app
    ├── users/                      # Custom User model — quasi sempre
    ├── ...
```

Per ogni Django app:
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
- `settings/base.py` — comune
- `settings/dev.py` — DEBUG=True, sqlite
- `settings/prod.py` — DEBUG=False, real DB, secrets
- `settings/test.py` — pytest-django, in-memory DB

Setting `DJANGO_SETTINGS_MODULE` env var sceglie.

### Pattern critici
- **Custom User model dal giorno 1** (`AUTH_USER_MODEL = "users.User"`)
- **Service layer** in `services/` per business logic (NOT in views/models)
- **Signals parsimoniosamente** — preferire chiamate esplicite
- **Migrations**: ogni modifica modello → migration committata. Mai `--fake` in prod
- **Class-Based Views (CBV)** vs Function-Based Views (FBV) → osserva quale predomina

### REST API
- **Django REST Framework (DRF)** è quasi standard
- Detection: `from rest_framework`
- ViewSets vs APIView vs generic views
- Permissions: `IsAuthenticated`, custom permissions
- Pagination: PageNumberPagination, CursorPagination
- Authentication: SessionAuth, TokenAuth, JWT (dj-rest-auth, simple-jwt)
- Versioning: URL prefix `/api/v1/`, header-based

### Async views
- `async def view(request)` funziona
- ORM async: `await Model.objects.aget(...)`, `acreate(...)`, etc.
- Attenzione: un middleware sync nella catena costringe Django a cambiare thread a ogni richiesta, e il vantaggio dell'async si perde

### Admin
- Default admin: spesso esteso pesantemente
- **django-unfold** (moderno), **django-jet**, **django-grappelli** — admin themes
- Custom admin actions in `admin.py`

---

## FastAPI specifics

### Detection
- `from fastapi import FastAPI, APIRouter, Depends`
- Entry point tipico: `app = FastAPI()` in `main.py` o `app/main.py`
- Avvio: `uvicorn app.main:app --reload` o `gunicorn -k uvicorn.workers.UvicornWorker`

### Struttura tipica (vari layouts)

#### Layout "single file" (piccolo)
```
main.py                  # tutto qui
```

#### Layout "feature" (medio)
```
app/
├── main.py              # FastAPI app + include_router
├── api/
│   ├── v1/
│   │   ├── users.py     # APIRouter users
│   │   ├── orders.py
│   │   └── deps.py      # Dependencies condivise
├── core/
│   ├── config.py        # Pydantic Settings
│   ├── security.py      # JWT, password hashing
│   └── database.py      # SQLAlchemy session
├── models/              # SQLAlchemy ORM
├── schemas/             # Pydantic DTO request/response
├── services/            # Business logic
├── crud/                # Repository pattern (alternativa a services)
└── workers/             # Celery / arq tasks
```

### Pattern critici
- **Dependency Injection** via `Depends()`
- **Pydantic Settings** per config: `BaseSettings` da `pydantic_settings`
- **Async first**: `async def` ovunque, ORM async (SQLAlchemy async, Tortoise, asyncpg)
- **OpenAPI auto** a `/docs` (Swagger) e `/redoc`
- **Background tasks** lightweight: `BackgroundTasks` parameter
- **Lifespan events**: `@asynccontextmanager async def lifespan(app)` (deprecato `@app.on_event`)

### Validation
- **Pydantic v2** quasi sempre (v1 ancora in progetti vecchi)
- Request body: `body: SchemaIn`, query: `Annotated[..., Query(...)]`, path: `path_param: int`
- Response models: `response_model=SchemaOut`

### Auth common patterns
- OAuth2 password flow: `OAuth2PasswordBearer`
- JWT: `python-jose` + `passlib` (legacy) o `pyjwt`
- Session-based: cookie via SecureCookie / itsdangerous

---

## Flask specifics

### Detection
- `from flask import Flask`
- Entry tipico: `app.py` o `wsgi.py`
- Avvio: `flask run` o `gunicorn app:app`

### Struttura tipica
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

### Pattern critici
- **App factory pattern**: `create_app(config)` invece di module-level app
- **Blueprints** per modularità (`Blueprint("name", __name__)`)
- **Extensions**: Flask-SQLAlchemy, Flask-Migrate, Flask-Login, Flask-WTF, Flask-Restx, Flask-Admin
- **Application/Request context**: `current_app`, `g`, `request`

### Async support
- `async def view()` supportato ma con limitazioni (richiede async-friendly extension)

---

## Database & ORM

### SQLAlchemy
- **Stile 1.x vs 2.x**: API significativamente diversa. Stile 1.x = `declarative_base()`, `Column(...)`, `session.query(...)`; stile 2.x = `DeclarativeBase`, `Mapped[...]` + `mapped_column(...)`, `select(...)`. `sessionmaker` c'è in entrambi: non distingue. Un progetto può mescolarli: annota quale prevale
- **Async**: `AsyncSession` / `async_sessionmaker` da `sqlalchemy.ext.asyncio`, sempre con `select()`
- **Declarative**: `class Model(Base)` con `__tablename__`
- **Alembic** per migrations

### SQLModel (FastAPI moderno)

Detection: `from sqlmodel import SQLModel, Field, Session, select`

- **Creato da Sebastián Ramírez** (autore FastAPI). Combina SQLAlchemy + Pydantic in una classe sola.
- **Pattern dominante in FastAPI moderno** (2024+). Vedi `full-stack-fastapi-template` come riferimento canonico.

#### Pattern Base/Create/Update/Public (DTO multi-classe)

Convenzione fortissima in progetti SQLModel:

```python
class UserBase(SQLModel):
    """Campi condivisi tra Create/Update/Read"""
    email: EmailStr = Field(unique=True, index=True)
    full_name: str | None = None

class UserCreate(UserBase):
    """Schema input per POST /users"""
    password: str

class UserUpdate(SQLModel):
    """Schema input per PATCH /users (tutto opzionale)"""
    email: EmailStr | None = None
    password: str | None = None

class User(UserBase, table=True):
    """ORM model (table=True crea la tabella DB)"""
    id: uuid.UUID = Field(primary_key=True)
    hashed_password: str

class UserPublic(UserBase):
    """Schema output per response_model — NO password!"""
    id: uuid.UUID
```

**Quando documentarlo nella mappa**:
- Riconosci la convenzione e descrivila in §5 Domain Models come "Pattern SQLModel: Base/Create/Update/Public per ogni entity"
- Conta i model con `table=True` per la lista entità
- Conta i model senza `table=True` per la lista DTO

#### Migrations
- Tipicamente **Alembic** stesso (SQLModel è compatibile)
- Configurazione: `alembic.ini` + `alembic/env.py`
- Auto-generate model imports: `from app.models import SQLModel` per metadata

#### Async
- SQLModel funziona sync di default. Per async usare `from sqlmodel.ext.asyncio.session import AsyncSession`
- Pattern moderno in FastAPI: `Depends(get_session)` con session sync via `with Session(engine) as session`

### Django ORM
- `models.Model` subclass
- Migrations via `makemigrations` / `migrate`
- Querysets: `.filter()`, `.exclude()`, `.annotate()`, `.aggregate()`

### Tortoise ORM
- Django-like ma async
- `from tortoise.models import Model`

### Prisma (Python client)
- `prisma generate` produce client
- Async-first

### Drizzle / sqlc style (raro in Python)
- Schema-first, codegen
- Typicamente Go/TS, esistono port Python

### pgvector
- Extension Postgres per embedding storage (RAG, similarity search)
- Detection: `from pgvector` in import
- Conseguenza: probabile uso di embedding model + retrieval

---

## Async patterns

### asyncio
- Standard library
- `async def` + `await`
- Event loop: `asyncio.run()`, `asyncio.get_event_loop()` (deprecato)

### Concurrency primitives
- `asyncio.gather()` — parallel
- `asyncio.create_task()` — fire and forget
- `asyncio.Semaphore` — rate limit
- `asyncio.Queue` — producer/consumer

### Alternative event loops
- **uvloop** (Linux/macOS): cerca `import uvloop` o `--loop uvloop` nel comando di avvio
- **anyio**: abstraction over asyncio + trio (FastAPI lo usa internamente)
- **trio**: structured concurrency

### Async ORM gotchas
- Non mescolare sync ORM con async views
- SQLAlchemy async passa da un adapter greenlet: l'errore `MissingGreenlet` segnala I/O lazy fuori da `await`

---

## Task queues & background jobs

### Celery
- Detection: `from celery import Celery` + `celery_app = Celery(...)`
- Tasks: `@app.task` decoratore
- Brokers: Redis, RabbitMQ
- Beat: scheduler
- Pattern: workers separati da web process

### RQ (Redis Queue)
- `from rq import Queue`
- Più leggero di Celery, Redis-only

### dramatiq
- Pythonic alternative a Celery

### arq (async Celery)
- Async-first, Redis-only
- `from arq import Worker`

### Background tasks "lightweight"
- FastAPI `BackgroundTasks`: in-process, no broker
- Django `django-background-tasks`: poll-based

### APScheduler
- In-process scheduler (cron, interval)
- Non distribuito (no multi-worker)

---

## Data validation

### Pydantic v2
- Standard de facto 2023+
- `from pydantic import BaseModel`
- Field validators: `@field_validator`
- Model validators: `@model_validator(mode="before"/"after")`
- Settings: `from pydantic_settings import BaseSettings`

### Pydantic v1 (legacy)
- `from pydantic import BaseModel` ma API diversa
- Migration v1→v2 spesso WIP

### msgspec
- Performance-focused, Litestar default
- `from msgspec import Struct`

### marshmallow / attrs
- Più legacy, ancora comune in progetti pre-Pydantic

### dataclasses + dataclasses-json
- stdlib + library di terze parti

### Instructor (LLM structured output)
- `import instructor` + client LLM avvolto (`instructor.from_…` / `instructor.patch`: l'API è cambiata tra versioni, leggi quella del progetto)
- Wrap Pydantic per forzare LLM output strutturato

---

## Testing

### pytest (de facto standard)
- File: `test_*.py` o `*_test.py`
- Fixtures: `conftest.py`
- Markers: `@pytest.mark.slow`, `@pytest.mark.integration`

### pytest plugins comuni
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
- `coverage.py` + report HTML/XML

### Property-based testing
- `hypothesis` library

### Promptfoo (LLM testing)
- File `promptfooconfig.yaml`
- Regression test per prompt

---

## Linting / formatting / type checking

### ruff (modern, raccomandato)
- Linter + formatter unico (sostituisce black + isort + flake8 + pylint + pyflakes)
- `[tool.ruff]` in pyproject.toml
- Config: `select`, `ignore`, `line-length`

### mypy / pyright / pytype
- **mypy**: standard Python type checker
- **pyright**: Microsoft, più veloce, default in VSCode (via Pylance)
- **pytype**: Google, infers types
- `[tool.mypy]` in pyproject.toml
- Plugin: `django-stubs`, `pydantic-mypy`

### black + isort (legacy, sostituiti da ruff)

### pre-commit
- `.pre-commit-config.yaml`
- Hook che eseguono linter/formatter pre-commit

---

## Data science / ML patterns

### Detection
- `requirements.txt` o `environment.yml` con: `numpy`, `pandas`, `scikit-learn`, `torch`, `tensorflow`, `jupyter`, `notebook`
- File `*.ipynb` (Jupyter notebooks)
- Cartella `notebooks/` o `analysis/`

### Stack tipici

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
- `anthropic`, `openai`, SDK Google (`google-genai`; `google-generativeai` nei progetti più vecchi)
- **LangChain** / **LangGraph**: orchestrazione
- **LlamaIndex**: RAG
- **Instructor**: structured output
- **Langfuse** / **LangSmith**: observability

### Notebook gotchas
- Notebooks NON sono codice testato: spesso replica logic that should live in `src/`
- Cell ordering matters: notebooks possono mascherare bug stateful

---

## CLI tools

### Detection
- `if __name__ == "__main__"` con CLI args parsing
- `[project.scripts]` in pyproject.toml → entry points

### Frameworks
- **argparse** (stdlib)
- **Click**: `@click.command`, `@click.option`
- **Typer**: builds on Click, type-hint-driven
- **Fire**: Google, auto-generates CLI from class
- **Rich**: pretty terminal output (often used con CLI)
- **Textual**: TUI framework

---

## Antipattern detection

Pattern da segnalare nella mappa (sezione "Lessons / NOT touch") **con neutralità**, per consapevolezza:

### Wildcard imports
- `from module import *` — perde namespace, breaks IDE

### Mutable default arguments
- `def f(x=[])` — classic bug

### God modules
- `utils.py` >500 righe con responsabilità multiple → spesso candidate per split

### Settings.py monolitico
- Tutto Django settings in un singolo file con `if DEBUG:` — preferire split

### Async/sync mixing
- `requests` (sync) chiamato da `async def view()` blocca event loop. Usare `httpx` async

### Bare except
- `except:` senza specificare exception → maschera bug

### print debugging in production
- `print()` invece di `logging` / `structlog`

### requirements.txt senza lockfile
- Build non riproducibili

### secrets in repo
- API key / password committati → security risk

### Tests in production code path
- `if __name__ == "__main__": test_function()` mescola test con codice
