# Template STATUS — due file

> `STATUS.md` = **solo il task corrente** (tetto ~3000 c). Tutto il resto → `STATUS.archive.md` (mai letto intero: `Grep` o `Read` della sola sezione).
> Stile voce: una riga per voce, `file:riga` dove serve, niente paragrafi. Separato dall'architettura (`map/`): cambia a velocità diversa.

=== STATUS.md ===

# STATUS — task corrente

> Updated: {{DATE}} · Resto (backlog, idee, chiusi) → `STATUS.archive.md`

## Task corrente

- **Task**: {{TASK_DESCRIPTION}}
- **Spec/fonte**: {{FONTE}}  (issue, doc — o "confermato a voce il {{DATA}}")
- **Stato**: ⬜ / 🟡 in corso / ✅ fatto, da testare
- **File toccati**: `{{FILE}}`
- **Prossimo passo**: {{NEXT}}

## Trappole — non ripetere

> Solo se un approccio è fallito. Ometti se vuota.

- ⛔ {{TENTATIVO_FALLITO}} → ✅ {{VIA_GIUSTA}}

## Bloccanti

- {{BLOCCANTE}}

=== STATUS.archive.md ===

# STATUS — archivio

> Mai letto intero. Voci nuove in testa alla sezione (newest-first), una riga ciascuna.

## Backlog

- {{TASK}} — {{FONTE}} — {{NOTE}}

## Domande aperte

> Se una domanda blocca il task corrente, va in `STATUS.md` §Bloccanti, non qui.

- {{DOMANDA}}

## Idee (non pianificate)

- {{IDEA}} — {{FATTIBILITÀ_UNA_RIGA}}

## Aree mappa da approfondire (Grow)

- topic {{N}} ⬜/🟡 — espandere quando un task tocca {{AREA}}

## Chiusi

- {{DATA}} — {{TASK}} — ✅ verificato — CHANGELOG {{KEYWORD}}
