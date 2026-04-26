---
name: data-access-boundaries
description: When to use a Repository, a DataStore, a Gateway, or just a direct DbContext call. Use this skill when adding any data access — reads, writes, external API calls — or when the user asks "should I make a repository for this?".
---

# Data access boundaries

Three different shapes for three different jobs. Picking the wrong one is a slow-burn mistake — it stays "fine" for months and then a refactor surfaces the leak.

## The three shapes

### 1. Repository — for **owned aggregates only**

A repository represents the persistence boundary of an aggregate root that *this* service owns.

- One repository per aggregate root. **Never** a `Repository<T>` base class.
- Methods are aggregate operations: `AddAsync(Hotel)`, `FindByIdAsync(HotelId)`, `FindAvailableForDates(...)`. **Not** `Get`, `Insert`, `Update`, `Delete` — those are EF concepts, not domain ones.
- Lives feature-local: `Features/Hotels/CreateHotel/IHotelRepository.cs`. Implementation in `Shared/Persistence/HotelRepository.cs`.
- Introduced **phase 6**, when test pain forces it.

### 2. DataStore — for **non-aggregate read models / projections**

A DataStore returns shaped data for a specific use case. It is *not* a repository — there is no aggregate, no identity, no domain invariants.

- Method names reflect the read: `GetHotelListView(...)`, `GetDashboardSummary(...)`.
- Returns DTOs / records, not entities.
- Lives feature-local, same shape as repositories.
- Use when a read crosses aggregate boundaries or returns a projection that an aggregate would have to be deformed to express.

### 3. Gateway / Adapter — for **external systems**

A Gateway represents a call to something *we don't own*: HTTP API, message broker, file system, blob storage, payment processor.

- Lives in `Infrastructure/{System}/`, behind a port that lives in the feature folder.
- Translates external types to feature-local summary types (the ACL).
- Translates exceptions to `Result` at the boundary — no exceptions leak out.
- Introduced **phase 8**.

## Decision

```
Is the data behind an external system (HTTP, broker, file)?
  → Gateway/Adapter.

Is it an owned aggregate (has identity, invariants, lifecycle)?
  → Repository.

Is it a read-only projection or cross-aggregate view?
  → DataStore.

Otherwise (one feature, simple read, no aggregate yet)?
  → Direct DbContext is fine. Pre-phase-6 this is the default.
```

## Anti-patterns

- **`IRepository<T>` generic base.** Hides what's actually queryable, defeats discoverability, and forces every repo into the same shape regardless of aggregate semantics.
- **Repository for read-only projections.** "Get the dashboard data" is a DataStore concern. Putting it on `IHotelRepository` couples reads to the write model.
- **Gateway returning the external API's DTOs.** That's the leak ACL exists to prevent.
- **DataStore that mutates state.** Reads only. Writes go through a repository.
- **Repository wrapping a Gateway.** "We have a `CustomerRepository` backed by an HTTP call" — no. That's a Gateway with a misleading name. The handler should know it's calling an external system (via the port name `ICustomerService` / `ICustomerGateway`), not pretend customers are local.

## When you don't need any of these

If you have one feature, one read, and you're pre-phase-6, inject `AppDbContext` directly into the endpoint. The reviewer will not flag it. The trigger for the port is test pain, not architectural neatness.
