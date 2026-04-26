# Phase 1 — One feature with persistence

**Trigger:** "hello world" doesn't teach anything; we want real data.

**Goal:** `GET /hotels` returns hotels from a database.

**Build:**
- Add `Microsoft.EntityFrameworkCore.SqlServer` (or `.InMemory` if local SQL is friction).
- One file `Hotel.cs` — public class, public properties. **Anemic. On purpose.**
- One `AppDbContext.cs` with `DbSet<Hotel>`.
- One inline endpoint in `Program.cs` that injects `AppDbContext` and returns `await db.Hotels.ToListAsync(ct);`.
- Seed two hotels via `OnModelCreating` or one migration.

**Introduce:** EF Core 10, `DbContext`, dependency injection, async endpoints, `CancellationToken`.

**Defer:**
- **Repository pattern** — direct `DbContext` injection is fine for one feature.
- **`Result<T>`** — no error cases yet.
- **Feature folders** — one feature does not justify a folder structure.
- **Validation, DTOs, mapping** — no input.
- **ACL** — no external system.
- **Scalar** — one endpoint does not need API doc generation.
- **Tests** — yes, really. Tests for one read endpoint don't earn their cost yet.

**Exit:** `GET /hotels` returns the seeded hotels as JSON.
