# Grow e Update — far crescere la mappa un topic alla volta

Si apre quando il task tocca un topic ⬜/🟡, all'avviso `PMAP COPERTURA`, a fine task con auto-update, o quando l'architettura è cambiata. Valgono le Regole di SKILL.md.

## Perché esiste l'avviso `PMAP COPERTURA`

Misurato su 14 progetti: in Progressive la mappa cresceva quasi solo in lessons e quick-lookup (in un progetto l'86% dei caratteri aggiunti in tre settimane), mentre architettura ed entry point restavano 🟡 dal giorno del seed. A fine task si annotava «cosa ho imparato» come lesson e il topic strutturale non veniva toccato. L'hook ora lo ricorda quando scrivi STATUS, CHANGELOG, lessons o quick-lookup: è il momento in cui il codice è ancora in contesto.

## Quando si fa Grow

| Momento | Cosa fai |
|---|---|
| Durante il task, ti serve un topic ⬜/🟡 | Esplora **adesso** quel topic (passi sotto): ti serve per lavorare |
| Fine task, o `PMAP COPERTURA` | Per ogni topic elencato chiediti: «in questo task ho letto o modificato codice suo?» **Sì** → scrivi ciò che hai già in contesto. **No** → ignora |

A fine task non si esplora apposta: si riversa quello che è già stato letto. Costa poche righe di scrittura, non una nuova lettura del codice.

In handoff (contesto in esaurimento, consegna di fine sessione) non si fa Grow e non si scrive nei topic, nemmeno su `PMAP COPERTURA`: i topic toccati si annotano in `STATUS.archive.md` §Grow e li riversa la sessione dopo.

## I passi

1. **Solo quel topic.** Fase del protocollo da seguire (apri solo quella sezione di `discovery-protocol-generic.md`: `Grep "^## Phase N"` → `Read` con offset):

   | Topic | Fase | Topic | Fase |
   |---|---|---|---|
   | 1 Metadata | Phase 1 | 5 Domain models | 3.4 |
   | 2 Entry points | Phase 2 | 6 API contracts | 2.2 |
   | 3 Architecture | Phase 3 (3.1-3.3) | 7 Lessons · 8 NOT touch | Phase 5 |
   | 4 Build/Run/Test | Phase 4 | 9 Quick-lookup | nessuna: puntatori |

   Pattern del framework → la reference del linguaggio del progetto, solo la sezione del framework.
2. **Scrivi** in `map/N-topic.md` (crealo se manca), stile voce. Oltre ~6000 c → sotto-topic.
3. **Chiudi il file con la riga del residuo**: `Da esplorare: 3.3 auth, cache · 3.4 modelli`. È ciò che dice alla sessione dopo da dove riprendere. Fase completata → togli la riga.
4. **INDEX**: marcatore e **data di oggi** sulla riga del topic; riga di routing per ogni file nuovo. La data si aggiorna a ogni scrittura nel topic, anche se il marcatore resta uguale.
5. **CHANGELOG**: una riga, `data — topic — cosa è cambiato nella mappa — task`. Il dettaglio (tentativi, esiti) sta in STATUS, non qui. Decisione grossa → `pmap/decisions/NN.md` + riga col link.
6. **STATUS** (solo task corrente) e "DA QUI" in INDEX. Aree rimaste da esplorare → `STATUS.archive.md` §Grow.

Non esplorare aree che il task non tocca. Topic ✅ → leggilo, non ri-esplorarlo.

## I marcatori

Questa tabella è l'unica fonte del criterio: template, protocollo di discovery e setup rimandano qui.

| Marcatore | Significa | Condizione verificabile |
|---|---|---|
| ⬜ | Mai esplorato | Il file `map/` non esiste (niente file-segnaposto) |
| 🟡 | Parziale | Il file esiste e ha la riga `Da esplorare:` |
| ✅ | Fase eseguita per intero alla depth di INDEX | Nessuna riga `Da esplorare:` |

🟡→✅ si guadagna completando la fase, non perché il file è lungo. Lessons, NOT touch e quick-lookup crescono per accumulo: restano 🟡 con la data, senza riga del residuo, e l'hook non li conta. Un 🟡 senza riga del residuo (mappe nate prima di questa regola) → aggiungila al primo Grow.

## Cosa va dove

| Hai capito… | Topic |
|---|---|
| Da dove parte l'esecuzione, quali comandi/route/worker esistono | 2 Entry points |
| Come sono fatti i layer, chi chiama chi, un sistema critico (auth, DB, cache, code) | 3 Architecture |
| Come si avvia, testa, builda; tempi e rossi attesi | 4 Build/Run/Test |
| Entità, tabelle, relazioni | 5 Domain models |
| Forma di un payload, contratto di un endpoint | 6 API contracts |
| Un errore già pagato, con la sua causa | 7 Lessons |
| «X sta in `file:riga`», senza spiegazione | 9 Quick-lookup |

Se una voce di lessons descrive come funziona un sistema, è nel posto sbagliato: spostala nel topic 3 e lascia in lessons solo la trappola.

## Update mirato

Cambiamento che un topic ✅ non riflette: nuovo endpoint o route → topic 2 · nuovo servizio o sistema critico → topic 3 · nuovo modello, schema o dipendenza → topic 5 o 1 · refactor → il topic toccato. Aggiorna **solo quel file**, più una riga in CHANGELOG e la data in INDEX. Non rigenerare la mappa. Una voce scritta a paragrafo che tocchi → riscrivila nello stile voce.

## Auto-update a fine task

`Auto-update: a fine task` in INDEX → a lavoro completato fai Grow/Update come sopra e aggiorna STATUS + "DA QUI" **senza chiedere conferma**: la sessione dopo riparte con «leggi INDEX e continua». Con `manuale` o `on commit`: solo su richiesta, su drift rilevato o su `PMAP COPERTURA`.
