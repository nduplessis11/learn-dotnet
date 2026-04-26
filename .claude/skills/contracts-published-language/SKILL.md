---
name: contracts-published-language
description: Treat external DTOs and integration events as deliberate, versioned contracts separate from internal/vendor shapes. Use when adding/changing public DTOs or integration events, deciding whether to introduce a Contracts project/package, or naming events.
---

# Contracts & Published Language

## Purpose
Treat the surface other systems consume — DTOs, integration events, public schemas — as a deliberate, versioned contract. Keep it separate from internal/vendor shapes so internal refactors don't break consumers.

## When to use
- Adding or changing an HTTP request/response DTO consumed by other teams.
- Defining or evolving an integration event published to a queue/topic.
- Deciding whether to introduce a `.Contracts` project or NuGet package.
- Reviewing PRs that touch public schemas.

## Core rules
- A **contract** is a promise. Once consumers exist, breaking it costs more than internal code.
- Public contracts are **separate** from vendor/platform shapes. Vendor DTOs (e.g. third-party CRM payloads) belong in Infrastructure/Platform, never in published contracts.
- Public contracts are **separate** from domain types. Don't serialize domain entities directly.
- Events are **facts that happened** in past tense: `LeadQualified`, `OrderPlaced`, `PaymentFailed`. Not `RouteLead`, `PlaceOrder`, `RetryPayment` — those are commands/intentions.
- Use **strong typing**. No `Dictionary<string, object>`, no `dynamic`, no anonymous JSON blobs as the contract surface.
- Use **explicit versioning**. Either by type name (`OrderPlacedV2`), by topic/route (`/v2/orders`), or by an explicit `SchemaVersion` field — but pick one and stick with it per system.
- Backwards-compatible changes (adding optional fields) do not bump versions; breaking changes do.
- Keep API response schemas and event schemas aligned **where they describe the same fact**, but don't force them identical when the audience differs.

## When to introduce a `.Contracts` project / package
**Yes:**
- Other services or teams consume the events/DTOs.
- Multiple repos need to deserialize the same shape.
- You publish a NuGet package as the canonical shape.

**No:**
- All DTOs are private to a single API and never reused.
- "Just in case someone needs them later." That's not a trigger.

## Default approach
1. Distinguish three layers of types:
   - **Domain** — internal, owns invariants, never serialized.
   - **Internal DTOs** — request/response shapes for this API's own endpoints.
   - **Published contracts** — DTOs and events consumed by external systems.
2. Map between them explicitly. Don't share a type "to save mapping code" — that's how vendor leakage starts.
3. Keep published contracts in a project/package with **no** EF, ASP.NET, or vendor SDK references — only `System.*` and possibly a small JSON attribute set.
4. Document each contract with a one-paragraph "what this means" — facts, not implementation.

## Anti-patterns to avoid
- Returning EF entities from endpoints.
- Re-using a vendor's response DTO as your own API response.
- Events named like commands.
- "v1, v1.1, v1.2" creep without an explicit policy.
- A central monolithic schema repo that every domain must conform to (often wrong) — instead, agree on conventions (naming, envelope, versioning) and let each context own its shapes.
- Putting `Dictionary<string, object> Metadata` everywhere "for flexibility."

## Output expectations
- One public type per file.
- Records (immutable) for both DTOs and events.
- Required fields marked `required`. Optional fields nullable.
- Each event has: stable type name, version strategy, owner, and a comment describing the fact.

## Small example
```csharp
namespace MyCompany.Billing.Contracts.V1;

public sealed record OrderPlacedV1
{
    public required Guid OrderId { get; init; }
    public required Guid CustomerId { get; init; }
    public required decimal TotalAmount { get; init; }
    public required string Currency { get; init; }
    public required DateTimeOffset OccurredAtUtc { get; init; }
}
```

## See also
- `api-design`
- `clean-architecture-ddd`
- `integration-packaging`
