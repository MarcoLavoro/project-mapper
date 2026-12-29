# Workflow rules — project

> Regole di **come lavorare** (non di cosa documentare). Vanno nel `CLAUDE.md` del progetto target, NON nella skill di mapping.
> Copia il blocco sotto nel tuo `CLAUDE.md`, o chiedi a `project-mapper-setup` di appenderlo (lo fa solo su richiesta). Se il `CLAUDE.md` ha già un gate anti-correzione o uno stop-to-test, non duplicarli: tieni solo le sezioni che mancano.
> Solo le soglie della mappa hanno un controllo deterministico nell'hook (`housekeeping-check.ps1`). Per le regole qui sotto il controllo vero è la toolchain del progetto (test, linter, healthcheck): la prosa serve a far **leggere** quei segnali, non a sostituirli.

---

## Preflight prima di ogni test

Prima di dare per buono un risultato, verifica di aver misurato la cosa giusta:

- **Codice giusto** — quello che gira è la copia che hai modificato (nessun build stale, nessun container/venv/`node_modules` vecchio, nessun processo avviato prima dell'edit).
- **Ambiente giusto** — le variabili, il DB, il profilo di config sono quelli attesi, non quelli di un'altra sessione.
- **Comando giusto** — lo stesso entry point documentato nel topic 4 Build/Run/Test della mappa.

Se uno dei tre non torna, il comportamento osservato **non è** una prova sul codice: si sistema l'ambiente, non il codice.

## Osserva prima di modificare

Difetto visibile solo a runtime → il **primo** intervento è una fotografia dello stato (log, valori effettivi, payload, query eseguite, stack), a **zero modifiche**. Nessun parametro si cambia al primo giro.

Toccare prima di osservare trasforma una diagnosi in una serie di tentativi, e ogni tentativo costa un giro completo di build+test.

## Fonti

- **Log**: il file/stream autorevole del progetto, filtrato e letto **dalla coda**. Un output vuoto non significa "nessun errore": può voler dire che stai guardando la fonte sbagliata.
- **CHANGELOG** della mappa: mai `Read`, solo `Grep` sulla voce.
- **Mappa**: `pmap/INDEX.md` per orientarsi, non la cartella intera. Sui file già mappati, letture mirate, una volta sola.

## Gate anti-correzione

Prima di **costruire** qualcosa (modulo, endpoint, servizio, migration, file, abstraction, dipendenza) che **non è presente** in una spec, documentazione o richiesta esplicita dell'utente:

- **Fermati e conferma con l'utente.** Descrivi cosa stai per creare e perché.
- Non inventare struttura "di iniziativa" (es. nuovo layer, servizio duplicato, tabella extra) per poi doverla annullare.
- Se la spec è ambigua, chiedi quale interpretazione vale — non sceglierne una a caso e procedere.
- Eccezione: micro-modifiche ovvie e reversibili dentro a un task già concordato.

Principio: **spec-grounded defaults**. Il default è ciò che la documentazione dice, non ciò che sembra comodo.

## Stop-to-test

Quando un pezzo di lavoro diventa **testabile dall'utente** (una feature gira, un endpoint risponde, un comando completa, un flusso è end-to-end):

- **Fermati e fai provare l'utente** prima di andare avanti.
- Non accumulare più feature non testate in fila: ogni blocco testabile → stop → feedback → prosegui.
- Riporta cosa testare e come (comando, endpoint + payload, input attesi, output atteso).

Principio: il feedback umano precoce costa meno della correzione di rotta tardiva.

---

*Separate dal mapping di proposito: l'architettura (mappa) è stabile, il workflow è trasversale a ogni task.*
