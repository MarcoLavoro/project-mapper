---
name: project-mapper
description: >-
  Usa e mantiene la mappa architetturale `pmap/` di un progetto software non-Unity (Python, Node.js, web statico, Go, Rust, Java/Kotlin): INDEX always-on + un file per topic in map/ + STATUS + CHANGELOG. Usala a mappa esistente, per CONSULTARLA o AGGIORNARLA: il task tocca un topic non esplorato (Grow), l'architettura è cambiata (nuovo endpoint, servizio, modello, refactor), a fine task con auto-update attivo, all'handoff di fine sessione, o su avviso degli hook «PMAP COPERTURA» / «PMAP GONFIO» / «PMAP SFORATO». Trigger: «leggi INDEX e continua», «aggiorna la mappa». Mappa assente, da riconfigurare o da migrare → `project-mapper-setup`. Progetto Unity → `unity-project-mapper`.
compatibility: Funziona da sola con gli strumenti di lettura e modifica file. Gli hook di guardia sono opzionali e richiedono Windows PowerShell 5.1 oppure bash (macOS, Linux, Git Bash).
---

# Project Mapper (Polyglot) — uso e manutenzione

Mappa `pmap/` già esistente: consultarla e tenerla al passo. **Questo file è un indice**: le Regole valgono sempre, il resto si apre solo per la situazione in corso (tabella «Cosa fare»).

## I file di `pmap/`

| File | Contenuto | Lettura |
|---|---|---|
| `INDEX.md` | Frontmatter + routing con copertura + "DA QUI" | **Ogni sessione** |
| `map/N-topic.md` | **Un file per topic** | Solo i topic che il task tocca |
| `STATUS.md` | **Solo task corrente**: prossimo passo, trappole, bloccanti | Solo se riprendi un task |
| `STATUS.archive.md` | Backlog, domande aperte, idee, aree Grow, task chiusi | Mai intero (`Grep`) |
| `CHANGELOG.md` | Storia degli update (+ `CHANGELOG.archive.md`) | Mai intero (append in testa + `Grep`) |

## Regole sempre valide

Valgono a ogni scrittura in `pmap/`, anche sotto soglia: la mappa si paga a ogni sessione, quindi si tiene magra mentre la si scrive.

1. **Un topic = un file** in `map/N-topic.md`, dalla prima scrittura. Oltre soglia → sotto-topic `map/N.M-sottotopic.md`, con la sua riga in INDEX.
2. **Soglie in caratteri, mai in righe**: INDEX ~4000 · STATUS ~3000 · topic ~6000 · CHANGELOG ~20000. Fanno fede i valori in `assets/housekeeping-check.ps1`, che è anche ciò che li controlla.
3. **Voci asciutte**: `file:riga` (o `file::Simbolo` se la riga cambia spesso) + **una riga** di sintesi ≤ ~120 c. Tabelle e bullet. Riga oltre ~300 c = paragrafo → riscrivila.
4. **STATUS = solo il task corrente.** Tutto il resto → `STATUS.archive.md`.
5. **Indicizzato**: ogni file di `map/` ha una riga nel routing di INDEX. Nessun file orfano.
6. **Niente duplicati**: un'informazione vive in un posto solo; altrove un puntatore.
7. **Una scrittura è finita solo se il file è sotto soglia.** Chi scrive pota, subito e solo quel file. In `pmap/` usa `Edit`/`Write`, non la shell: l'hook vede solo quelli.
8. **Ogni cosa nel suo topic.** Ciò che capisci del codice (entry point, flusso, sistema, modello, comando) va nel topic strutturale di competenza. Lessons e quick-lookup tengono solo trappole già pagate e puntatori «dove sta»: altrimenti l'architettura resta 🟡.

La mappa descrive ciò che c'è: niente proposte di refactoring, e ciò che non trovi è «Non rilevato — chiedi al team», mai inventato.

## Cosa fare → cosa aprire

| Situazione | Azione | Apri |
|---|---|---|
| Orientarsi, riprendere un task | §Consultare | — |
| Il task tocca un topic ⬜/🟡 · `PMAP COPERTURA` · fine task con `Auto-update: a fine task` | Grow su quel solo topic, senza chiedere | `references/grow.md` |
| Architettura cambiata, topic ✅ non più allineato | Update mirato del solo file toccato | `references/grow.md` §Update |
| `PMAP SFORATO` (dopo una scrittura) | Pota subito quel file, senza chiedere | `references/housekeeping-protocol.md` §Alla scrittura + la sezione del file |
| `PMAP GONFIO` (all'avvio) | **Chiedi**: «housekeeping ora, o procedo col task e rimando?» Se rimanda: non riproporlo | Su sì: `references/housekeeping-protocol.md` |
| `PMAP INDICE` (all'avvio) | Aggiungi la riga di routing alla prima scrittura (Regola 5) | — |
| Contesto in esaurimento · handoff richiesto | §Handoff | — |
| `pmap/MAP.md` o `STATUS-NOW/REF.md` | Layout precedente, valido: leggi MAP per sezione; si spezza al primo housekeeping | `references/housekeeping-protocol.md` §D |
| Mappa assente · `PMAP VECCHIO` · `PROJECT_MAP.md` · riconfigurare · rifare tutto | Non qui | skill `project-mapper-setup` |
| Marker Unity (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) | Non qui | skill `unity-project-mapper` |

Di una reference lunga apri **solo la sezione** che serve (`Grep` sull'heading → `Read` con offset).

## Consultare

1. Leggi `pmap/INDEX.md` intero, prima di qualsiasi file di codice. Se esiste sia in root sia in `.claude/`, vale la più recente: segnala il doppione.
2. Apri **solo** i `map/N-topic.md` che il task tocca. In dubbio un topic in più, non tutti.
3. `STATUS.md` solo se riprendi un task. `STATUS.archive.md` e `CHANGELOG.md`: solo `Grep`.
4. ⬜ o 🟡 = **non ancora mappato**, non "non esiste": se serve → Grow.

Apri il codice quando devi modificarlo, non per orientarti: per quello c'è la mappa.

## Handoff di fine sessione

Contesto in esaurimento o consegna chiesta dall'utente: non esplorare, non fare Grow, niente shell. La mod `context-guard`, se installata, lo fa scattare da sola e lo impone (scritture solo in `pmap/` o su `HANDOFF.md` nella radice; `Grep` solo con `path` esplicito). Scrivi solo la consegna, in quest'ordine:

1. `STATUS.md` — task corrente, fatto, da fare, file toccati, e la **richiesta dell'utente rimasta in sospeso** con le sue parole.
2. `INDEX.md` › "DA QUI" — una o due righe + il prossimo passo.
3. `CHANGELOG.md` — una riga.

Vale la Regola 7. `PMAP COPERTURA` in handoff: non scrivere nei topic, quelli da esplorare vanno in `STATUS.archive.md` §Grow. Mappa assente → la consegna va in `HANDOFF.md` nella radice.

## Reference e asset

- `references/grow.md` — Grow, Update mirato, auto-update, criterio dei marcatori (unica fonte)
- `references/housekeeping-protocol.md` — potatura alla scrittura e housekeeping completo (§A–§E, una per file)
- `references/discovery-protocol-generic.md` — fasi 0-6 dell'esplorazione; in Grow se ne legge una
- `references/python-patterns.md` · `node-patterns.md` · `web-static-patterns.md` · `backend-other-patterns.md` — pattern per linguaggio: solo quello del progetto
- `references/hook-setup.md` — installazione e portabilità degli hook (serve al setup)
- `assets/housekeeping-check.ps1` — l'hook che emette gli avvisi `PMAP …` (identico in `unity-project-mapper`) · `pmap-guard-hook.json` — blocco per `settings.local.json`
- `assets/housekeeping-check.sh` — lo stesso hook in bash, per macOS e Linux
- `assets/index_template.md` · `topic_template.md` · `project_status_template.md` · `changelog_template.md` · `claude-rule-mappa.md` · `workflow-rules.md` — template usati dal setup
