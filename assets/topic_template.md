# Topic template — one file per topic in `map/`

> Each block below (between the `=== map/… ===` lines) becomes **a separate file** in `pmap/map/`. Never a single file.
> Create only the files of the topics you explored; the others stay ⬜ in INDEX without a file (never a placeholder file).
> Topic explored in part (🟡) → last line of the file: `To explore: <missing sub-phases>`. Remove it when the phase is complete (✅).
> **Entry style** (mandatory): `` `file:line` — summary ≤ ~120 c ``. Tables and bullets, no paragraphs, no generic examples.
> **Limit ~6000 c per file**: over it → sub-topic `map/N.M-name.md` + routing row in INDEX.
> Header of every file: `# N · Title` + one line `> Updated: {{DATE}} · Routing → ../INDEX.md`.
> New map: headings as below, entries in the user's language. Map that already exists: keep its headings.

=== map/1-metadata.md ===

# 1 · Metadata

| Field | Value |
|---|---|
| Languages / version | {{LANGUAGES}} {{LANG_VERSION}} |
| Framework | {{FRAMEWORKS}} |
| Package manager / build | {{PKG_MANAGER}} · {{BUILD_SYSTEM}} |
| Runtime / container / CI | {{RUNTIME}} · {{DOCKER}} · {{CICD}} |
| Config / secrets | `{{CONFIG_PATH}}` · {{SECRETS_STRATEGY}} |

Deps that change how you work (not all of them):
- `{{DEP}}` {{VER}} — {{ROLE}}

=== map/2-entry-points.md ===

# 2 · Entry points

- Start: `{{MAIN_FILE}}:{{LINE}}` — `{{RUN_COMMAND}}`
- CLI: `{{CLI_FILE}}` — {{COMMANDS}}
- Worker: `{{WORKER_FILE}}` — {{WHAT}}

| Method | Path | Handler (`file:line`) | Auth |
|---|---|---|---|
| {{METHOD}} | {{PATH}} | `{{HANDLER}}` | {{AUTH}} |

=== map/3-architecture.md ===

# 3 · Architecture

Folders (first/second level only, one line each):
- `{{DIR}}/` — {{PURPOSE}}

Patterns: {{PATTERNS_ONE_LINE}}

Critical systems (one per line; if one grows → `map/3.N-name.md`):
- Auth: `{{FILE}}:{{LINE}}` — {{STRATEGY}}
- DB/persistence: `{{FILE}}` — {{DB}} · {{ORM}} · migrations {{TOOL}}
- Async/queue: `{{FILE}}` — {{QUEUE}}
- Logging: `{{FILE}}` — {{LOGGER}}

Key flows (3-5, one line, arrows):
- {{FLOW}}: `a.py:fn` → `b.py:fn` → {{OUTCOME}}

=== map/4-build-run-test.md ===

# 4 · Build / Run / Test

| Action | Command |
|---|---|
| Setup | `{{SETUP}}` |
| Run dev | `{{RUN}}` |
| Test all / single | `{{TEST_ALL}}` · `{{TEST_SINGLE}}` |
| Lint / format / types | `{{LINT}}` · `{{FORMAT}}` · `{{TYPECHECK}}` |
| Build prod | `{{BUILD}}` |
| CI | {{CI_PROVIDER}} — {{TRIGGERS}} |

=== map/5-domain-models.md ===

# 5 · Domain Models  *(only with an ORM/schema; otherwise `n/a` in INDEX, no file)*

Relations: `{{A}} 1—N {{B}} N—1 {{C}}`

| Model | `file:line` | Notes (one line) |
|---|---|---|
| {{MODEL}} | `{{FILE}}` | {{NOTES}} |

=== map/6-api-contracts.md ===

# 6 · API Schema / Contracts  *(only with formal contracts; otherwise `n/a`)*

- OpenAPI / GraphQL / proto / shared types: `{{PATH}}` — {{NOTES}}

=== map/7-lessons.md ===

# 7 · Lessons / gotcha

> Traceable facts only. `[Inferred]` if deduced from the code. One line each.

- `{{FILE}}:{{LINE}}` — {{LESSON}}

=== map/8-not-touch.md ===

# 8 · Things to NOT touch

- `{{PATH}}` — {{REASON}}

=== map/9-quick-lookup.md ===

# 9 · Quick-lookup "where is..."

| Looking for | Go to |
|---|---|
| {{WHAT}} | `{{FILE}}:{{LINE}}` |
