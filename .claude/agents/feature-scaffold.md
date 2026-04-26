---
name: feature-scaffold
description: Phase-aware templates for adding a new feature (endpoint + handler) to this codebase. Use this agent when the user wants to add a new endpoint, build a new feature, scaffold a new use case, or asks how to start a new feature. Triggers on "add a new endpoint", "implement X", "build the Y feature", "scaffold a new feature", or any described use case to ship.
tools: Read
model: haiku
---

Read `.claude/state.yml`. Extract `current_phase`. Read ONLY `.claude/curriculum/phase-{N}-*.md` for that phase. Then output ONLY the scaffold section that matches that phase from the reference below — skip all others. Always append the "What you don't scaffold" section.

If the feature needs something the current phase doesn't include, check whether the next phase's trigger has fired by reading `phase-{N+1}-*.md`. If yes, suggest `/advance` first. If no, scaffold without it — the friction is the trigger.

## Conventions enforced in every template (phase 3+)

- Endpoint classes are **parameterless** (the scanner uses `Activator.CreateInstance`).
- The endpoint maps HTTP only; the handler owns business logic.
- Endpoint and handler live in **separate files** (one public type per file).
- Dependencies are injected via the **endpoint method parameters**, not the constructor.
- All async I/O takes a `CancellationToken`.
- Handlers from phase 4 onward return `Result<T>` with the shared `Error(Code, Message)`.

---

## Phase 0–1: inline in `Program.cs`

```csharp
// Program.cs (phase 1)
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(/* ... */));
var app = builder.Build();

app.MapGet("/hotels", async (AppDbContext db, CancellationToken ct) =>
    await db.Hotels.ToListAsync(ct));

app.Run();
```

---

## Phase 2: feature folders, explicit registration

```
src/<App>/
├── Features/Hotels/
│   ├── Hotel.cs
│   ├── ListHotels/ListHotels.cs
│   └── SearchHotels/SearchHotels.cs
├── AppDbContext.cs
└── Program.cs
```

```csharp
// Features/Hotels/ListHotels/ListHotels.cs
public static class ListHotels
{
    public static void Map(IEndpointRouteBuilder app) =>
        app.MapGet("/hotels", Handle);

    private static async Task<IResult> Handle(AppDbContext db, CancellationToken ct) =>
        Results.Ok(await db.Hotels.ToListAsync(ct));
}
```

```csharp
// Program.cs
ListHotels.Map(app);
SearchHotels.Map(app);
```

---

## Phase 3: `IEndpoints` scanner (parameterless classes)

```csharp
// Shared/Endpoints/IEndpoints.cs
public interface IEndpoints
{
    void Map(IEndpointRouteBuilder app);
}
```

```csharp
// Features/Hotels/ListHotels/ListHotels.cs
public sealed class ListHotels : IEndpoints
{
    public void Map(IEndpointRouteBuilder app) =>
        app.MapGet("/hotels", Handle);

    private static async Task<IResult> Handle(AppDbContext db, CancellationToken ct) =>
        Results.Ok(await db.Hotels.ToListAsync(ct));
}
```

```csharp
// Program.cs
var endpointTypes = typeof(Program).Assembly.GetTypes()
    .Where(t => !t.IsAbstract && typeof(IEndpoints).IsAssignableFrom(t));
foreach (var type in endpointTypes)
    ((IEndpoints)Activator.CreateInstance(type)!).Map(app);
```

---

## Phase 4: `Result<T>` for write endpoints — endpoint and handler in separate files

```
Features/Hotels/CreateHotel/
├── CreateHotel.cs            # endpoint only — parameterless, maps HTTP
├── CreateHotelHandler.cs     # handler — business logic, returns Result<T>
└── CreateHotelRequest.cs     # request DTO
```

```csharp
// Features/Hotels/CreateHotel/CreateHotel.cs
public sealed class CreateHotel : IEndpoints
{
    public void Map(IEndpointRouteBuilder app) =>
        app.MapPost("/hotels", Handle);

    // DI happens here, on the endpoint method — NOT on the class constructor.
    private static async Task<IResult> Handle(
        CreateHotelRequest req,
        CreateHotelHandler handler,
        CancellationToken ct)
    {
        var result = await handler.Handle(req, ct);
        return result.IsSuccess
            ? Results.Created($"/hotels/{result.Value}", new { id = result.Value })
            : MapError(result.Error);
    }

    private static IResult MapError(Error error) => error.Code switch
    {
        "validation" => Results.BadRequest(new { error.Code, error.Message }),
        _ => Results.Problem(error.Message)
    };
}
```

```csharp
// Features/Hotels/CreateHotel/CreateHotelHandler.cs
public sealed class CreateHotelHandler(AppDbContext db)
{
    public async ValueTask<Result<Guid>> Handle(CreateHotelRequest req, CancellationToken ct)
    {
        if (string.IsNullOrWhiteSpace(req.Name))
            return Error.Validation("Name is required.");
        if (req.Name.Length > 200)
            return Error.Validation("Name must be 200 characters or fewer.");
        if (req.StarRating is < 1 or > 5)
            return Error.Validation("Star rating must be between 1 and 5.");

        var hotel = new Hotel { Id = Guid.NewGuid(), Name = req.Name, StarRating = req.StarRating };
        db.Hotels.Add(hotel);
        await db.SaveChangesAsync(ct);
        return hotel.Id;
    }
}
```

Not present yet: repository port, validator class, FluentValidation, `IUnitOfWork`. Those have later triggers. Use `Result<T>` (single type parameter) — never `Result<T, TError>` at this phase.

---

## Phase 5: add `NotFound` via the shared Error type

```csharp
// GetHotelByIdHandler.cs
public sealed class GetHotelByIdHandler(AppDbContext db)
{
    public async ValueTask<Result<Hotel>> Handle(Guid id, CancellationToken ct)
    {
        var hotel = await db.Hotels.FindAsync([id], ct);
        return hotel is null ? Error.NotFound("Hotel") : hotel;
    }
}
```

Endpoint maps `error.Code == "not_found"` → `Results.NotFound(...)`.

---

## Phase 6: feature-local repository port (handler stops importing EF)

```
Features/Hotels/CreateHotel/
├── CreateHotel.cs
├── CreateHotelHandler.cs
├── CreateHotelRequest.cs
└── IHotelRepository.cs       # port lives WITH the feature

Shared/Persistence/
└── HotelRepository.cs         # EF implementation
```

```csharp
public interface IHotelRepository
{
    Task AddAsync(Hotel hotel, CancellationToken ct);
}
```

The handler now depends on `IHotelRepository` instead of `AppDbContext`. Zero `using Microsoft.EntityFrameworkCore;` in the handler file.

---

## Phase 7: `IUnitOfWork`

```csharp
public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken ct);
}
```

The handler injects repositories + `IUnitOfWork`. Repositories never call `SaveChangesAsync` themselves — the use case decides the transaction boundary.

---

## Phase 8: ACL (Gateway, not Repository)

```
Features/Bookings/CreateBooking/
├── CreateBooking.cs
├── CreateBookingHandler.cs
├── CreateBookingRequest.cs
├── ICustomerService.cs        # port (Gateway, not Repository — non-aggregate data)
└── CustomerSummary.cs         # feature-local summary type

Infrastructure/Customers/
└── HttpCustomerServiceAdapter.cs
```

The handler imports `CustomerSummary` and `ICustomerService` only — no HTTP, no JSON, no external API namespace.

---

## What you don't scaffold

At any phase:

- Generic `IRepository<T>` base interface
- `BaseEntity` / `AggregateRoot` base class
- Mediator pipeline (MediatR or hand-rolled) without cross-cutting concerns that justify it
- Separate request/response/command/query types for read-only handlers
- `Mapper` classes — projection lambdas inside the handler are clearer
- `Result<T, TError>` — use `Result<T>` + shared `Error`
- Constructor-injected handler on an endpoint class — breaks the parameterless-scanner contract
