<p align="center"><img src=".github/banner.svg" alt="project-mapper: Uses and updates the map of a project" width="100%"></p>

<p align="right"><b>English</b> · <a href="README.it.md">Italiano</a></p>

# project-mapper

**Claude doesn't re-explore your project every session.** It reads a short map, opens only the part it needs and updates it while it works. For Python, Node.js, static web, Go, Rust, Java and Kotlin.

> [!IMPORTANT]
> This skill **uses** the map. To **create** it you also need [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup): install them together. For Unity there is [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper).

## How it works

```mermaid
flowchart LR
    A[New session] --> B[INDEX.md]
    B --> C[Only the topic it needs]
    C --> D[Work on the code]
    D --> E{Unmapped area?}
    E -- yes --> F[Adds that topic]
    F --> B
```

The map is a folder of Markdown files inside the project:

```text
pmap/
├── INDEX.md            always read: index and "start here"
├── map/
│   ├── 1-metadata.md   one file per topic
│   ├── 2-entry-points.md
│   ├── 3-architecture.md
│   └── …
├── STATUS.md           only the work in progress
├── STATUS.archive.md   ideas, open questions, finished work
└── CHANGELOG.md        history of the updates
```

The index says where to look and how much has been explored:

| Topic | Where | Coverage |
|---|---|:---:|
| 1 · Metadata | `map/1-metadata.md` | ✅ |
| 2 · Entry points | `map/2-entry-points.md` | 🟡 |
| 3 · Architecture | `map/3-architecture.md` | ⬜ |

⬜ means "not mapped yet", not "doesn't exist". The map **grows with the work**: only what's needed gets explored.

## It stays small

A map that is read every time has to stay short. Each file has a limit, in characters:

| File | Limit |
|---|---:|
| `INDEX.md` | 4,000 |
| `STATUS.md` | 3,000 |
| each topic | 6,000 |
| `CHANGELOG.md` | 20,000 |

An optional check warns Claude when a file goes over. On a test project:

```text
PMAP BLOATED: over the limit: map/2-entry-points.md(8325c>6000)
```

Claude then asks whether to tidy up now or later. The check never blocks your work.

## Installation

You need both skills, side by side. The commands are the same on Windows (PowerShell), macOS and Linux:

```bash
git clone https://github.com/MarcoLavoro/project-mapper "$HOME/.claude/skills/project-mapper"
git clone https://github.com/MarcoLavoro/project-mapper-setup "$HOME/.claude/skills/project-mapper-setup"
```

Then open a new Claude Code session. To have it in one project only, use `.claude/skills/` inside the project instead of `$HOME/.claude/skills/`.

To update it: `git -C "$HOME/.claude/skills/project-mapper" pull`. The folder must keep the name `project-mapper`.

> [!NOTE]
> The skill's instructions are in English; Claude answers in the language you write in. The phrases below have not been tested one by one: the tests used other requests, in Italian ([see the results](#tests)).

## How to use it

Once `project-mapper-setup` has created the map:

- "read INDEX and continue"
- "update the map"
- "prepare the handoff": at the end of a session it writes what's done, what's missing and where to pick up

## Tests

**The requests**, on a made-up project that already has a map: close the session with a handoff, and record new information in the map.

| What Claude did | Without the skill | With the skill |
|---|---|---|
| Noticed that a task the user called "done" wasn't | 3 out of 3 | 3 out of 3 |
| Handoff: updated the change log and the "start from here" pointer | 0 out of 3 | **3 out of 3** |
| New information: wrote it in the right topic | 3 out of 3 | 3 out of 3 |
| New information: added the row to the change log | 1 out of 3 | **3 out of 3** |

For the handoff it also opened fewer files: 4–5 instead of 12–15.

**What went wrong:** when recording new information, Claude also touched another topic nobody had asked about, with and without the skill.

**The map check** gave the same warnings in PowerShell and bash on 5 made-up maps, and none on the tidy one.

**Does it start by itself?** 6 times out of 6.

**What it costs:** about the same for the handoff, about 20% more for recording information.

> [!NOTE]
> These tests are small on purpose, so as not to burn tokens: 3 runs with the skill and 3 without for each case, with Sonnet, on made-up projects and requests in Italian. They are a hint, not proof. The scores came from an automatic judge and were then checked against the answers and the files. Claude had no terminal in these runs, so the map check was tested separately. Run on 29 December 2026 with Claude Code 2.1.358 on Windows.

## What's inside

| Folder | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | The rules and the "what to do, what to open" table |
| [`references/`](references) | How to grow and prune the map, what to look for in each language |
| [`assets/`](assets) | File templates and the size check, in PowerShell and bash |

## Requirements and limits

- The skill has no dependencies. The size check needs Windows PowerShell 5.1 or bash.
- The bash script was tested with Git Bash on Windows, not yet on real macOS or Linux.
- Maps written in Italian by earlier versions keep working: they are not translated.
- The map describes what is there: it doesn't propose code changes. What it can't find is marked as "Not found".

## The other skills

| Skill | What it does |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | End-of-task cleanup and a secret check on commits |
| [`precision`](https://github.com/MarcoLavoro/precision) | A source for every fact, no "it works" without running it |
| [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup) | Creates the map of a project |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Uses and updates the map of a Unity project |
| [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup) | Creates the map of a Unity project |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | From PDF, Word, Excel and images to specs with their sources |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Measures where the tokens go in your sessions |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Twelve rules for setting up your work |

## License

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): you may use the skill for noncommercial purposes. You may not redistribute it, modify it or create derivative works.
