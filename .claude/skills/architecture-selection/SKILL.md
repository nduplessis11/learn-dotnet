---
name: architecture-selection
description: Choose the smallest .NET solution shape that fits the requirements — single-project, Core+Platform, full layered, modular monolith, or distributed services. Use when starting a solution, reviewing project structure, or checking architectural proportionality.
---

# Architecture Selection

## Purpose
Pick the smallest architecture that still protects the decisions that matter. Different .NET solutions justify different shapes; "Clean Architecture with four projects" is **not** the right default for every API.

## When to use
- Starting a new .NET solution.
- Reviewing whether the existing project structure fits the requirements.
- A reviewer is checking proportionality (overengineering vs. underengineering).
- Planning a refactor that may add or collapse projects.

## Core principle
**Architecture follows requirements, not aesthetics.**
The right structure is the smallest one that:
1. Protects the decisions that are expensive to change (domain rules, boundaries between owned vs. integrated systems, contracts published to other teams).
2. Makes the code testable at the seams that actually matter.
3. Isolates infrastructure churn from business stability.

More projects ≠ better architecture. Each project boundary is a tax: solution complexity, build time, indirection, ceremony. Don't pay it without a reason.

## The options

### 1. Single project — `MyApi`
A single ASP.NET Core project containing endpoints, handlers, persistence, models, and composition root.

**Use when:**
- Thin CRUD over one database.
- Mostly pass-through to a vendor API.
- Reporting/admin tool with no real domain decisions.
- Internal utility, prototype, or tool.

**Don't pretend to have a domain layer.** Endpoints can call EF directly when there's no domain logic to protect. Add tests around behavior, not architecture.

### 2. Two projects — `Core` + `Platform`
- `Core`: application use cases, orchestration, ports/interfaces, DTOs, validation, policies. Few or no domain entities. Pure C#, minimal package dependencies.
- `Platform`: ASP.NET host, endpoints, EF/HTTP/queue adapters, configuration, startup/composition, background jobs.

**Use when:**
- Integration / orchestration API (calls vendors, transforms, applies policies, persists records) without owning rich domain rules.
- Sync workers, ETL-ish services, BFFs.
- You want the orchestration logic testable without spinning up the host, but the system genuinely doesn't *own* business invariants.

This shape is the right answer for many real-world services that get over-architected as full Clean Architecture.

### 3. Full layered (Clean Architecture)
- `Domain`: entities, value objects, domain events, invariants. No EF/HTTP/JSON dependencies.
- `Application`: use cases, ports, application services, validators.
- `Infrastructure`: EF, external HTTP, message bus, file/blob, secrets.
- `Api` (or `Host`): composition root, endpoints/controllers, DTO mapping, auth.
- Optional `Contracts` package: published events / DTOs consumed by other teams.

**Use when:**
- The system **owns** meaningful business rules, aggregates, invariants.
- Multiple infrastructure adapters per port (e.g. SQL + in-memory + integration tests).
- Domain language is rich enough that protecting it from infrastructure churn pays for itself.
- Contracts must be shared across teams or services.

### 4. Modular monolith
A single deployable, but internally organized into modules (folders or projects), each with its own ports, handlers, and persistence — with deliberate cross-module rules (e.g. "modules talk via published events or public APIs only").

**Use when:**
- Multiple feature areas with real internal boundaries.
- A future split into services is plausible but not yet justified.
- You want the discipline of bounded contexts without the operational cost of distribution.

### 5. Distributed / microservices
Multiple deployable services, each with its own data, contracts, and lifecycle.

**Use when:**
- Independent deployment, scaling, or ownership is a hard requirement.
- Failure isolation matters (one team's outage must not take everyone down).
- Org/team boundaries already exist around the slices.

**Do not** start here for greenfield work because "microservices are modern."

## Decision flow (rough)
1. Is this a thin CRUD/admin/reporting/pass-through API? → **Single project.**
2. Does it orchestrate / integrate / apply policies, but not own deep domain rules? → **Core + Platform.**
3. Does it own meaningful aggregates, invariants, business language? → **Full layered.**
4. Multiple feature areas with real internal boundaries, single deploy? → **Modular monolith.**
5. Independent deploy/scale/ownership is a hard requirement? → **Distributed services.**

## Anti-patterns to avoid
- Creating a `Domain` project with no invariants — just records and DTOs renamed "entities."
- Creating a `Contracts` project that's only consumed by one app.
- Splitting `Application` and `Domain` for a CRUD app.
- Pretending every handler is a CQRS use case requiring MediatR.
- Adding microservices to make a small system "scalable."
- Conversely: a 200-file ASP.NET project with endpoints, EF queries, vendor HTTP calls, and money-handling rules all in one folder. That's underengineered.

## Default approach
1. Start with the smallest shape that fits.
2. Split when a real boundary appears: a second adapter per port, a second team consuming a contract, an invariant that keeps leaking into endpoints.
3. Document the shape in an ADR (see `refactoring-and-design-output`).

## Output expectations
- A recommended project layout with names, references, and a one-line purpose per project.
- Justification keyed to the actual requirements — not "Clean Architecture says so."
- Explicit note on what was *not* added and why (e.g. "no `Contracts` project — DTOs are private to this API").

## Small example — recommendation snippet
> Recommendation: **Core + Platform.** This service orchestrates calls between an external CRM and an internal record store, applies a small set of routing policies, and persists outcomes. There are no aggregates that own multi-step invariants — the policies are stateless functions over inputs. A `Domain` project would be ceremonial. A `Contracts` project is unnecessary because the only consumer is this service's own queue worker.

## See also
- `clean-architecture-ddd` — when DDD tactical patterns actually apply.
- `api-design` — keeping endpoints thin regardless of architecture.
- `persistence-ef-core` — where EF lives in each shape.
- `production-code-output` — how to lay out files per shape.
- `code-review` — proportionality checks.
