# Phase 6 — Handler tests force a port

**Trigger:** you're writing the first handler tests. Setting up a `DbContext` per test is slow and noisy. Mocking `DbSet<T>` is worse.

**Goal:** handler tests run in milliseconds and don't import EF Core.

**Build:**
- Define a feature-local port: `Features/Hotels/CreateHotel/IHotelRepository.cs` — only the methods *this feature* needs. **No generic `IRepository<T>`.**
- Implement it: `Shared/Persistence/HotelRepository.cs` (or in the feature folder if small).
- Wire up DI.
- Refactor the handler to depend on `IHotelRepository`, not `AppDbContext`.
- Write the tests. Hand-rolled fakes or a mocking library — whichever feels lighter.

**Repositories are for aggregates only.** Non-domain or integration data access goes through a `DataStore`/`Gateway` (see the `data-access-boundaries` skill). Don't use repositories for read-only projections — use a query method or direct read inside an adapter.

**Introduce:** feature-local repository ports, the rule "if a port exists, it lives with the feature that defined it, never in `Abstractions/` or `Interfaces/`."

**Defer:**
- **`IUnitOfWork`** — single-aggregate writes don't need it.
- **Generic `IRepository<T>`** — your repos don't yet share enough behavior.

**Exit:** `dotnet test` runs each handler test in <100ms. No test references `AppDbContext`. The handler has no `using Microsoft.EntityFrameworkCore;`.
