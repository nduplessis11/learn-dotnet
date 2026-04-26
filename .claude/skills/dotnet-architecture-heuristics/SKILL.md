---
name: dotnet-architecture-heuristics
description: Reusable architectural guidance for the teacher agent — anti-patterns, abstraction timing, DDD tradeoffs, repository decisions, Result vs exceptions, feature slicing, DbContext coupling. Load only when the explanation involves these topics.
triggers: [exception abuse, result pattern, anemic domain, IRepository, cross-feature validator, layer folders, DbContext injection, DDD tradeoffs, abstraction timing, feature slices]
---

## When to introduce an abstraction

The only valid trigger is a *concrete problem that exists right now*. "We might need this later" is not a trigger. Check: if you deleted the abstraction today, would any working feature break? If no, it's premature.

Common premature abstractions and their actual triggers:

| Abstraction | Valid trigger |
|---|---|
| `IRepository<T>` port | Second distinct caller with different transaction scope |
| `IEndpoints` scanner | Third manually registered feature route |
| `Result<T>` | First place you'd otherwise throw for a recoverable failure |
| MediatR / CQRS pipeline | Cross-cutting concerns (logging, validation, auth) repeated across 5+ handlers |
| Unit of Work | Two aggregates that must commit atomically |
| Domain events | A state change in one aggregate needs to trigger behavior in another |

---

## Exception abuse vs `Result<T>`

**Wrong way** — using exceptions for expected control flow:
```csharp
// Caller has to know to catch; stack unwind is expensive; can't compose
var hotel = _repo.Find(id) ?? throw new NotFoundException("Hotel not found");
```

**Right way** — return a `Result` for failures the caller is expected to handle:
```csharp
var result = await _repo.FindAsync(id, ct);
if (result.IsFailure) return result.Error; // maps to 404 at endpoint boundary
```

**What you're not doing:** `try/catch` at the handler to convert to HTTP status codes — that logic belongs at the endpoint boundary. The `result-pattern` skill has the canonical `Result<T>` implementation.

**Phase gate:** `Result<T>` enters at phase 4. Before that, returning `null` and checking it is fine — don't jump ahead.

---

## Anemic domain models

**Wrong way** — public setters let invariants slip:
```csharp
public class Booking {
    public int RoomCount { get; set; } // nothing stops RoomCount = -1
}
```

**Right way** — private setter + factory enforces invariants at the boundary:
```csharp
public sealed class Booking {
    public int RoomCount { get; private set; }
    public static Result<Booking> Create(int roomCount) {
        if (roomCount < 1) return Error.Validation("RoomCount must be ≥ 1");
        return new Booking { RoomCount = roomCount };
    }
}
```

**Phase gate:** Domain invariants matter once you have a real domain (phase 9+). Before that, plain data holders are fine.

---

## Generic `IRepository<T>` anti-pattern

**Wrong way:**
```csharp
public interface IRepository<T> {
    Task<T?> GetByIdAsync(Guid id, CancellationToken ct);
    Task InsertAsync(T entity, CancellationToken ct);
}
```
Problems: forces every aggregate to expose the same surface; `GetByIdAsync` with no query options isn't enough for real queries; generic `Insert` doesn't communicate intent.

**Right way** — named methods per feature:
```csharp
public interface IHotelRepository {
    Task<Hotel?> FindAsync(HotelId id, CancellationToken ct);
    Task<IReadOnlyList<Hotel>> FindAvailableForDatesAsync(DateRange range, CancellationToken ct);
    Task AddAsync(Hotel hotel, CancellationToken ct);
}
```
Named methods are discoverable, type-safe, and refactor-safe. When you rename a query, the compiler finds every callsite.

---

## Cross-feature validators / shared rules

**Wrong way** — extracting a validator to share between `CreateBooking` and `CancelBooking`:
```csharp
// SharedBookingValidator used by both features
```
The next change to `CreateBooking` validation accidentally changes `CancelBooking`. Features diverge; shared validators become a coupling point.

**Right way** — duplicate the rule per feature. The duplication is visible; the coupling is invisible. Abstract only when three or more features share the *exact same invariant* and you can prove they'll always change together.

---

## Layer-first folders vs feature slices

**Layer-first layout** — a single business change touches four folders:
```
Controllers/BookingsController.cs
Services/BookingService.cs
Repositories/BookingRepository.cs
DTOs/BookingDto.cs
```

**Feature-first layout** — one folder, deletable as a unit:
```
Features/Bookings/CreateBooking/
  CreateBookingEndpoint.cs
  CreateBookingHandler.cs
  CreateBookingRequest.cs
  IBookingRepository.cs   ← port lives here, not in Abstractions/
```

The rule: a feature folder must be deletable without touching any other feature. If deleting it would break another folder, the dependency direction is wrong.

---

## Direct `DbContext` injection into handlers

**Pre-phase-6:** Injecting `DbContext` directly into a handler is fine. It's honest, simple, and EF Core is designed for it.

**Post-phase-6:** The cost is test speed (integration tests hit the DB) and coupling to EF's change tracker. At that point, introduce a repository or data store — but only if you're writing tests that need to be fast, or if the handler is doing enough EF work that the abstraction pays for itself in readability.

Do not add a repository "just in case". Add it when a test is slow or a query is complex enough to name.

---

## DDD tradeoffs

Use DDD tactics only when you have domain complexity that justifies them:

- **Aggregates** — when you need transactional consistency across multiple related objects. Not every class is an aggregate.
- **Value objects** — when equality is structural, not identity-based (`Money`, `DateRange`, `HotelId`). Plain `record` types often suffice.
- **Domain events** — when a state change in aggregate A needs to trigger side effects in aggregate B without a direct dependency.
- **Repositories** — one per aggregate root. Non-domain queries go through a `DataStore` (read-only projections). External system calls go through a `Gateway`.

**When DDD is overkill:** CRUD forms with no invariants, reporting queries, admin tools. Don't impose aggregate boundaries on data that has no invariants to protect.
