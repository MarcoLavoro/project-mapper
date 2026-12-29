# Discovery Protocol (Generic, Polyglot)

Protocollo passo-passo per mappare un progetto software da zero, indipendentemente dal linguaggio. La Phase 0 detecta il tipo di progetto; le fasi successive si adattano.

**Indice di lettura** — non leggere il file intero: `Grep "^## Phase N"` (o `"^### N.M"`) e poi `Read` con offset sulla sola sezione.

| Sezione | Contenuto | Quando |
|---|---|---|
| Modes | Seed / Full / Grow | Sempre, prima di iniziare |
| Phase 0 | Tipo di progetto dai file marker, multi-stack | Sempre per prima |
| Phase 1 | Metadata: linguaggio, package manager, dipendenze, config, container | Topic 1 |
| Phase 2 | Entry point, route/API (2.2), CLI, worker | Topic 2 e 6 |
| Phase 3 | Struttura cartelle, pattern, sistemi critici (3.3), modelli (3.4) | Topic 3 e 5 |
| Phase 4 | Setup, run, test, lint, build | Topic 4 |
| Phase 5 | Convenzioni, percorsi critici (NOT touch), lessons | Topic 7 e 8 |
| Phase 6 | Generazione dei file di `pmap/`, filtro per depth | A fine discovery |

## Modes: Seed / Full / Grow

Il protocollo si esegue in uno di tre modi (la scelta Full/Progressive è in `../project-mapper-setup/references/discovery-mode-generic.md` Step 1.c):

| Mode | Cosa esegue | Marcatori risultanti |
|---|---|---|
| **Seed** (Progressive iniziale) | Solo Phase 0 + 1 + 2.1 + 3.1 (struttura cartelle). Scheletro minimo | Topic 1 ✅ · topic 2 e 3 🟡 con riga `Da esplorare:` · tutti gli altri ⬜ **senza file** |
| **Full** | Fasi 1→6 filtrate per depth, tutte le sezioni | ✅ dove la fase è completa, 🟡 con `Da esplorare:` dove resta un residuo |
| **Grow** | Un solo topic ⬜/🟡 che il task tocca → SOLO la Phase pertinente. Passi e criterio dei marcatori → `grow.md` | ⬜→🟡 (resta un residuo) o →✅ (fase completa) |

**Marcatori di copertura** ✅/🟡/⬜: vivono solo nel routing di `INDEX.md`, non nei file `map/`. Il criterio (quando un topic è ⬜, 🟡 o ✅) sta in `grow.md` §I marcatori e non è ripetuto qui. Ogni cambio di marcatore → copertura **con data** in `INDEX.md` + riga in `CHANGELOG.md`. Ogni scrittura segue le Regole di SKILL.md (un file per topic, `file:riga` + una riga, soglie in caratteri). Non esplorare aree che il task non tocca.

## Phase 0 — Project Type Detection

Sempre eseguita per prima. Costo molto basso, valore altissimo.

### 0.1 Glob dei file marker

Cerca file/cartelle marker per identificare il tipo di progetto. Ogni hit suggerisce stack/framework:

| Marker | Conseguenza |
|---|---|
| `pyproject.toml` | Python moderno (PEP 621 / poetry / uv / hatch) |
| `requirements.txt` | Python (più legacy, ma comune) |
| `setup.py` / `setup.cfg` | Python (legacy o library tradizionale) |
| `Pipfile` / `Pipfile.lock` | Python con pipenv |
| `environment.yml` | Python conda (spesso data science) |
| `manage.py` | **Django** (Python) |
| `app.py` / `wsgi.py` / `asgi.py` | Probabile Flask / FastAPI / Django |
| `main.py` con `FastAPI()` | **FastAPI** (grep da fare) |
| `package.json` | **Node.js / JS / TS** |
| `package-lock.json` / `yarn.lock` / `pnpm-lock.yaml` / `bun.lock` (o il vecchio `bun.lockb`) | Lock file → identifica package manager |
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
| `Dockerfile` | Containerizzato |
| `docker-compose.yml` / `compose.yml` | Multi-container dev/prod |
| `.github/workflows/` | GitHub Actions CI/CD |
| `.gitlab-ci.yml` | GitLab CI |
| `index.html` standalone in root | Sito statico / SPA |
| `Assets/` + `ProjectSettings/` + `Packages/manifest.json` | **Unity** → fermati: mappa da creare → `unity-project-mapper-setup`, mappa esistente → `unity-project-mapper` |
| `nx.json` / `turbo.json` / `lerna.json` / `pnpm-workspace.yaml` | **Monorepo** |
| `Cargo.toml` con `[workspace]` | Rust workspace (monorepo) |
| `go.work` | Go workspace |

### 0.2 Output Phase 0

Compila una sentenza riassuntiva, esempio:
> *"Python + FastAPI + SQLAlchemy + Alembic + pytest + uv (PEP 621). Backend API single-project. Dockerized. CI su GitHub Actions."*

> *"Monorepo pnpm + Turborepo. apps/web (Next.js + React + TailwindCSS), apps/api (NestJS + TypeORM), packages/ui (shared component library), packages/types (shared types)."*

### 0.3 Multi-stack projects

Progetti possono avere più stack (es. backend Python + frontend React). In quel caso:
- Mappa il monorepo a livello di radice (cartelle, dependencies dei sub-project)
- Per ogni sub-project significativo, esegui Phase 1-5 ridotto
- Un sotto-topic per sub-project significativo (es. `map/3.1-backend.md`, `map/3.2-frontend.md`), ognuno con la sua riga in INDEX

#### "Lossy monorepo" (caso comune nei full-stack template)

Non tutti i monorepo usano un workspace manager formale (pnpm workspaces, Nx, Turborepo). Esiste un pattern frequente nei full-stack starter:

```
<root>/
├── backend/          # Python (FastAPI/Django) — pyproject.toml proprio
├── frontend/         # Node.js (React/Next) — package.json proprio
├── docker-compose.yml  # Unico orchestratore
└── .github/          # CI condiviso
```

**Detection**: `docker-compose.yml` o `compose.yml` in root + sub-cartelle con manifest separati (`pyproject.toml`, `package.json`) + **assenza** di workspace manager (`pnpm-workspace.yaml`, `nx.json`, `turbo.json`, `lerna.json`).

**Come mapparlo**:
- Sezione 1 (Metadata): nota che è un lossy monorepo orchestrato via Docker Compose, senza workspace manager
- Sezione 3 (Architecture): mostra struttura root + brief recap di ciascun sub-project
- Esegui Phase 1-5 per `backend/` (usando `python-patterns.md`) e per `frontend/` (usando `node-patterns.md`) separatamente
- Documenta in §9 Quick-Lookup: "per lanciare il sistema intero → `docker compose up`"

---

## Phase 1 — Project Metadata

Sempre eseguita. Bassissimo costo, alto valore.

### 1.1 Language version
- Python: `python_requires` in setup.py/pyproject.toml, `.python-version` (pyenv), runtime in Dockerfile
- Node: `engines.node` in package.json, `.nvmrc`, `.node-version`
- Go: `go.mod` → `go X.Y`
- Rust: `rust-toolchain.toml`, `Cargo.toml` → `rust-version`
- Java: `<java.version>` in pom.xml, `jvmTarget` in build.gradle

### 1.2 Package manager
Identifica da lock file:
- Python: `uv.lock` (uv), `poetry.lock` (Poetry), `Pipfile.lock` (pipenv), nessuno (pip raw)
- Node: `package-lock.json` (npm), `yarn.lock` (Yarn), `pnpm-lock.yaml` (pnpm), `bun.lock` (Bun; `bun.lockb` nei progetti più vecchi)

### 1.3 Dependencies critical
Leggi il manifest di dependencies, estrai quelle architetturalmente rilevanti. **NON elencare tutte** — solo quelle che cambiano come si lavora col progetto.

Per Python esempi critical:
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

Vedi `python-patterns.md` per la lista completa con conseguenze architetturali.

### 1.4 Configuration & secrets
- `.env.example` / `.env.template`: variabili che il progetto si aspetta
- `config/` o `settings/`: file di configurazione
- Secrets management: Doppler, Vault, AWS Secrets Manager, .env loaders (python-dotenv, dotenv)

### 1.5 Containerization & infra
- `Dockerfile`: come si builda il container
- `docker-compose.yml`: servizi (Postgres, Redis, Mailpit, etc.)
- `Makefile` / `Justfile` / `taskfile.yml`: scorciatoie comandi
- `terraform/`, `ansible/`, `pulumi/`: IaC (se presenti)
- `.github/workflows/`: CI/CD pipelines

---

## Phase 2 — Entry Points

Cuore della mappa: da dove parte l'app e dove sono i punti di ingresso?

### 2.1 Main entry point
Dove parte l'esecuzione:
- Python: `if __name__ == "__main__"`, `manage.py runserver` (Django), `uvicorn app.main:app` (FastAPI), CLI tools (`if __name__ == "__main__": typer.run(...)`)
- Node: `package.json` → `"main"` / `"scripts.start"`, `index.js`, `src/main.ts`, `pages/index.tsx`
- Go: `func main()` in `cmd/<name>/main.go` o `main.go`
- Rust: `src/main.rs` o `src/bin/<name>.rs`

### 2.2 Web routes / API surface (se applicabile)
Per backend web:
- Django: `urls.py` (root + per-app)
- FastAPI: `app.include_router(...)`, `@router.get(...)`, `@router.post(...)`
- Flask: `@app.route(...)`, blueprint
- Express: `app.use(...)`, `app.get(...)`, route file
- NestJS: `@Controller`, decoratori route

Compila tabella endpoint principali (non TUTTI, solo quelli architetturalmente significativi):
```
| Method | Path | Handler | Note |
|---|---|---|---|
| GET | /api/v1/users | UserController.list | Auth required |
| POST | /api/v1/orders | OrderController.create | Idempotente |
```

### 2.3 CLI commands (se applicabile)
- Python Click/Typer: `@click.command`, `@app.command()`
- Django: management commands in `<app>/management/commands/`
- Node: `bin/` scripts, CLI tools
- Go: cobra commands

### 2.4 Worker / background tasks (se applicabile)
- Celery: `@app.task`, `tasks.py`
- RQ / dramatiq / arq: simili
- BullMQ / Bee Queue (Node): job processor
- Cron tasks: scheduler config

---

## Phase 3 — Architecture

### 3.1 Folder structure overview
Documenta la convenzione di organizzazione: src-layout vs flat-layout, monorepo, MVC, hexagonal, etc.

Mappa le cartelle principali con commento di una riga:
```
src/
├── api/         # endpoint FastAPI
├── core/        # config, security, dependencies DI
├── models/      # SQLAlchemy ORM
├── schemas/     # Pydantic v2 DTOs
├── services/    # business logic
├── workers/     # Celery tasks
└── utils/       # helper trasversali
```

### 3.2 Architectural pattern(s)
Spesso un progetto usa più pattern in stack, uno dentro l'altro:
- MVC / MVP / MVVM (Django, Spring, Rails)
- Hexagonal / Ports & Adapters (DDD-style)
- Clean Architecture (entities/use cases/interface adapters/frameworks)
- Layered (controllers/services/repositories)
- Domain-Driven Design
- Event-driven (pub/sub, message broker)
- CQRS / Event Sourcing
- Pipeline / data flow (ETL, ML pipeline)

**Non forzare un singolo pattern**. Documenta tutti quelli presenti e a che layer operano.

### 3.3 Critical systems

#### Auth & authorization
- Sistema di auth: session-based, JWT, OAuth, SAML, custom?
- Library: dj-rest-auth, authlib, passport, auth0-sdk, lucia-auth, NextAuth.js
- Roles/permissions: Django permissions, casbin, Cerbos, custom RBAC
- Quale endpoint protegge cosa?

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
Mappa le entità core (models / schemas / structs) con relazioni 1-line:
```
User 1—N Order N—1 Product
User 1—1 Profile
Order 1—N OrderItem N—1 Product
```

Mostra solo i modelli **architetturalmente significativi**, non TUTTI.

---

## Phase 4 — Build / Test / Run

Comandi giornalieri che servono allo sviluppatore.

### 4.1 Setup
Come si setta l'ambiente dev:
```
git clone <repo>
uv venv && uv pip sync requirements.txt    # Python uv
poetry install                              # Python poetry
npm install                                  # Node
go mod download                              # Go
docker compose up -d                         # se containerizzato
```

### 4.2 Run dev
Come si avvia in locale:
```
uv run python manage.py runserver            # Django
uv run uvicorn app.main:app --reload         # FastAPI
npm run dev                                   # Node
go run cmd/server/main.go                    # Go
```

### 4.3 Test
- Framework
- Comando per single test e full suite
- Coverage tool

### 4.4 Lint / format / type check
- Linter (ruff, eslint, golangci-lint)
- Formatter (ruff format, prettier, gofmt)
- Type checker (mypy, pyright, tsc, go vet)
- Pre-commit hooks (`.pre-commit-config.yaml`, husky)

### 4.5 Build / package / deploy
- Build production
- Container build
- Deploy strategy (CI/CD pipeline, manual, k8s)

---

## Phase 5 — Conventions (auto-detect + utente)

### 5.1 Naming conventions (auto)
Osserva:
- Python: snake_case modules + PascalCase classes (PEP 8 default), prefix custom?
- Node: camelCase / PascalCase, file naming (kebab-case vs PascalCase per components)
- Folder organization: feature-based vs layer-based

### 5.2 Critical paths (auto + utente)
Se l'utente è disponibile, chiedi:
- "Ci sono parti del codice fragili da non toccare?"
- "Ci sono file generati che non vanno modificati a mano?"
- "Configurazioni master da non rompere?"

**Sessione non interattiva** (`-p`, subagent, background) o utente non disponibile: inferisci dai segnali del codice e marca `**[Inferito]**:`

| Segnale | Inferenza per §"NOT touch" |
|---|---|
| Migrations applicate in prod | "Non editare file migrations già applicate" |
| Generated code (`*.gen.go`, `prisma client`, OpenAPI) | "Rigenerati da tool, non editare a mano" |
| Configurazione master in YAML/JSON | "Validare il tooling che la legge prima di cambiare schema" |
| Lock file | "Non editare a mano, usa il package manager" |
| Vendor / node_modules / .venv | "Cartelle gestite da tooling, non committare modifiche" |
| File `.env` / secrets | "Non committare, sostituire con env vars in prod" |

### 5.3 Lessons learned

Solo se tracciabili a osservazioni concrete del codice. Esempi ammessi:

✅ *"`[Inferito]` Tutte le query DB passano da `get_db()` dependency injection (osservato in 23 endpoint). Bypassare rompe la connection pool."*

❌ NON ammesso: *"Il codice è ben strutturato"* (giudizio)

Regola di tracciabilità: una lesson inferita è ammessa solo se rimanda a un'osservazione concreta del codice, citata nella voce (file, numero di occorrenze, commento, test) e marcata `**[Inferito]**:`. Senza evidenza non si scrive.

| | Lessons (topic 7) | NOT touch (topic 8) |
|---|---|---|
| Cosa contiene | Un errore già pagato o una regola che il codice rispetta ovunque, con la causa | Ciò che non va modificato a mano, e perché |
| Da dove viene | Osservazione del codice, storia del progetto, utente | Tabella segnali → inferenze di 5.2, utente |

Nessuna lesson tracciabile → scrivi nel topic 7: «Sezione popolata dal team col tempo. Auto-generata: nessuna lesson tracciabile in questa pass.»

---

## Phase 6 — Generate cartella `pmap/`

Genera la cartella `pmap/` nella location scelta (Step 1.b), dai template:
- `INDEX.md` da `assets/index_template.md` — always-on. Frontmatter (Location, Project type, Depth, Mode, Auto-update, Date) + routing con **copertura** ⬜/🟡/✅ per topic + "DA QUI". La copertura vive SOLO qui.
- `map/N-topic.md` da `assets/topic_template.md` — **un file per topic esplorato**, mai un MAP unico. In modo Seed crea solo i file dei topic esplorati (1, 2, 3), con la riga `Da esplorare:` nei due parziali; i restanti restano ⬜ in INDEX senza file. Topic oltre ~6000 c → sotto-topic `map/N.M-….md`.
- `STATUS.md` + `STATUS.archive.md` da `assets/project_status_template.md` — STATUS solo task corrente; backlog/idee/aree Grow (in Seed: i topic ⬜) → archivio.
- `CHANGELOG.md` da `assets/changelog_template.md` — prima riga "Mappa generata".

Topic adattivi (un file `map/` ciascuno):

| Topic | Sempre? | Quando |
|---|---|---|
| 1. Metadata | Sì | Sempre |
| 2. Entry Points | Sì | Sempre |
| 3. Architecture | Sì | Sempre |
| 4. Build/Run/Test | Sì | Sempre |
| 5. Domain Models | Solo backend | Se ORM/schema rilevati (altrimenti `n/a` in INDEX) |
| 6. API Schema | Solo web backend | Se framework web rilevato (altrimenti `n/a` in INDEX) |
| 7. Lessons Learned | Standard+ | Se tracciabili |
| 8. NOT touch | Standard+ | Se segnali rilevati |
| 9. Quick-Lookup | Sì | "Dove sta..." tabella |

### Depth filtering

| Depth | Phasi incluse |
|---|---|
| Quick | 0, 1, 2.1-2.2, 3.1, 4.1-4.3 |
| Standard | 0, 1, 2, 3 (escluso 3.4 deep), 4, 5 (auto-detect parts) |
| Deep | Tutte + dettaglio singoli moduli + relazioni complete |
