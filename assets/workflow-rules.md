# Workflow rules — project

> Rules on **how to work** (not on what to document). They go in the `CLAUDE.md` of the target project, NOT in the mapping skill.
> Copy the block below into your `CLAUDE.md`, or ask `project-mapper-setup` to append it (it does so only on request), translated if that file is in another language. If the `CLAUDE.md` already has an anti-correction gate or a stop-to-test, do not duplicate them: keep only the sections that are missing.
> Only the map limits have a deterministic check in the hook (`housekeeping-check.ps1`). For the rules below the real check is the project's toolchain (tests, linter, healthcheck): the prose is there to get those signals **read**, not to replace them.

---

## Preflight before every test

Before accepting a result, check that you measured the right thing:

- **Right code** — what is running is the copy you changed (no stale build, no old container/venv/`node_modules`, no process started before the edit).
- **Right environment** — variables, DB and config profile are the expected ones, not those of another session.
- **Right command** — the same entry point documented in topic 4 Build/Run/Test of the map.

If one of the three does not add up, the behaviour you saw is **not** evidence about the code: fix the environment, not the code.

## Observe before changing

Defect visible only at runtime → the **first** move is a snapshot of the state (logs, actual values, payloads, executed queries, stack), with **zero changes**. No parameter is changed on the first round.

Touching before observing turns a diagnosis into a series of attempts, and every attempt costs a full build+test round.

## Sources

- **Logs**: the project's authoritative file/stream, filtered and read **from the tail**. Empty output does not mean "no errors": you may be looking at the wrong source.
- **CHANGELOG** of the map: never `Read`, only `Grep` for the entry.
- **Map**: `pmap/INDEX.md` to get oriented, not the whole folder. On files already mapped, targeted reads, once only.

## Anti-correction gate

Before **building** something (module, endpoint, service, migration, file, abstraction, dependency) that is **not in** a spec, the documentation or an explicit request from the user:

- **Stop and confirm with the user.** Describe what you are about to create and why.
- Do not make up structure "on your own initiative" (e.g. a new layer, a duplicate service, an extra table) only to have to undo it.
- If the spec is ambiguous, ask which reading holds — do not pick one at random and go on.
- Exception: obvious, reversible micro-changes inside a task already agreed.

Principle: **spec-grounded defaults**. The default is what the documentation says, not what looks convenient.

## Stop-to-test

When a piece of work becomes **testable by the user** (a feature runs, an endpoint answers, a command completes, a flow is end-to-end):

- **Stop and let the user try it** before going on.
- Do not pile up untested features: each testable block → stop → feedback → continue.
- Say what to test and how (command, endpoint + payload, expected inputs, expected output).

Principle: early human feedback costs less than a late change of course.

---

*Kept apart from the mapping on purpose: the architecture (map) is stable, the workflow cuts across every task.*
