# Grow and Update — growing the map one topic at a time

Opened when the task touches a ⬜/🟡 topic, on a `PMAP COVERAGE` warning, at the end of a task with auto-update, or when the architecture changed. The Rules in SKILL.md apply.

## Why the `PMAP COVERAGE` warning exists

Measured on 14 projects: in Progressive mode the map grew almost only in lessons and quick-lookup (in one project 86% of the characters added in three weeks), while architecture and entry points stayed 🟡 from the day of the seed. At the end of a task "what I learned" was noted down as a lesson and the structural topic was never touched. The hook now brings it up when you write STATUS, CHANGELOG, lessons or quick-lookup: that is when the code is still in context.

## When to Grow

| Moment | What you do |
|---|---|
| During the task you need a ⬜/🟡 topic | Explore that topic **now** (steps below): you need it to work |
| End of task, or `PMAP COVERAGE` | For each topic listed ask yourself: "in this task, did I read or change code belonging to it?" **Yes** → write what you already have in context. **No** → ignore |

At the end of a task you do not explore on purpose: you pour in what has already been read. It costs a few lines of writing, not another pass over the code.

During a handoff (context running out, end-of-session delivery) no Grow and no writing into the topics, not even on `PMAP COVERAGE`: the topics touched are noted in `STATUS.archive.md` §Grow and the next session pours them in.

## The steps

1. **That topic only.** Protocol phase to follow (open only that section of `discovery-protocol-generic.md`: `Grep "^## Phase N"` → `Read` with offset):

   | Topic | Phase | Topic | Phase |
   |---|---|---|---|
   | 1 Metadata | Phase 1 | 5 Domain models | 3.4 |
   | 2 Entry points | Phase 2 | 6 API contracts | 2.2 |
   | 3 Architecture | Phase 3 (3.1-3.3) | 7 Lessons · 8 NOT touch | Phase 5 |
   | 4 Build/Run/Test | Phase 4 | 9 Quick-lookup | none: pointers |

   Framework patterns → the reference for the project's language, only the framework's section.
2. **Write** into `map/N-topic.md` (create it if missing), in entry style. Over ~6000 chars → sub-topic.
3. **Close the file with the leftover line**: `To explore: 3.3 auth, cache · 3.4 models`. It tells the next session where to pick up. Phase completed → remove the line.
4. **INDEX**: marker and **today's date** on the topic's row; a routing row for every new file. The date is updated at every write into the topic, even if the marker stays the same.
5. **CHANGELOG**: one row, `date — topic — what changed in the map — task`. The detail (attempts, outcomes) lives in STATUS, not here. Big decision → `pmap/decisions/NN.md` + a row with the link.
6. **STATUS** (current task only) and "START HERE" in INDEX. Areas left to explore → `STATUS.archive.md` §Grow.

Do not explore areas the task does not touch. ✅ topic → read it, do not explore it again.

## The markers

This table is the single source of the criteria: templates, discovery protocol and setup all point here.

| Marker | Means | Verifiable condition |
|---|---|---|
| ⬜ | Never explored | The `map/` file does not exist (no placeholder files) |
| 🟡 | Partial | The file exists and has the `To explore:` line (`Da esplorare:` in Italian maps) |
| ✅ | Phase carried out in full at the depth set in INDEX | No `To explore:` line |

🟡→✅ is earned by completing the phase, not because the file is long. Lessons, NOT touch and quick-lookup grow by accumulation: they stay 🟡 with the date, without the leftover line, and the hook does not count them. A 🟡 without the leftover line (maps born before this rule) → add it at the first Grow.

## What goes where

| You understood… | Topic |
|---|---|
| Where execution starts, which commands/routes/workers exist | 2 Entry points |
| How the layers are built, who calls whom, a critical system (auth, DB, cache, queues) | 3 Architecture |
| How to start, test, build; timings and expected failures | 4 Build/Run/Test |
| Entities, tables, relations | 5 Domain models |
| Shape of a payload, contract of an endpoint | 6 API contracts |
| A mistake already paid for, with its cause | 7 Lessons |
| "X is in `file:line`", with no explanation | 9 Quick-lookup |

If a lessons entry describes how a system works, it is in the wrong place: move it to topic 3 and leave only the trap in lessons.

## Targeted update

A change that a ✅ topic does not reflect: new endpoint or route → topic 2 · new service or critical system → topic 3 · new model, schema or dependency → topic 5 or 1 · refactor → the topic touched. Update **only that file**, plus a row in CHANGELOG and the date in INDEX. Do not regenerate the map. An entry written as a paragraph that you touch → rewrite it in entry style.

## Auto-update at end of task

`Auto-update: at end of task` in INDEX → once the work is complete do Grow/Update as above and update STATUS + "START HERE" **without asking for confirmation**: the next session restarts with "read INDEX and continue". With `manual` or `on commit`: only on request, on detected drift or on `PMAP COVERAGE`.
