---
name: api-design
description: Thin HTTP endpoints in ASP.NET Core (minimal APIs or controllers) — verb/status/route conventions, ProblemDetails, idempotency, DTO discipline, mapping Result to HTTP. Use when adding/changing endpoints or designing an API surface.
---

# API Design

## Purpose
Build HTTP APIs whose endpoints are thin, predictable, and aligned with the use cases behind them. Endpoints map HTTP; they don't own logic.

## When to use
- Adding or changing an HTTP endpoint (minimal API or controller).
- Reviewing an endpoint for boundary concerns (binding, validation, status, logic placement).
- Designing a new API surface for a service.

## Core rules

### Endpoint anatomy
Every endpoint does **only**:
1. Bind the request.
2. Validate boundary input (shape, presence, format).
3. Call an application use-case handler.
4. Map the result to an HTTP response.

If logic falls outside those four steps, it belongs in a handler.

### Style
- Follow whatever the project already uses (minimal APIs vs controllers). Don't introduce a second style.
- Prefer minimal APIs for new services; group endpoints by feature using extension methods or an `IEndpoints` pattern.
- Endpoint classes that are scanned/instantiated should be parameterless — inject dependencies on the endpoint method, not the constructor — when scanning relies on `Activator.CreateInstance`.

### Methods and semantics
- `GET` for retrieval (no side effects).
- `POST` for create/command.
- `PUT` for full replacement / upsert with the full known representation.
- `PATCH` for partial deltas (RFC 7396 merge or RFC 6902 JSON Patch).
- `DELETE` for removal.
- For sync from another system: pick PUT (full state) vs PATCH (delta) based on what the source actually sends. Don't use POST for everything.

### Status codes
- `200 OK` — successful read or update with body.
- `201 Created` — successful create; include `Location`.
- `202 Accepted` — accepted for async processing.
- `204 No Content` — successful with no body.
- `400 Bad Request` — boundary validation failed.
- `401/403` — auth.
- `404 Not Found` — resource doesn't exist.
- `409 Conflict` — business-rule conflict, version conflict.
- `422 Unprocessable Entity` — well-formed but semantically invalid (optional; many APIs use 400).
- `500` — unexpected; never used as a fallback for "I don't know."

### Errors
- Use `ProblemDetails` (RFC 7807) for error payloads.
- Map application `Result<T>` → HTTP at the endpoint boundary. See `result-error-handling`.
- Don't leak exception messages or stack traces into responses. Log them; return a stable `type`/`code`.

### DTOs
- Request and response are typed records. No anonymous objects.
- Don't return EF entities or domain types directly.
- Internal IDs are exposed only when they are part of the contract.
- See `contracts-published-language` for shared/published shapes.

### Idempotency
- For commands where retry is plausible (network, sync, integrations), accept an idempotency key (header or body) and dedupe in the handler/store.

### Versioning
- Decide once: URL segment (`/v1/`), header, or media type. Stick with it.
- Don't break existing consumers; add a new version when the contract breaks.

## Endpoint flavors — be explicit
- **Domain API** — owns business decisions; handlers protect invariants.
- **Integration / pass-through API** — proxies a vendor; thin mapping; no domain layer.
- **Reporting / read-only API** — projections; no aggregates.
- **Admin / internal API** — fewer guarantees; document the audience.

The flavor determines how much architecture is justified. See `architecture-selection`.

## Default approach
1. Name the resource; pick the verb; pick the status codes.
2. Define request/response DTOs.
3. Write the handler (use case) first. Test it.
4. Write the endpoint as the thinnest possible adapter to the handler.

## Anti-patterns to avoid
- Business logic inside endpoint lambdas.
- Endpoints calling EF directly when a handler already exists.
- Returning 200 with `{"success": false}` instead of a proper status.
- Throwing exceptions to control HTTP flow (`NotFoundException`, `ValidationException`).
- Catching everything and returning `500` with a vague string.
- Magic strings for routes scattered through the project.
- Returning EF entities and pretending the JSON shape is the contract.

## Output expectations
- Endpoint file is short — usually under ~30 lines per endpoint.
- Each endpoint references a handler.
- Status codes and response types declared (`.Produces<T>(200)`, `.ProducesProblem(400)`).
- OpenAPI metadata present where the project documents its API.

## Small example (minimal API)
```csharp
public sealed class IssueInvoiceEndpoint : IEndpoint
{
    public void Map(IEndpointRouteBuilder app) =>
        app.MapPost("/invoices", Handle)
           .Produces<InvoiceResponse>(StatusCodes.Status201Created)
           .ProducesProblem(StatusCodes.Status400BadRequest);

    private static async Task<IResult> Handle(
        IssueInvoiceRequest request,
        IssueInvoiceHandler handler,
        CancellationToken ct)
    {
        var result = await handler.HandleAsync(request.ToCommand(), ct);
        return result.Match(
            ok => Results.Created($"/invoices/{ok.Value}", new InvoiceResponse(ok.Value)),
            err => err.ToProblem());
    }
}
```

## See also
- `result-error-handling`
- `contracts-published-language`
- `clean-architecture-ddd`
- `architecture-selection`
