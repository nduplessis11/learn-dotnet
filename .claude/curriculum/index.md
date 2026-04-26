# Curriculum index

Each phase is one file. Load only the phase(s) you need — never the whole curriculum.

| Phase | File | Trigger |
|-------|------|---------|
| 0 | [phase-0-hello.md](phase-0-hello.md) | empty folder |
| 1 | [phase-1-persistence.md](phase-1-persistence.md) | want real data |
| 2 | [phase-2-feature-folders.md](phase-2-feature-folders.md) | second feature clutters Program.cs |
| 3 | [phase-3-endpoint-scanner.md](phase-3-endpoint-scanner.md) | third explicit `Map(app)` call hurts |
| 4 | [phase-4-result-pattern.md](phase-4-result-pattern.md) | first write endpoint with validation |
| 5 | [phase-5-not-found.md](phase-5-not-found.md) | `GET /{id}` 500s on missing |
| 6 | [phase-6-repository-port.md](phase-6-repository-port.md) | first handler test, DbContext friction |
| 7 | [phase-7-unit-of-work.md](phase-7-unit-of-work.md) | multi-aggregate atomic write |
| 8 | [phase-8-acl.md](phase-8-acl.md) | external system call needed |
| 9 | [phase-9-polish.md](phase-9-polish.md) | per-trigger, ongoing |

## How to load

- Commands/agents read `.claude/state.yml`, get `current_phase`, then read `phase-{N}-*.md` only.
- For `/advance`, also read `phase-{N+1}-*.md` to check the trigger.
- Never embed phase content into commands; reference the file instead.

Every phase file has the same shape: **Trigger / Goal / Build / Introduce / Defer / Exit**. The Defer list is as load-bearing as the Build list.
