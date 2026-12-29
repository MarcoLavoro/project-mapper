# Template topic — un file per topic in `map/`

> Ogni blocco sotto (tra le righe `=== map/… ===`) diventa **un file separato** in `pmap/map/`. Mai un file unico.
> Crea solo i file dei topic esplorati; gli altri restano ⬜ in INDEX senza file (mai un file-segnaposto).
> Topic esplorato in parte (🟡) → ultima riga del file: `Da esplorare: <sottofasi mancanti>`. Si toglie quando la fase è completa (✅).
> **Stile voce** (obbligatorio): `` `file:riga` — sintesi ≤ ~120 c ``. Tabelle e bullet, niente paragrafi, niente esempi generici.
> **Tetto ~6000 c per file**: oltre → sotto-topic `map/N.M-nome.md` + riga di routing in INDEX.
> Header di ogni file: `# N · Titolo` + una riga `> Updated: {{DATE}} · Routing → ../INDEX.md`.

=== map/1-metadata.md ===

# 1 · Metadata

| Campo | Valore |
|---|---|
| Linguaggi / versione | {{LANGUAGES}} {{LANG_VERSION}} |
| Framework | {{FRAMEWORKS}} |
| Package manager / build | {{PKG_MANAGER}} · {{BUILD_SYSTEM}} |
| Runtime / container / CI | {{RUNTIME}} · {{DOCKER}} · {{CICD}} |
| Config / segreti | `{{CONFIG_PATH}}` · {{SECRETS_STRATEGY}} |

Deps che cambiano come si lavora (non tutte):
- `{{DEP}}` {{VER}} — {{ROLE}}

=== map/2-entry-points.md ===

# 2 · Entry points

- Avvio: `{{MAIN_FILE}}:{{LINE}}` — `{{RUN_COMMAND}}`
- CLI: `{{CLI_FILE}}` — {{COMMANDS}}
- Worker: `{{WORKER_FILE}}` — {{WHAT}}

| Method | Path | Handler (`file:riga`) | Auth |
|---|---|---|---|
| {{METHOD}} | {{PATH}} | `{{HANDLER}}` | {{AUTH}} |

=== map/3-architecture.md ===

# 3 · Architecture

Cartelle (solo primo/secondo livello, una riga ciascuna):
- `{{DIR}}/` — {{PURPOSE}}

Pattern: {{PATTERNS_ONE_LINE}}

Critical systems (uno per riga; se uno cresce → `map/3.N-nome.md`):
- Auth: `{{FILE}}:{{LINE}}` — {{STRATEGY}}
- DB/persistenza: `{{FILE}}` — {{DB}} · {{ORM}} · migrazioni {{TOOL}}
- Async/queue: `{{FILE}}` — {{QUEUE}}
- Logging: `{{FILE}}` — {{LOGGER}}

Flussi chiave (3-5, una riga, frecce):
- {{FLOW}}: `a.py:fn` → `b.py:fn` → {{ESITO}}

=== map/4-build-run-test.md ===

# 4 · Build / Run / Test

| Azione | Comando |
|---|---|
| Setup | `{{SETUP}}` |
| Run dev | `{{RUN}}` |
| Test tutti / singolo | `{{TEST_ALL}}` · `{{TEST_SINGLE}}` |
| Lint / format / types | `{{LINT}}` · `{{FORMAT}}` · `{{TYPECHECK}}` |
| Build prod | `{{BUILD}}` |
| CI | {{CI_PROVIDER}} — {{TRIGGERS}} |

=== map/5-domain-models.md ===

# 5 · Domain Models  *(solo se ORM/schema; altrimenti `n/a` in INDEX, nessun file)*

Relazioni: `{{A}} 1—N {{B}} N—1 {{C}}`

| Model | `file:riga` | Note (una riga) |
|---|---|---|
| {{MODEL}} | `{{FILE}}` | {{NOTE}} |

=== map/6-api-contracts.md ===

# 6 · API Schema / Contracts  *(solo se contratti formali; altrimenti `n/a`)*

- OpenAPI / GraphQL / proto / tipi condivisi: `{{PATH}}` — {{NOTE}}

=== map/7-lessons.md ===

# 7 · Lessons / gotcha

> Solo fatti tracciabili. `[Inferito]` se dedotti dal codice. Una riga ciascuno.

- `{{FILE}}:{{LINE}}` — {{LESSON}}

=== map/8-not-touch.md ===

# 8 · Things to NOT touch

- `{{PATH}}` — {{REASON}}

=== map/9-quick-lookup.md ===

# 9 · Quick-lookup "dove sta..."

| Cerchi | Vai a |
|---|---|
| {{COSA}} | `{{FILE}}:{{LINE}}` |
