---
name: clean-architecture-ddd
description: Tactical DDD (entities, value objects, aggregates, domain events, repositories) and Clean Architecture dependency direction — applied only where domain logic actually exists. Use when modeling real business rules, designing aggregates, or reviewing whether "domain" code protects invariants.
---

# Clean Architecture & DDD (used pragmatically)

## Purpose
Apply Clean Architecture and Domain-Driven Design **only where they earn their keep**. This skill encodes the tactical patterns (entities, value objects, aggregates, domain events, repositories) and the discipline of dependency direction — but explicitly rejects mandatory ceremony.

## When to use
- The system owns business rules, invariants, or business language that won't change just because the database does.
- You're modeling something with non-trivial behavior: orders, payments, scheduling, policies, lifecycle state machines.
- A reviewer needs to check whether existing "domain" code actually protects invariants, or is a glorified DTO bag.

## When NOT to use
- Thin CRUD APIs.
- Pass-through integration adapters that apply no rules.
- Reporting/admin tools.
- Prototypes.
See `architecture-selection` first.

## Core rules

### Dependency direction
- Domain depends on **nothing**: no `Microsoft.EntityFrameworkCore`, no `Microsoft.AspNetCore.*`, no JSON attributes, no `IConfiguration`, no logging frameworks.
- Application depends on Domain (and abstractions it owns).
- Infrastructure depends on Application/Domain to implement their ports.
- Composition root (Api/Host) depends on everything to wire it up.

### Entities
- Encapsulate state behind behavior; setters are private (or `init`) by default.
- Protect invariants on every state-changing operation.
- Static factory `Create(...)` returns `Result<T>` (or throws only for truly impossible states); the constructor is private or `internal`.
- A separate `Rehydrate(...)` for persistence that **does not** raise domain events and skips creation-only invariants that the store already enforced.
- Equality by identity, not by property bag.

### Value objects
- Small, immutable, equality by value.
- Created via a `Create(...)` factory that validates; no default-constructible invalid state.
- Examples: `Email`, `Money`, `OrderNumber`, `Quantity`, `PostalCode`.
- Avoid primitive obsession: if a `string` has rules, it's a value object.

### Aggregates
- A consistency boundary, not a "graph of related entities."
- One aggregate root per transaction.
- Cross-aggregate references are **by ID**, not navigation.
- Keep aggregates small. If you find yourself loading half the database to enforce a rule, the boundary is probably wrong.

### Domain events
- Past-tense facts: `OrderPlaced`, `PaymentCaptured`, `SubscriptionRenewed`. Never commands or intentions.
- Raised inside the aggregate as state changes; collected and dispatched after a successful unit of work.
- Re-hydration must **not** raise events.
- See `contracts-published-language` for the difference between domain events (internal) and integration events (published).

### Repositories
- One per aggregate root. `IOrderRepository`, not `IGenericRepository<T>`.
- Methods speak the domain: `GetActiveByCustomerAsync`, not `Where(Expression<Func<…>>)`.
- Return aggregates, not query results.
- For DTO/read-model/integration-record access, use a **datastore** or **gateway**, not a repository (see `persistence-ef-core` and `data-access-boundaries`).

### Application use cases
- One handler per use case. Single public `HandleAsync(command, ct)` method.
- Loads aggregate(s), invokes domain behavior, persists, returns `Result<T>`.
- No domain logic in the handler — the handler orchestrates.
- No HTTP, EF, or vendor types in handlers — only ports.

## Default approach
1. Find the business language. If you can't write a glossary, you don't have a domain yet — go simpler.
2. Model invariants in entities/value objects, not in services or validators.
3. Keep aggregates small; reach for IDs across boundaries.
4. Make rehydration cheap and event-free.
5. Push everything that isn't business behavior outward.

## Anti-patterns to avoid
- Anemic domain models: public setters, all logic in services.
- "Domain" projects that contain only POCOs and EF mappings.
- Generic `IRepository<T>` over every entity.
- Aggregates the size of a schema diagram.
- Domain events that fire on rehydration.
- Domain types decorated with `[JsonPropertyName]`, `[Table]`, or `[Required]` (those are infra concerns).
- Throwing `ValidationException`/`NotFoundException` from the domain to control HTTP status — use `Result<T>`.

## Output expectations
- Each domain type in its own file, in a feature/module folder, with a private/internal ctor and a `Create` factory.
- Value objects as `readonly record struct` or `sealed record` with validating factory.
- A short note in code review/ADRs about which invariants are protected at which boundary.

## Small example
```csharp
public readonly record struct Email
{
    public string Value { get; }
    private Email(string value) => Value = value;

    public static Result<Email> Create(string? raw)
    {
        if (string.IsNullOrWhiteSpace(raw)) return Error.Validation("email.required", "Email is required.");
        if (!raw.Contains('@')) return Error.Validation("email.invalid", "Email must contain '@'.");
        return new Email(raw.Trim().ToLowerInvariant());
    }

    public override string ToString() => Value;
}

public sealed class Subscription
{
    public SubscriptionId Id { get; }
    public CustomerId CustomerId { get; }
    public SubscriptionStatus Status { get; private set; }

    private readonly List<object> _events = [];
    public IReadOnlyList<object> DomainEvents => _events;

    private Subscription(SubscriptionId id, CustomerId customerId, SubscriptionStatus status)
        => (Id, CustomerId, Status) = (id, customerId, status);

    public static Subscription Start(CustomerId customerId)
    {
        var s = new Subscription(SubscriptionId.New(), customerId, SubscriptionStatus.Active);
        s._events.Add(new SubscriptionStarted(s.Id, customerId));
        return s;
    }

    public static Subscription Rehydrate(SubscriptionId id, CustomerId customerId, SubscriptionStatus status)
        => new(id, customerId, status); // no events

    public Result Cancel()
    {
        if (Status == SubscriptionStatus.Cancelled) return Error.Conflict("subscription.alreadyCancelled");
        Status = SubscriptionStatus.Cancelled;
        _events.Add(new SubscriptionCancelled(Id));
        return Result.Success();
    }
}
```

## See also
- `architecture-selection`
- `persistence-ef-core`
- `contracts-published-language`
- `result-error-handling`
