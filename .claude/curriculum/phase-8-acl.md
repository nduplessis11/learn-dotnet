# Phase 8 — External system introduces ACL

**Trigger:** bookings need customer info from an external Customer API. Its JSON shape is wide, awkward, and not yours to control.

**Goal:** the booking handler stays unaware of the external API's shape.

**Build:**
- In `Features/Bookings/CreateBooking/`, define `CustomerSummary.cs` — the fields *this feature* actually needs (3–5, not 30).
- Same folder: `ICustomerService.cs` — port the handler depends on. One method: `Task<Result<CustomerSummary>> GetByIdAsync(Guid id, CancellationToken ct);`
- In `Infrastructure/Customers/HttpCustomerServiceAdapter.cs`, implement the port: call the external API, map its response to `CustomerSummary`, translate failures to `Result` (404 → `NotFound`, 5xx → infrastructure error variant). **No exceptions leak out.**
- Wire up DI.

**Gateway vs. repository:** a `Gateway`/`Adapter` is for *non-aggregate* external data (HTTP APIs, message brokers, files). Repositories are for owned aggregates only. Don't blur them.

**Introduce:** the Anti-Corruption Layer pattern, feature-local summary types, the rule "external types never reach a handler."

**Defer:**
- **Caching, polling, sync-into-our-DB** — direct calls work. Add when latency hurts.
- **Resilience policies (Polly)** — add when a real outage shows you need them.
- **Shared `CustomerSummary` across features** — duplicate per feature first.

**Exit:** `CreateBookingHandler.cs` has zero references to HTTP, JSON, or the external API's namespace.
