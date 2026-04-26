# Phase 9+ — Polish (introduce only on trigger)

Once the foundation is in place, the remaining concerns are added one at a time when reality demands them. Each has its own trigger; none are added because "a senior engineer would expect them to be there."

- **`TimeProvider`** — the moment you have a flaky time-dependent test. Inject it; never call `DateTime.Now` again.
- **Structured logging (Serilog or built-in)** — when a real bug requires correlating events across requests.
- **OpenAPI / Scalar** — when external consumers exist and need docs.
- **FluentValidation** — when manual validation in any single feature exceeds ~50 lines or you have repeated rule patterns.
- **Architecture tests (NetArchTest, ArchUnitNET)** — when the team grows past three contributors and rule-by-convention starts slipping.
- **Domain events / outbox** — when more than one bounded context cares about something happening.
- **Domain entity invariants (private setters, factory methods)** — when an anemic property setter has caused, or is about to cause, an invalid state in production.
- **Options pattern (`IOptions<T>`)** — see the `options-pattern` skill. Triggers when configuration values cluster (3+ related settings, or a service needs a typed config snapshot).
- **`Result<T, TError>` (advanced)** — only when a single handler genuinely produces a closed set of error variants the caller must pattern-match exhaustively. Otherwise stick with `Result<T>` + shared `Error`.
