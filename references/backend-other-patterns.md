# Backend Other Patterns (Go / Rust / Java / Kotlin / PHP / Ruby)

**Light** coverage of the non-Python/Node backends. Enough to recognize the stack and find your way.

## Go

### Detection
- `go.mod` (module manifest)
- `go.sum` (lock-equivalent)
- `*.go` files
- `cmd/` folder, typical for entry points

### Idiomatic structure
```
<module-root>/
├── go.mod
├── go.sum
├── cmd/
│   └── <appname>/main.go            # Entry point binary
├── internal/                         # Private packages (not importable by other modules)
│   ├── handler/                      # HTTP handlers
│   ├── service/                      # Business logic
│   ├── repository/                   # DB layer
│   └── domain/                       # Models/entities
├── pkg/                              # Public libraries (reusable by others)
├── api/                              # OpenAPI specs, proto files
└── deployments/                      # Docker, k8s manifests
```

### Web frameworks
| Framework | Detection | Notes |
|---|---|---|
| **net/http** (stdlib) | No framework imported | Minimalist pattern |
| **gin** | `github.com/gin-gonic/gin` | Most popular, middleware chain |
| **echo** | `github.com/labstack/echo` | Fast, similar to gin |
| **fiber** | `github.com/gofiber/fiber` | Express-like, on top of fasthttp |
| **chi** | `github.com/go-chi/chi` | Idiomatic, stdlib-compatible |
| **gorilla/mux** | `github.com/gorilla/mux` | Legacy but still used |

### ORM / DB
- **sqlx**: extension of database/sql, ergonomic
- **GORM**: full ORM with migrations
- **sqlc**: type-safe SQL → Go code generation
- **ent**: Facebook ORM, schema-as-code
- **bun**: modern ORM

### Critical patterns
- **Dependency Injection**: manual (passing interfaces to constructors) or `wire` (Google, codegen)
- **Errors as values**: `if err != nil` everywhere, no exceptions
- **Context propagation**: `context.Context` as the first parameter
- **Goroutines + channels** for concurrency
- **Interface segregation**: small interfaces (1-2 methods), accepted at boundaries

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
- `src/main.rs` or `src/lib.rs`
- `target/` (build output, gitignored)

### Idiomatic structure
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
- `Cargo.toml` with `[workspace]` + `members = ["app", "lib1", "lib2"]`

### Web frameworks
| Framework | Detection | Notes |
|---|---|---|
| **actix-web** | `actix-web` in deps | High performance, mature |
| **axum** | `axum` in deps | Tokio-based, type-safe routing |
| **rocket** | `rocket` in deps | Macro-heavy, ergonomic |
| **warp** | `warp` in deps | Filter-based, functional |
| **poem** | `poem` in deps | Async, OpenAPI built-in |

### Async runtime
- **tokio**: de facto standard (`#[tokio::main]`)
- **async-std**: alternative runtime
- **smol**: lightweight

### ORM / DB
- **sqlx**: async, compile-time checked queries
- **diesel**: synchronous, mature ORM
- **sea-orm**: async ORM built on SQLx
- **rusqlite**: SQLite direct

### Critical patterns
- **Ownership & borrowing**: zero-cost memory safety
- **Result<T, E>**: error handling (no exceptions)
- **Traits** instead of classes (composition through impl blocks)
- **Procedural macros** for derive (Serialize, Deserialize, etc.)

### Tools
- `cargo test` — test
- `cargo clippy` — linter
- `cargo fmt` (rustfmt) — formatting
- `cargo check` — fast type check without a build

---

## Java / Kotlin

### Detection
- `pom.xml` → **Maven**
- `build.gradle` / `build.gradle.kts` → **Gradle**
- `*.java` or `*.kt` files
- `src/main/java/` / `src/main/kotlin/`

### Standard Maven/Gradle structure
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

### Web frameworks
| Framework | Detection | Notes |
|---|---|---|
| **Spring Boot** | `org.springframework.boot` | Dominant. `@SpringBootApplication`, `@RestController` |
| **Quarkus** | `io.quarkus` | Cloud-native, fast startup |
| **Micronaut** | `io.micronaut` | DI compile-time, lightweight |
| **Ktor** (Kotlin) | `io.ktor` | Coroutine-first, idiomatic Kotlin |
| **Javalin** | `io.javalin` | Lightweight, Kotlin/Java |
| **Vert.x** | `io.vertx` | Reactive, polyglot |

### Critical Spring Boot patterns
- **`@Controller` / `@RestController`** — HTTP entry points
- **`@Service`** — business logic
- **`@Repository`** — data access (JPA)
- **`@Component`** — generic DI bean
- **`@Configuration`** — config classes
- **`application.yml` / `application.properties`** — config (profiles per env: -dev, -prod)
- **Spring Data JPA** — ORM (Hibernate underneath)
- **Spring Security** — auth/authz

### ORM
- **JPA / Hibernate**: standard enterprise
- **jOOQ**: type-safe SQL DSL
- **Exposed** (Kotlin): JetBrains, idiomatic Kotlin
- **MyBatis**: SQL mapping

### Testing
- **JUnit 5** (Jupiter)
- **TestNG** (alternative)
- **Mockito** for mocking
- **Spring Boot Test**: `@SpringBootTest`
- **Testcontainers**: integration tests with real DBs

### Tools
- `mvn clean install` / `gradle build`
- **SonarQube** for quality
- **SpotBugs** / **PMD** linter
- **Checkstyle** style

---

## PHP

### Detection
- `composer.json` (Composer manifest)
- `composer.lock`
- `*.php` files
- `vendor/` (installed dependencies)

### Web frameworks
| Framework | Detection | Notes |
|---|---|---|
| **Laravel** | `laravel/framework` in composer | Most popular, full-stack |
| **Symfony** | `symfony/symfony` or components | Enterprise, component-based |
| **CodeIgniter** | `codeigniter4/framework` | Lightweight, legacy |
| **Slim** | `slim/slim` | Micro-framework |
| **Yii** | `yiisoft/yii2` | Component-based |

### Laravel patterns
- **Eloquent ORM**: Active Record
- **Artisan CLI**: `php artisan` for management
- **Blade templating**: views
- **Routes**: `routes/web.php`, `routes/api.php`
- **Service Container** (DI)
- **Jobs/Queues** for background work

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
- `config/` folder (typical of Rails)

### Web frameworks
| Framework | Detection | Notes |
|---|---|---|
| **Rails** | `rails` in Gemfile | Dominant. `config/routes.rb`, `app/controllers/`, `app/models/` |
| **Sinatra** | `sinatra` in Gemfile | Micro, single-file possible |
| **Hanami** | `hanami` in Gemfile | Modern, modular |
| **Roda** | `roda` in Gemfile | Tree routing, lightweight |

### Rails patterns
- **MVC strict**: `app/models/`, `app/controllers/`, `app/views/`
- **Convention over Configuration**
- **Active Record**: built-in ORM
- **Migrations**: `db/migrate/<timestamp>_*.rb`
- **Routes**: `config/routes.rb`
- **Background jobs**: Sidekiq, Resque, Active Job

### Common
- **Bundler** + Gemfile
- **RSpec** or **Minitest** testing
- **Rubocop**: linter/formatter
- **rake**: task runner

---

## When to document it in the map

For every stack, give priority in the map to:

1. **Framework + version**, read from the project's manifest (not from memory)
2. **Official folder structure vs the project's convention** (Go internal/, Rails app/, etc.)
3. **Database & ORM strategy** (e.g. JPA + Hibernate + Postgres + Flyway migrations)
4. **Build & test commands used daily**
5. **DI / IoC framework** if present
6. **Async / concurrency model** (Go goroutines, Tokio, Kotlin coroutines, Sidekiq queue)
7. **Dominant pattern** (Active Record vs Repository, MVC vs Hexagonal, etc.)
8. **CI/CD pipeline**

Do not go into language details unless they matter for "how to find your way in the codebase".
