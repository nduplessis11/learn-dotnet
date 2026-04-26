# Phase 0 — Hello, .NET 10

**Trigger:** empty folder.

**Goal:** a running ASP.NET Core minimal API that returns "hello".

**Build:**
- `dotnet new web -o src/<AppName>`
- One inline endpoint in `Program.cs`: `app.MapGet("/", () => "hello");`
- Verify with `dotnet run`.

**Introduce:** the .NET 10 SDK, the `dotnet` CLI, `WebApplication`, minimal APIs.

**Defer:** *everything else*. No EF Core, no DI beyond defaults, no Scalar, no folders, no DTOs, no testing, no `Result`, no logging configuration. Feel how minimal a working API can be.

**Exit:** `GET /` returns "hello" on `dotnet run`.
