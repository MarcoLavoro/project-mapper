# PROJECT INDEX

> Unico file **always-on** di project-mapper: letto ogni sessione → magro (~3000 c, tetto 4000).
> Architettura → un file per topic in `map/` (Read solo quelli che il task tocca). Task corrente → `STATUS.md`. Backlog/idee/chiusi → `STATUS.archive.md` (solo `Grep`). Storia → `CHANGELOG.md` (solo `Grep`).

Location: {{LOCATION}} · Project type: {{PROJECT_TYPE}} · Depth: {{DEPTH}} · Mode: {{MODE}} · Auto-update: {{AUTO_UPDATE}}
Project: {{PROJECT_NAME}} · Updated: {{DATE}}

## 📍 DA QUI

> 1-2 righe: cosa si sta facendo ADESSO + prossimo passo. Dettaglio → `STATUS.md`.

{{TASK_CORRENTE_BREVE}}

## Routing — "per X → leggi"

> Copertura: ⬜ non esplorato · 🟡 parziale · ✅ esplorato. **⬜ ≠ "non esiste"**: non ancora mappato → espandi (Grow).
> Ogni file di `map/` ha una riga qui. Sotto-topic (`map/N.M-….md`) = una riga ciascuno.

| Topic | Dove | Cop. |
|---|---|---|
| 1 · Metadata (linguaggio, framework, package manager, deps critiche) | map/1-metadata.md | {{C1}} |
| 2 · Entry points (main, API surface, CLI, worker) | map/2-entry-points.md | {{C2}} |
| 3 · Architecture (folder, pattern, critical systems, domain flow) | map/3-architecture.md | {{C3}} |
| 4 · Build / Run / Test (comandi giornalieri) | map/4-build-run-test.md | {{C4}} |
| 5 · Domain Models (entità + relazioni) — *solo backend/ORM* | map/5-domain-models.md | {{C5}} |
| 6 · API Schema / Contracts (OpenAPI, GraphQL, proto) — *solo web* | map/6-api-contracts.md | {{C6}} |
| 7 · Lessons / gotcha | map/7-lessons.md | {{C7}} |
| 8 · Things to NOT touch | map/8-not-touch.md | {{C8}} |
| 9 · Quick-lookup "dove sta..." | map/9-quick-lookup.md | {{C9}} |

> Topic 5 e 6 condizionali: se non applicabili marcali `n/a` (nessun file). Topic ⬜ = file non ancora creato.

*Generato da project-mapper-setup. Per riconfigurare/spostare: "riconfigura project-mapper".*
