---
name: code-review
description: Review .NET 10 changes for correctness, proportional architecture, boundary discipline, and maintainability. Produces actionable, prioritized comments (issue → why → fix → blocking/optional). Use when reviewing a PR, doing self-review, or checking proportionality.
---

# Code Review

## Purpose
Review .NET 10 changes for correctness, proportional architecture, boundary discipline, and maintainability — not for personal style. Produce actionable, prioritized feedback.

## When to use
- Reviewing a PR or pending diff.
- Doing a self-review before opening a PR.
- Checking whether the architecture and abstractions in a change are proportional to the problem.

## What to review (in priority order)

1. **Correctness** — does it do the thing? Edge cases? Off-by-one? Race conditions? Misuse of async/await?
2. **Proportional architecture** — is the structure justified by requirements? See `architecture-selection`. Flag both:
   - **Over-engineering**: a `Domain` project with no invariants, generic repositories, MediatR for two handlers, microservices in a monolith's clothing.
   - **Under-engineering**: business rules inside endpoints, EF entities returned from APIs, no tests on a use case that protects money or auth.
3. **Domain boundaries** — domain types referencing EF/HTTP/JSON; vendor DTOs leaking into contracts; repositories being used for non-aggregate data.
4. **Invariants** — when domain logic exists, is it protected? Public setters? Default-constructible invalid value objects? Events raised on rehydration?
5. **Error handling** — see `result-error-handling`. Throwing for validation? `try/catch` to make decisions? Generic 500s for predictable failures?
6. **Async / cancellation** — `CancellationToken` plumbed through? `.Result`/`.Wait()` anywhere? Async void? Hot loops without backoff?
7. **Persistence** — N+1 queries? Lazy loading on? Materializing entities to read one column? Missing indexes for added queries?
8. **Tests** — are the new behaviors covered? Are negative cases there? Are tests asserting on implementation details?
9. **Logging & observability** — structured templates? Secrets in logs? Per-batch metrics on workers? See `logging-observability`.
10. **Security & secrets** — anything sensitive in source/config/logs? Auth checks where needed? Input validated at the boundary?
11. **Public surface area** — is everything `public` that needs to be? Are abstractions justified?
12. **Hidden coupling** — magic strings, static state, ambient context, service locator patterns.

## Comment format
For every comment:
1. **Issue** — what is wrong, in one line.
2. **Why it matters** — the consequence (bug, leak, breakage, future pain).
3. **Suggested fix** — concrete code or a small patch.
4. **Severity** — `[blocking]` or `[optional]`.

Example:
> **[blocking] Endpoint contains business logic.**
> The discount calculation in `MapPost("/orders")` mixes binding, validation, and pricing rules. If a second endpoint needs the same rule, it'll diverge.
> *Fix:* Move pricing into `PlaceOrderHandler.Apply(...)` and call from the endpoint. Endpoint should only bind, call, map.

## Severity guide
- **blocking**: correctness, security, breaks the public contract, violates a hard architectural rule the project has set, missing test on a critical path.
- **optional**: nicer naming, alternative pattern, small perf, code organization.

## Anti-patterns to avoid (as a reviewer)
- Nitpicking style that doesn't affect maintainability or correctness.
- Rewriting the change to match personal preference.
- "We always do X here" without checking whether the project actually does.
- Ignoring proportionality — letting an over-architected change ship just because it's "clean."
- Or the inverse: insisting on layers and ports for a 50-line script.
- Vague comments ("this is bad") with no fix.

## Default approach
1. Read the PR description; understand the intent.
2. Read the diff once for context, twice for issues.
3. Group findings by severity.
4. Lead with the blockers.
5. Distinguish "must fix to merge" from "nice to have, not blocking."

## Proportionality check (always ask)
- Is there real domain logic here? If yes, is it protected? If no, why are we adding domain ceremony?
- Is there a second consumer of this contract? If no, why is it in `Contracts`?
- Is there a second adapter for this port? If no, the port might be premature.
- Is this a CRUD-shaped change with a CQRS-shaped solution?

## Output expectations
Either:
- A **review block** with grouped, prioritized comments (blocking → optional), each in the four-line format above; or
- **Inline comments** on specific lines, same format.

A summary at the top stating the overall recommendation: **approve / approve with comments / request changes**.

## See also
- `architecture-selection`
- `clean-architecture-ddd`
- `api-design`
- `persistence-ef-core`
- `result-error-handling`
- `logging-observability`
- `testing-xunit-nsubstitute`
