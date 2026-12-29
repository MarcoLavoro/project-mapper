# Discovery Protocol (Generic, Polyglot)

Step-by-step protocol to map a software project from scratch, whatever the language. Phase 0 detects the project type; the following phases adapt.

**Reading index** — do not read the whole file: `Grep "^## Phase N"` (or `"^### N.M"`) and then `Read` with offset on that section only.

| Section | Content | When |
|---|---|---|
| Modes | Seed / Full / Grow | Always, before starting |
| Phase 0 | Project type from the marker files, multi-stack | Always first |
| Phase 1 | Metadata: language, package manager, dependencies, config, containers | Topic 1 |
| Phase 2 | Entry points, routes/API (2.2), CLI, workers | Topics 2 and 6 |
| Phase 3 | Folder structure, patterns, critical systems (3.3), models (3.4) | Topics 3 and 5 |
| Phase 4 | Setup, run, test, lint, build | Topic 4 |
| Phase 5 | Conventions, critical paths (NOT touch), lessons | Topics 7 and 8 |
| Phase 6 | Generating the `pmap/` files, depth filter | At the end of discovery |

## Modes: Seed / Full / Grow

The protocol runs in one of three modes (the Full/Progressive choice is in `../project-mapper-setup/references/discovery-mode-generic.md` Step 1.c):

| Mode | What it runs | Resulting markers |
|---|---|---|
| **Seed** (initial Progressive) | Only Phase 0 + 1 + 2.1 + 3.1 (folder structure). Minimal skeleton | Topic 1 ✅ · topics 2 and 3 🟡 with the `To explore:` line · all the others ⬜ **with no file** |
| **Full** | Phases 1→6 filtered by depth, all sections | ✅ where the phase is complete, 🟡 with `To explore:` where something is left |
| **Grow** | A single ⬜/🟡 topic the task touches → ONLY the relevant Phase. Steps and marker criteria → `grow.md` | ⬜→🟡 (something left) or →✅ (phase complete) |

**Coverage markers** ✅/🟡/⬜: they live only in the routing of `INDEX.md`, not in the `map/` files. The criterion (when a topic is ⬜, 🟡 or ✅) is in `grow.md` §The markers and is not repeated here. Every marker change → coverage **with date** in `INDEX.md` + row in `CHANGELOG.md`. Every write follows the Rules in SKILL.md (one file per topic, `file:line` + one line, limits in characters). Do not explore areas the task does not touch.

## Phase 0 — Project Type Detection

Always run first. Very low cost, very high value.

### 0.1 Glob of the marker files

Look for marker files/folders to identify the project type. Every hit suggests a stack/framework:

| Marker | Consequence |
|---|---|
| `pyproject.toml` | Modern Python (PEP 621 / poetry / uv / hatch) |
| `requirements.txt` | Python (more legacy, but common) |
| `setup.py` / `setup.cfg` | Python (legacy or traditional library) |
| `Pipfile` / `Pipfile.lock` | Python with pipenv |
| `environment.yml` | Python conda (often data science) |
| `manage.py` | **Django** (Python) |
| `app.py` / `wsgi.py` / `asgi.py` | Probably Flask / FastAPI / Django |
| `main.py` with `FastAPI()` | **FastAPI** (needs a grep) |
| `package.json` | **Node.js / JS / TS** |
| `package-lock.json` / `yarn.lock` / `pnpm-lock.yaml` / `bun.lock` (or the old `bun.lockb`) | Lock file → identifies the package manager |
| `tsconfig.json` | TypeScript |
| `next.config.js` / `next.config.ts` | **Next.js** |
| `nuxt.config.ts` | **Nuxt** (Vue) |
| `vite.config.js` / `vite.config.ts` | **Vite** (React/Vue/Svelte) |
| `angular.json` | **Angular** |
| `svelte.config.js` | **SvelteKit** |
| `astro.config.mjs` | **Astro** |
| `nest-cli.json` | **NestJS** |
| `go.mod` | **Go** |
| `Cargo.toml` | **Rust** |
| `pom.xml` | **Java/Maven** |
| `build.gradle` / `build.gradle.kts` | **Java/Kotlin Gradle** |
| `Gemfile` | **Ruby** |
| `composer.json` | **PHP** |
| `mix.exs` | **Elixir** |
| `Dockerfile` | Containerized |
| `docker-compose.yml` / `compose.yml` | Multi-container dev/prod |
| `.github/workflows/` | GitHub Actions CI/CD |
| `.gitlab-ci.yml` | GitLab CI |
| Standalone `index.html` in the root | Static site / SPA |
| `Assets/` + `ProjectSettings/` + `Packages/manifest.json` | **Unity** → stop: map to create → `unity-project-mapper-setup`, existing map → `unity-project-mapper` |
| `nx.json` / `turbo.json` / `lerna.json` / `pnpm-workspace.yaml` | **Monorepo** |
| `Cargo.toml` with `[workspace]` | Rust workspace (monorepo) |
| `go.work` | Go workspace |

### 0.2 Phase 0 output

Write one summary sentence, for example:
> *"Python + FastAPI + SQLAlchemy + Alembic + pytest + uv (PEP 621). Single-project backend API. Dockerized. CI on GitHub Actions."*

> *"pnpm + Turborepo monorepo. apps/web (Next.js + React + TailwindCSS), apps/api (NestJS + TypeORM), packages/ui (shared component library), packages/types (shared types)."*

### 0.3 Multi-stack projects

Projects can have more than one stack (e.g. Python backend + React frontend). In that case:
- Map the monorepo at root level (folders, dependencies of the sub-projects)
- For each significant sub-project, run a reduced Phase 1-5
- One sub-topic per significant sub-project (e.g. `map/3.1-backend.md`, `map/3.2-frontend.md`), each with its own row in INDEX

#### "Lossy monorepo" (common in full-stack templates)

Not every monorepo uses a formal workspace manager (pnpm workspaces, Nx, Turborepo). A frequent pattern in full-stack starters:

```
<root>/
├── backend/          # Python (FastAPI/Django) — its own pyproject.toml
├── frontend/         # Node.js (React/Next) — its own package.json
├── docker-compose.yml  # The only orchestrator
└── .github/          # Shared CI
```

**Detection**: `docker-compose.yml` or `compose.yml` in the root + sub-folders with separate manifests (`pyproject.toml`, `package.json`) + **no** workspace manager (`pnpm-workspace.yaml`, `nx.json`, `turbo.json`, `lerna.json`).

**How to map it**:
- Topic 1 (Metadata): note that it is a lossy monorepo orchestrated via Docker Compose, with no workspace manager
- Topic 3 (Architecture): show the root structure + a brief recap of each sub-project
- Run Phase 1-5 for `backend/` (with `python-patterns.md`) and for `frontend/` (with `node-patterns.md`) separately
- Document in topic 9 Quick-Lookup: "to start the whole system → `docker compose up`"

---

## Phase 1 — Project Metadata

Always run. Very low cost, high value.

### 1.1 Language version
- Python: `python_requires` in setup.py/pyproject.toml, `.python-version` (pyenv), runtime in the Dockerfile
- Node: `engines.node` in package.json, `.nvmrc`, `.node-version`
- Go: `go.mod` → `go X.Y`
- Rust: `rust-toolchain.toml`, `Cargo.toml` → `rust-version`
- Java: `<java.version>` in pom.xml, `jvmTarget` in build.gradle

### 1.2 Package manager
Identify it from the lock file:
- Python: `uv.lock` (uv), `poetry.lock` (Poetry), `Pipfile.lock` (pipenv), none (raw pip)
- Node: `package-lock.json` (npm), `yarn.lock` (Yarn), `pnpm-lock.yaml` (pnpm), `bun.lock` (Bun; `bun.lockb` in older projects)

### 1.3 Critical dependencies
Read the dependency manifest, extract the architecturally relevant ones. **Do NOT list them all** — only those that change how you work with the project.

Critical examples for Python:
- Web framework (Django, FastAPI, Flask, Starlette, Litestar)
- ORM (SQLAlchemy, Django ORM, Tortoise, peewee, prisma-py)
- Async (asyncio, uvloop, anyio, trio)
- Validation (Pydantic v2, marshmallow, attrs)
- Test (pytest, unittest, nose2)
- Linter/formatter (ruff, black, mypy, pyright)
- Task queue (Celery, RQ, dramatiq, arq)
- Cache/broker (redis-py, aiocache)
- LLM (anthropic, openai, langchain, langgraph)
- Data science (pandas, numpy, polars, scikit-learn, torch)

See `python-patterns.md` for the full list with architectural consequences.

### 1.4 Configuration & secrets
- `.env.example` / `.env.template`: variables the project expects
- `config/` or `settings/`: configuration files
- Secrets management: Doppler, Vault, AWS Secrets Manager, .env loaders (python-dotenv, dotenv)

Variable names go in the map, never their values.

### 1.5 Containerization & infra
- `Dockerfile`: how the container is built
- `docker-compose.yml`: services (Postgres, Redis, Mailpit, etc.)
- `Makefile` / `Justfile` / `taskfile.yml`: command shortcuts
- `terraform/`, `ansible/`, `pulumi/`: IaC (if present)
- `.github/workflows/`: CI/CD pipelines

---

## Phase 2 — Entry Points

The heart of the map: where does the app start and where are the ways in?

### 2.1 Main entry point
Where execution starts:
- Python: `if __name__ == "__main__"`, `manage.py runserver` (Django), `uvicorn app.main:app` (FastAPI), CLI tools (`if __name__ == "__main__": typer.run(...)`)
- Node: `package.json` → `"main"` / `"scripts.start"`, `index.js`, `src/main.ts`, `pages/index.tsx`
- Go: `func main()` in `cmd/<name>/main.go` or `main.go`
- Rust: `src/main.rs` or `src/bin/<name>.rs`

### 2.2 Web routes / API surface (if applicable)
For web backends:
- Django: `urls.py` (root + per-app)
- FastAPI: `app.include_router(...)`, `@router.get(...)`, `@router.post(...)`
- Flask: `@app.route(...)`, blueprint
- Express: `app.use(...)`, `app.get(...)`, route files
- NestJS: `@Controller`, route decorators

Fill in a table of the main endpoints (not ALL of them, only the architecturally significant ones):
```
| Method | Path | Handler | Notes |
|---|---|---|---|
| GET | /api/v1/users | UserController.list | Auth required |
| POST | /api/v1/orders | OrderController.create | Idempotent |
```

### 2.3 CLI commands (if applicable)
- Python Click/Typer: `@click.command`, `@app.command()`
- Django: management commands in `<app>/management/commands/`
- Node: `bin/` scripts, CLI tools
- Go: cobra commands

### 2.4 Workers / background tasks (if applicable)
- Celery: `@app.task`, `tasks.py`
- RQ / dramatiq / arq: similar
- BullMQ / Bee Queue (Node): job processor
- Cron tasks: scheduler config

---

## Phase 3 — Architecture

### 3.1 Folder structure overview
Document the organization convention: src-layout vs flat-layout, monorepo, MVC, hexagonal, etc.

Map the main folders with a one-line comment:
```
src/
├── api/         # FastAPI endpoints
├── core/        # config, security, DI dependencies
├── models/      # SQLAlchemy ORM
├── schemas/     # Pydantic v2 DTOs
├── services/    # business logic
├── workers/     # Celery tasks
└── utils/       # cross-cutting helpers
```

### 3.2 Architectural pattern(s)
A project often uses several stacked patterns, one inside the other:
- MVC / MVP / MVVM (Django, Spring, Rails)
- Hexagonal / Ports & Adapters (DDD-style)
- Clean Architecture (entities/use cases/interface adapters/frameworks)
- Layered (controllers/services/repositories)
- Domain-Driven Design
- Event-driven (pub/sub, message broker)
- CQRS / Event Sourcing
- Pipeline / data flow (ETL, ML pipeline)

**Do not force a single pattern**. Document all those present and at which layer they operate.

### 3.3 Critical systems

#### Auth & authorization
- Auth system: session-based, JWT, OAuth, SAML, custom?
- Library: dj-rest-auth, authlib, passport, auth0-sdk, lucia-auth, NextAuth.js
- Roles/permissions: Django permissions, casbin, Cerbos, custom RBAC
- What protects which endpoint?

#### Database & persistence
- DB: Postgres, MySQL, SQLite, MongoDB, Redis (KV/cache)
- ORM / query builder: SQLAlchemy, Django ORM, Prisma, Drizzle, sqlc
- Migrations: Alembic, Django migrations, dbmate, Atlas, Prisma migrate
- Connection pooling: PgBouncer, asyncpg pool

#### Caching
- In-memory: `functools.lru_cache`, custom
- Redis / Memcached
- HTTP cache: Varnish, CDN

#### Async / background processing
- Worker queue (Celery, RQ, BullMQ, Sidekiq)
- Scheduler (Celery Beat, APScheduler, node-cron)
- Streaming (Kafka consumer, Kinesis)

#### Logging & observability
- Logger: `logging`, structlog, pino, winston, slog
- APM: Sentry, Datadog, New Relic, OpenTelemetry
- Metrics: Prometheus, StatsD

#### Error handling
- Sentry / Bugsnag / Rollbar / Honeybadger
- Custom error middleware

### 3.4 Domain models
Map the core entities (models / schemas / structs) with one-line relations:
```
User 1—N Order N—1 Product
User 1—1 Profile
Order 1—N OrderItem N—1 Product
```

Show only the **architecturally significant** models, not ALL of them.

---

## Phase 4 — Build / Test / Run

The daily commands a developer needs.

### 4.1 Setup
How the dev environment is set up:
```
git clone <repo>
uv venv && uv pip sync requirements.txt    # Python uv
poetry install                              # Python poetry
npm install                                  # Node
go mod download                              # Go
docker compose up -d                         # if containerized
```

### 4.2 Run dev
How to start it locally:
```
uv run python manage.py runserver            # Django
uv run uvicorn app.main:app --reload         # FastAPI
npm run dev                                   # Node
go run cmd/server/main.go                    # Go
```

### 4.3 Test
- Framework
- Command for a single test and for the full suite
- Coverage tool

### 4.4 Lint / format / type check
- Linter (ruff, eslint, golangci-lint)
- Formatter (ruff format, prettier, gofmt)
- Type checker (mypy, pyright, tsc, go vet)
- Pre-commit hooks (`.pre-commit-config.yaml`, husky)

### 4.5 Build / package / deploy
- Production build
- Container build
- Deploy strategy (CI/CD pipeline, manual, k8s)

---

## Phase 5 — Conventions (auto-detect + user)

### 5.1 Naming conventions (auto)
Observe:
- Python: snake_case modules + PascalCase classes (PEP 8 default), custom prefix?
- Node: camelCase / PascalCase, file naming (kebab-case vs PascalCase for components)
- Folder organization: feature-based vs layer-based

### 5.2 Critical paths (auto + user)
If the user is available, ask:
- "Are there fragile parts of the code that should not be touched?"
- "Are there generated files that must not be edited by hand?"
- "Master configurations that must not be broken?"

**Non-interactive session** (`-p`, subagent, background) or user not available: infer from the signals in the code and mark `**[Inferred]**:` (`**[Inferito]**:` in Italian maps)

| Signal | Inference for topic 8 "NOT touch" |
|---|---|
| Migrations applied in prod | "Do not edit migration files already applied" |
| Generated code (`*.gen.go`, `prisma client`, OpenAPI) | "Regenerated by tools, do not edit by hand" |
| Master configuration in YAML/JSON | "Validate the tooling that reads it before changing the schema" |
| Lock file | "Do not edit by hand, use the package manager" |
| Vendor / node_modules / .venv | "Folders managed by tooling, do not commit changes" |
| `.env` files / secrets | "Do not commit, replace with env vars in prod" |

### 5.3 Lessons learned

Only if traceable to concrete observations of the code. Examples allowed:

✅ *"`[Inferred]` All DB queries go through the `get_db()` dependency injection (observed in 23 endpoints). Bypassing it breaks the connection pool."*

❌ NOT allowed: *"The code is well structured"* (a judgement)

Traceability rule: an inferred lesson is allowed only if it points to a concrete observation of the code, cited in the entry (file, number of occurrences, comment, test) and marked `**[Inferred]**:`. No evidence, no entry.

| | Lessons (topic 7) | NOT touch (topic 8) |
|---|---|---|
| What it holds | A mistake already paid for, or a rule the code respects everywhere, with its cause | What must not be edited by hand, and why |
| Where it comes from | Observation of the code, project history, user | Signals → inferences table in 5.2, user |

No traceable lesson → write in topic 7: "Section filled in by the team over time. Auto-generated: no traceable lesson in this pass."

---

## Phase 6 — Generate the `pmap/` folder

Generate the `pmap/` folder in the chosen location (Step 1.b), from the templates:
- `INDEX.md` from `assets/index_template.md` — always-on. Frontmatter (Location, Project type, Depth, Mode, Auto-update, Date) + routing with ⬜/🟡/✅ **coverage** per topic + "START HERE". Coverage lives ONLY here.
- `map/N-topic.md` from `assets/topic_template.md` — **one file per explored topic**, never a single MAP. In Seed mode create only the files of the explored topics (1, 2, 3), with the `To explore:` line in the two partial ones; the rest stay ⬜ in INDEX with no file. Topic over ~6000 chars → sub-topics `map/N.M-….md`.
- `STATUS.md` + `STATUS.archive.md` from `assets/project_status_template.md` — STATUS current task only; backlog/ideas/Grow areas (in Seed: the ⬜ topics) → archive.
- `CHANGELOG.md` from `assets/changelog_template.md` — first row "Map generated".

Adaptive topics (one `map/` file each):

| Topic | Always? | When |
|---|---|---|
| 1. Metadata | Yes | Always |
| 2. Entry Points | Yes | Always |
| 3. Architecture | Yes | Always |
| 4. Build/Run/Test | Yes | Always |
| 5. Domain Models | Backend only | If an ORM/schema is detected (otherwise `n/a` in INDEX) |
| 6. API Schema | Web backend only | If a web framework is detected (otherwise `n/a` in INDEX) |
| 7. Lessons Learned | Standard+ | If traceable |
| 8. NOT touch | Standard+ | If signals are detected |
| 9. Quick-Lookup | Yes | "Where is..." table |

### Depth filtering

| Depth | Phases included |
|---|---|
| Quick | 0, 1, 2.1-2.2, 3.1, 4.1-4.3 |
| Standard | 0, 1, 2, 3 (except deep 3.4), 4, 5 (auto-detect parts) |
| Deep | All + detail of single modules + complete relations |
