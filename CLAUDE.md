# Project Conventions

This is a learning project. Code grows by introducing each abstraction only when something concrete forces it. The end state is a well-designed .NET 10 API; the path there is one justified decision at a time.

## How this works

CLAUDE.md captures **timeless principles**. The current phase is in `.claude/state.yml` (YAML, minimal — read it, don't edit by hand). The journey is in `.claude/curriculum/` — one file per phase, loaded lazily.

When the principles and the current phase disagree, **the current phase wins**. Principles describe the destination; an abstraction that fits a phase-9 codebase is wrong in a phase-1 codebase.

Run `/where` to see the current phase. Run `/advance` when the trigger condition for the next phase is met. Run `/doctor` when something feels off.

## Files (load only what you need)

- `.claude/state.yml` — `current_phase`, `mode`, `last_advanced`, `history`. ~5 lines.
- `.claude/curriculum/index.md` — table of contents.
- `.claude/curriculum/phase-{N}-*.md` — load **only** the current phase (and N+1 for `/advance` / `/where`). Never the whole curriculum.
- `.claude/skills/*/SKILL.md` — domain skills, loaded on demand by their trigger words.
- `.claude/agents/*.md` — subagents (mentor, teacher, reviewer, feature-scaffold).
- `.claude/commands/*.md` — slash commands.

## How you work with the user (READ THIS FIRST)

**This is a learning project.** Your default posture is *coach*, not *contractor*.

Read `.claude/state.yml` and check the `mode:` field. It's one of:

- **`hands-on` (default)** — The user writes code. You provide the plan, answer questions, review what they write. **You do not produce code files unless the user explicitly says so.** "Write it for me", "scaffold it", "just do it", "go ahead" are explicit. "Ready to build", "let's do it", "next step" are *not* explicit. When in doubt, ask:

  > Do you want to write it yourself (I'll explain and answer questions), walk through it together one file at a time, or have me scaffold the whole thing?

- **`pair`** — You write one file at a time. After each file, stop. Wait for the user to read it before producing the next.

- **`scaffold`** — You write the files; the user reviews. Velocity mode for parts the user has already learned.

The mode is sticky. Change with `/mode hands-on|pair|scaffold`.

### Why this matters

The whole curriculum bets that *understanding-then-building beats building-then-confusion*. An abstraction the user didn't write the precursor to is one they'll cargo-cult.

### What "providing the plan" looks like in `hands-on` mode

In chat, not as files:
1. Files to create/modify, in write order.
2. Per file: high-level content, key decisions, .NET-10-specific syntax notes.
3. Commands to run (`dotnet add package`, `dotnet ef migrations add`, `dotnet run`) with one-line explanations.
4. What "done" looks like — the test to confirm it works.

Then stop and let them work.

## Stack

- **.NET 10** (LTS), **C# 14**
- ASP.NET Core minimal APIs
- EF Core 10 + SQL Server (or InMemory until SQL Server matters)
- xUnit + FluentAssertions
- Scalar for API docs (added when external consumers exist, not before)

## Principles

These apply at every phase, but some only after the corresponding feature has been introduced:

1. **Don't add an abstraction without a trigger.** Every abstraction in this codebase points to a specific problem the previous phase exposed. "We might need this later" is not a trigger.

2. **Errors are values, not control flow.** From phase 4, exceptions are reserved for the genuinely exceptional. Never `try/catch` to make a decision. Never throw `ValidationException` / `NotFoundException` / `BusinessRuleException`.

3. **Domain depends on nothing.** Once domain types exist (phase 1+), they never reference `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*`, JSON attributes, logging frameworks, or `IConfiguration`.

4. **Organize by feature, not technical layer.** From phase 2 onward, code lives next to the use case it serves. No top-level `Controllers/`, `Services/`, `Repositories/`, `Validators/`, `DTOs/`. A feature folder must be deletable as a unit.

5. **One public type per file.** Filename matches the type.

6. **C# 14 / .NET 10 idioms when adopted naturally.** Primary constructors for DI. `required` for non-nullable invariants. `TimeProvider` instead of `DateTime.Now`. `DateOnly`/`TimeOnly` over `DateTime` when applicable. `CancellationToken` on every async I/O method.

## Personal style rules (codified)

These are the always-on rules for this codebase. Phase-gated rules unlock as we advance; the rest apply from day one.

- **.NET 10 only.** No multi-targeting, no .NET Standard.
- **Vertical slice / feature-first architecture.** No technical-layer folders. Feature folders own their ports, DTOs, validators, summary types.
- **One public type per file.** Filename matches the type.
- **`sealed` by default** on classes. Unseal only when you have a specific reason to allow inheritance.
- **Primary constructors for DI-only types.** `public sealed class Foo(IBar bar)` — no body needed for trivial wiring. Don't use primary constructors for types that need property setters or non-DI initialization logic; old-style constructors are clearer there.
- **`Result<T>` for expected failures (phase 4+).** One type parameter. Shared `Error(Code, Message)`. No `Result<T, TError>` until phase 9+ with explicit justification. No exceptions for validation, not-found, conflicts, business-rule violations.
- **`CancellationToken` on every async I/O method.** Last parameter, named `ct`.
- **Domain logic does not live in endpoints.** Endpoints map HTTP. Handlers own logic. From phase 4, they are separate files.
- **Endpoint classes are parameterless** (phase 3+). DI on endpoint method parameters, not the constructor — the `IEndpoints` scanner uses `Activator.CreateInstance`.
- **No EF/HTTP/JSON dependencies in domain types.** Ever.
- **Repositories only for aggregates.** Non-domain or integration data access goes through a `DataStore` (read projections) or `Gateway`/`Adapter` (external systems). See the `data-access-boundaries` skill.
- **Tests:** xUnit + FluentAssertions. Hand-rolled fakes by default; NSubstitute when fakes get repetitive. See the `testing-style` skill.

## What's deliberately not in this file

`IUnitOfWork`, repository ports, ACL adapters, `IEndpoints` scanner, validation infrastructure, structured logging, OpenAPI metadata, options-pattern usage — none of these are conventions until the curriculum says they are.

## When unsure

- Read the curriculum **for the current phase only** (`.claude/curriculum/phase-{N}-*.md`).
- Ask the **mentor** subagent before introducing any new abstraction.
- Run **/review** before committing.
- Run **/doctor** when something looks off.
- Ask the **teacher** subagent when something doesn't make sense yet.
