---
name: minimal-api-contracts
description: How endpoints, requests, responses, and the IEndpoints interface fit together in this codebase's minimal API. Use this skill when adding or refactoring an HTTP endpoint, defining a request/response DTO, or wiring up routing. From phase 3 onward.
---

# Minimal API contracts

## The endpoint class shape (phase 3+)

```csharp
public sealed class CreateHotel : IEndpoints
{
    public void Map(IEndpointRouteBuilder app) =>
        app.MapPost("/hotels", Handle);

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
}
```

**The class is parameterless.** The scanner constructs it via `Activator.CreateInstance`. Any constructor parameter silently breaks discovery — the reviewer treats this as a BLOCK.

**DI happens on the endpoint method**, not the class. Minimal APIs resolve method parameters from the DI container automatically (anything not bound from route/query/body).

**The endpoint maps HTTP only.** It translates between HTTP and the handler. No business logic. No validation. No data access. If a method on the endpoint class does anything other than route binding, response shaping, or `Result → IResult` mapping, it belongs in the handler.

## Requests and responses

- **Request DTO**: `record` with `init`-only properties. One file per public type: `CreateHotelRequest.cs`.
- **Response shape**: anonymous object inline (`new { id = ... }`) until you have 3+ endpoints returning the same shape — then extract a `record`.
- **Never** reuse the entity (`Hotel`) as a request body. The DTO is the contract; the entity is the model. They drift apart and that's a feature, not a bug.

## Result-to-IResult mapping

```csharp
private static IResult MapError(Error error) => error.Code switch
{
    "validation"   => Results.BadRequest(new { error.Code, error.Message }),
    "not_found"    => Results.NotFound(new { error.Code, error.Message }),
    "conflict"     => Results.Conflict(new { error.Code, error.Message }),
    "unauthorized" => Results.Unauthorized(),
    _              => Results.Problem(error.Message)
};
```

When this mapping is identical across 3+ endpoints, extract `Results.FromResult(...)` to `Shared/Endpoints/`. Not before.

## Route conventions

- Resources are plural: `/hotels`, `/bookings`.
- Sub-resources nested: `/hotels/{id}/rooms`.
- Verbs are HTTP, not in the URL: `POST /hotels`, not `POST /hotels/create`.
- Filter via query string: `GET /hotels?location=...&minStars=4`.

## What you don't add

- Controllers. This is a minimal-API codebase.
- A `BaseEndpoint` class. The interface is the only contract.
- `[ApiController]`, `[FromBody]`, `[FromRoute]` attributes. Minimal APIs infer these.
- Versioning infrastructure until a real second-version client exists.
- Endpoint filters (`AddEndpointFilter`) until a real cross-cutting concern needs one. Auth and validation are not yet that concern at small scale.

## OpenAPI / Scalar

Phase 9+, only if external consumers exist. Don't add metadata (`Produces<>`, `WithName`, `WithTags`) speculatively — add it when the docs page is being read by someone other than you.
