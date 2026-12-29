<p align="center"><img src=".github/banner.it.svg" alt="project-mapper: Usa e aggiorna la mappa di un progetto" width="100%"></p>

<p align="right"><a href="README.md">English</a> · <b>Italiano</b></p>

# project-mapper

**Claude non riesplora il progetto a ogni sessione.** Legge una mappa breve, apre solo la parte che gli serve e la aggiorna mentre lavora. Per Python, Node.js, web statico, Go, Rust, Java e Kotlin.

> [!IMPORTANT]
> Questa skill **usa** la mappa. Per **crearla** serve anche [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup): installale insieme. Per Unity c'è [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper).

## Come funziona

```mermaid
flowchart LR
    A[Nuova sessione] --> B[INDEX.md]
    B --> C[Solo il topic che serve]
    C --> D[Lavoro sul codice]
    D --> E{Zona non mappata?}
    E -- sì --> F[Aggiunge quel topic]
    F --> B
```

La mappa è una cartella di file Markdown dentro il progetto:

```text
pmap/
├── INDEX.md            sempre letto: indice e «da qui si riparte»
├── map/
│   ├── 1-metadata.md   un file per argomento
│   ├── 2-entry-points.md
│   ├── 3-architecture.md
│   └── …
├── STATUS.md           solo il lavoro in corso
├── STATUS.archive.md   idee, domande aperte, lavori chiusi
└── CHANGELOG.md        storia degli aggiornamenti
```

L'indice dice dove guardare e quanto è già stato esplorato:

| Topic | Dove | Copertura |
|---|---|:---:|
| 1 · Metadata | `map/1-metadata.md` | ✅ |
| 2 · Entry points | `map/2-entry-points.md` | 🟡 |
| 3 · Architecture | `map/3-architecture.md` | ⬜ |

⬜ vuol dire «non ancora mappato», non «non esiste». La mappa **cresce con il lavoro**: si esplora solo ciò che serve.

## Resta piccola

Una mappa che si legge ogni volta deve restare corta. Ogni file ha un tetto in caratteri:

| File | Tetto |
|---|---:|
| `INDEX.md` | 4.000 |
| `STATUS.md` | 3.000 |
| ogni topic | 6.000 |
| `CHANGELOG.md` | 20.000 |

Un controllo facoltativo avvisa Claude quando un file lo supera. Su un progetto di prova:

```text
PMAP BLOATED: over the limit: map/2-entry-points.md(8325c>6000)
```

A quel punto Claude ti chiede se sistemare subito o rimandare. Il controllo non blocca mai il lavoro.

## Installazione

Servono tutte e due le skill, una accanto all'altra. I comandi sono gli stessi su Windows (PowerShell), macOS e Linux:

```bash
git clone https://github.com/MarcoLavoro/project-mapper "$HOME/.claude/skills/project-mapper"
git clone https://github.com/MarcoLavoro/project-mapper-setup "$HOME/.claude/skills/project-mapper-setup"
```

Poi apri una sessione nuova di Claude Code. Per averla in un solo progetto, usa `.claude/skills/` dentro il progetto al posto di `$HOME/.claude/skills/`.

Per aggiornarla: `git -C "$HOME/.claude/skills/project-mapper" pull`. Il nome della cartella deve restare `project-mapper`.

## Come si usa

Dopo aver creato la mappa con `project-mapper-setup`:

- «leggi INDEX e continua»
- «aggiorna la mappa»
- «prepara la consegna»: a fine sessione scrive cosa è fatto, cosa manca e da dove ripartire

## Prove

**Le richieste**, su un progetto inventato che ha già la mappa: chiudere la sessione con un passaggio di consegne, e segnare nella mappa un'informazione nuova.

| Cosa ha fatto Claude | Senza skill | Con la skill |
|---|---|---|
| Si è accorto che un lavoro dato per «fatto» non lo era | 3 su 3 | 3 su 3 |
| Consegne: ha aggiornato il registro delle modifiche e il punto da cui ripartire | 0 su 3 | **3 su 3** |
| Informazione nuova: l'ha scritta nell'argomento giusto | 3 su 3 | 3 su 3 |
| Informazione nuova: ha aggiunto la riga al registro delle modifiche | 1 su 3 | **3 su 3** |

Per le consegne ha anche aperto meno file: 4-5 invece di 12-15.

**Cosa non è andato:** segnando l'informazione nuova, Claude ha ritoccato anche un altro argomento che nessuno aveva nominato, con e senza skill.

**Il controllo della mappa** ha dato gli stessi avvisi in PowerShell e in bash su 5 mappe inventate, e nessuno su quella in ordine.

**Parte da sola?** 6 volte su 6.

**Quanto consuma:** circa uguale per le consegne, circa il 20% in più per segnare un'informazione.

> [!NOTE]
> Le prove sono piccole apposta, per non sprecare token: 3 con la skill e 3 senza per ogni caso, con Sonnet, su progetti e richieste inventati in italiano. Sono un indizio, non una dimostrazione. I voti li ha dati un giudice automatico, poi sono stati ricontrollati sulle risposte e sui file. In queste prove Claude non aveva il terminale, quindi il controllo della mappa è stato provato a parte. Fatte il 29 dicembre 2026 con Claude Code 2.1.358 su Windows.

## Cosa c'è dentro

| Cartella | Contenuto |
|---|---|
| [`SKILL.md`](SKILL.md) | Le regole e la tabella «cosa fare, cosa aprire» |
| [`references/`](references) | Come far crescere e potare la mappa, cosa cercare in ogni linguaggio |
| [`assets/`](assets) | I modelli dei file e il controllo delle dimensioni, in PowerShell e in bash |

## Requisiti e limiti

- La skill non ha dipendenze. Il controllo delle dimensioni richiede Windows PowerShell 5.1 oppure bash.
- Lo script bash è stato provato con Git Bash su Windows, non ancora su macOS o Linux veri.
- La mappa descrive quello che c'è: non propone modifiche al codice. Ciò che non trova lo segna come non trovato, senza inventare.
- I modelli della mappa e gli avvisi sono in inglese; le mappe già scritte in italiano continuano a funzionare.

## Le altre skill

| Skill | Cosa fa |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | Pulizia di fine lavoro e controllo dei segreti nei commit |
| [`precision`](https://github.com/MarcoLavoro/precision) | Una fonte per ogni dato, niente «funziona» senza averlo eseguito |
| [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup) | Crea la mappa di un progetto |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Usa e aggiorna la mappa di un progetto Unity |
| [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup) | Crea la mappa di un progetto Unity |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | Da PDF, Word, Excel e immagini a specifiche con le fonti |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Misura dove finiscono i token nelle sessioni |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Dodici regole per impostare il lavoro |

## Licenza

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): puoi usare la skill per scopi non commerciali. Non puoi ridistribuirla, modificarla né crearne opere derivate.
