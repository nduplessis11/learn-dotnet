# Phase 7 — Multi-aggregate write introduces `IUnitOfWork`

**Trigger:** `POST /bookings` needs to write a `Booking` *and* decrement availability on a `Hotel` atomically.

**Goal:** the two writes happen in one transaction.

**Build:**
- Create `Booking.cs` and `IBookingRepository`.
- The `CreateBooking` handler depends on `IBookingRepository` and `IHotelRepository`.
- Introduce `Shared/Persistence/IUnitOfWork.cs` — thin interface around `SaveChangesAsync` (and `BeginTransactionAsync` if needed).
- The handler calls each repository, then `uow.SaveChangesAsync(ct)` once.
- Tests prove that a failure mid-write leaves no partial state.

**Introduce:** `IUnitOfWork`, the rule "transactions are coordinated by the use case, not by infrastructure."

**Defer:**
- **Sagas, outbox pattern, distributed transactions** — one database, none justified yet.
- **MediatR / CQRS dispatchers** — direct handler invocation is fine.

**Exit:** a fault injected mid-write rolls everything back; a test asserts this.
