# Backend Other Patterns (Go / Rust / Java / Kotlin / PHP / Ruby)

Coverage **light** per backend non-Python/Node. Sufficiente per riconoscere e orientarsi.

## Go

### Detection
- `go.mod` (module manifest)
- `go.sum` (lock-equivalent)
- `*.go` files
- `cmd/` cartella tipica per entry points

### Struttura idiomatica
```
<module-root>/
├── go.mod
├── go.sum
├── cmd/
│   └── <appname>/main.go            # Entry point binary
├── internal/                         # Package privati (non importabili da altri moduli)
│   ├── handler/                      # HTTP handlers
│   ├── service/                      # Business logic
│   ├── repository/                   # DB layer
│   └── domain/                       # Models/entities
├── pkg/                              # Library pubblici (riusabili da altri)
├── api/                              # OpenAPI specs, proto files
└── deployments/                      # Docker, k8s manifests
```

### Frameworks web
| Framework | Detection | Note |
|---|---|---|
| **net/http** (stdlib) | Nessun framework imported | Pattern minimalista |
| **gin** | `github.com/gin-gonic/gin` | Più popolare, middleware chain |
| **echo** | `github.com/labstack/echo` | Performante, simile a gin |
| **fiber** | `github.com/gofiber/fiber` | Express-like, su fasthttp |
| **chi** | `github.com/go-chi/chi` | Idiomatico, stdlib-compatible |
| **gorilla/mux** | `github.com/gorilla/mux` | Legacy ma ancora usato |

### ORM / DB
- **sqlx**: extension a database/sql, ergonomico
- **GORM**: full ORM con migrations
- **sqlc**: type-safe SQL → Go code generation
- **ent**: Facebook ORM, schema-as-code
- **bun**: ORM moderno

### Patterns critici
- **Dependency Injection**: manuale (passare interfaces nei costruttori) o `wire` (Google, codegen)
- **Errors as values**: `if err != nil` ovunque, no exceptions
- **Context propagation**: `context.Context` come primo parametro
- **Goroutines + channels** per concurrency
- **Interface segregation**: piccole interfacce (1-2 metodi), accepted at boundaries

### Tools
- `go test ./...` — test
- `go vet` — basic static analysis
- `golangci-lint` — meta-linter
- `gofmt` / `gofumpt` — formatting

---

## Rust

### Detection
- `Cargo.toml` (manifest)
- `Cargo.lock` (lock)
- `src/main.rs` o `src/lib.rs`
- `target/` (build output, gitignored)

### Struttura idiomatica
```
<crate-root>/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── main.rs              # Binary entry
│   ├── lib.rs               # Library entry
│   ├── <module>.rs          # Modules
│   └── <module>/
│       └── mod.rs
├── tests/                   # Integration tests
└── benches/                 # Benchmarks
```

### Workspaces (monorepo)
- `Cargo.toml` con `[workspace]` + `members = ["app", "lib1", "lib2"]`

### Frameworks web
| Framework | Detection | Note |
|---|---|---|
| **actix-web** | `actix-web` in deps | Performante, mature |
| **axum** | `axum` in deps | Tokio-based, type-safe routing |
| **rocket** | `rocket` in deps | Macro-heavy, ergonomico |
| **warp** | `warp` in deps | Filter-based, funzionale |
| **poem** | `poem` in deps | Async, OpenAPI built-in |

### Async runtime
- **tokio**: standard de facto (`#[tokio::main]`)
- **async-std**: runtime alternativo
- **smol**: lightweight

### ORM / DB
- **sqlx**: async, compile-time checked queries
- **diesel**: synchronous, mature ORM
- **sea-orm**: ORM async costruito su SQLx
- **rusqlite**: SQLite direct

### Patterns critici
- **Ownership & borrowing**: zero-cost memory safety
- **Result<T, E>**: error handling (no exceptions)
- **Traits** invece di classes (composizione via impl blocks)
- **Procedural macros** per derive (Serialize, Deserialize, ecc.)

### Tools
- `cargo test` — test
- `cargo clippy` — linter
- `cargo fmt` (rustfmt) — formatting
- `cargo check` — fast type check senza build

---

## Java / Kotlin

### Detection
- `pom.xml` → **Maven**
- `build.gradle` / `build.gradle.kts` → **Gradle**
- `*.java` o `*.kt` files
- `src/main/java/` / `src/main/kotlin/`

### Struttura Maven/Gradle standard
```
<project-root>/
├── pom.xml | build.gradle
├── src/
│   ├── main/
│   │   ├── java/        | kotlin/
│   │   │   └── com/<org>/<project>/...
│   │   └── resources/    # application.yml, static config
│   └── test/
│       ├── java/        | kotlin/
│       └── resources/
└── target/              | build/    # build output
```

### Frameworks web
| Framework | Detection | Note |
|---|---|---|
| **Spring Boot** | `org.springframework.boot` | Dominante. `@SpringBootApplication`, `@RestController` |
| **Quarkus** | `io.quarkus` | Cloud-native, fast startup |
| **Micronaut** | `io.micronaut` | DI compile-time, lightweight |
| **Ktor** (Kotlin) | `io.ktor` | Coroutine-first, idiomatico Kotlin |
| **Javalin** | `io.javalin` | Lightweight, Kotlin/Java |
| **Vert.x** | `io.vertx` | Reactive, polyglot |

### Spring Boot patterns critici
- **`@Controller` / `@RestController`** — entry HTTP
- **`@Service`** — business logic
- **`@Repository`** — data access (JPA)
- **`@Component`** — generic DI bean
- **`@Configuration`** — config classes
- **`application.yml` / `application.properties`** — config (profili per env: -dev, -prod)
- **Spring Data JPA** — ORM (Hibernate sotto)
- **Spring Security** — auth/authz

### ORM
- **JPA / Hibernate**: standard enterprise
- **jOOQ**: type-safe SQL DSL
- **Exposed** (Kotlin): JetBrains, idiomatico Kotlin
- **MyBatis**: SQL mapping

### Testing
- **JUnit 5** (Jupiter)
- **TestNG** (alternativo)
- **Mockito** per mocking
- **Spring Boot Test**: `@SpringBootTest`
- **Testcontainers**: integration test con DB reali

### Tools
- `mvn clean install` / `gradle build`
- **SonarQube** per quality
- **SpotBugs** / **PMD** linter
- **Checkstyle** style

---

## PHP

### Detection
- `composer.json` (Composer manifest)
- `composer.lock`
- `*.php` files
- `vendor/` (dipendenze installate)

### Frameworks web
| Framework | Detection | Note |
|---|---|---|
| **Laravel** | `laravel/framework` in composer | Più popolare, full-stack |
| **Symfony** | `symfony/symfony` o componenti | Enterprise, component-based |
| **CodeIgniter** | `codeigniter4/framework` | Lightweight, legacy |
| **Slim** | `slim/slim` | Micro-framework |
| **Yii** | `yiisoft/yii2` | Componenti-based |

### Laravel patterns
- **Eloquent ORM**: Active Record
- **Artisan CLI**: `php artisan` per gestione
- **Blade templating**: views
- **Routes**: `routes/web.php`, `routes/api.php`
- **Service Container** (DI)
- **Jobs/Queues** per background

### Common
- **Composer**: package manager
- **PHPUnit**: testing
- **PHP-CS-Fixer** / **PHP_CodeSniffer**: style
- **PHPStan** / **Psalm**: static analysis

---

## Ruby

### Detection
- `Gemfile` + `Gemfile.lock`
- `*.rb` files
- `config/` cartella (tipico Rails)

### Frameworks web
| Framework | Detection | Note |
|---|---|---|
| **Rails** | `rails` in Gemfile | Dominante. `config/routes.rb`, `app/controllers/`, `app/models/` |
| **Sinatra** | `sinatra` in Gemfile | Micro, single-file possible |
| **Hanami** | `hanami` in Gemfile | Modern, modular |
| **Roda** | `roda` in Gemfile | Tree routing, lightweight |

### Rails patterns
- **MVC strict**: `app/models/`, `app/controllers/`, `app/views/`
- **Convention over Configuration**
- **Active Record**: ORM nativo
- **Migrations**: `db/migrate/<timestamp>_*.rb`
- **Routes**: `config/routes.rb`
- **Background jobs**: Sidekiq, Resque, Active Job

### Common
- **Bundler** + Gemfile
- **RSpec** o **Minitest** testing
- **Rubocop**: linter/formatter
- **rake**: task runner

---

## Quando documentare nella mappa

Per ogni stack, prioritizza nella mappa:

1. **Framework + versione**, letta dal manifest del progetto (non a memoria)
2. **Struttura cartelle ufficiale vs convenzione progetto** (Go internal/, Rails app/, etc.)
3. **Database & ORM strategy** (es. JPA + Hibernate + Postgres + Flyway migrations)
4. **Build & test commands giornalieri**
5. **DI / IoC framework** se presente
6. **Async / concurrency model** (Go goroutines, Tokio, Coroutines Kotlin, Sidekiq queue)
7. **Pattern dominante** (Active Record vs Repository, MVC vs Hexagonal, etc.)
8. **CI/CD pipeline**

Non scendere nei dettagli del linguaggio se non rilevante per "come orientarsi nel codebase".
