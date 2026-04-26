---
name: result-pattern
description: The canonical Result<T> implementation for this codebase, plus guidance on when to use which error variant and how to map results to HTTP responses. Use this skill whenever the user is writing or refactoring error handling, validation, "not found" cases, business rule violations, optimistic concurrency, or any other expected failure mode in feature handlers — even if they don't explicitly say "Result". Use this skill whenever the user is reaching for `throw new ValidationException`, `throw new NotFoundException`, `throw new BusinessRuleException`, or similar. Use this skill from curriculum phase 4 onward. Before phase 4, this skill describes a future state — defer.
---

# Result pattern

## When this skill is in scope

- **Curriculum phase 4 and later.** Phase 4 introduces `Result<T>` with the first write endpoint. Before phase 4, throwing on errors is fine because no errors are possible — there are only reads of seeded data.
- After phase 4, *every* handler that can fail in a predictable way returns a `Result`.

If `.claude/state.yml` says we're at phase 0–3, suggest deferring the introduction. If we're past phase 4, this is the law.

## The principle

Errors come in two kinds:

1. **Expected failures**: validation, "not found", business rule violations, optimistic concurrency conflicts, unauthorized access. The handler's caller knows these can happen and has to react. These are *part of the contract*.
2. **Exceptional failures**: misconfigured connection strings, programmer bugs, OS-level errors, "the database is on fire". The handler's caller can't do anything useful. These are *not* part of the contract.

`Result<T>` carries kind 1. Exceptions carry kind 2. The mistake the curriculum guards against is using exceptions for kind 1.

## Why this matters

- **Honest signatures.** A handler that returns `ValueTask<HotelId>` lies if it might throw `ValidationException`. `ValueTask<Result<HotelId, Error>>` tells the truth.
- **Cheap.** Stack-unwinding is expensive; a `Result` is a struct on the stack.
- **Testable.** Asserting on a returned `Result` is straightforward. Asserting on a thrown exception requires either `Assert.Throws` (which couples the test to exception types) or a wrapper around production code (which adds noise).
- **Non-coupled.** A handler that throws `ValidationException` only works if some middleware up the stack catches it. Move the handler to a console app and it 500s on every validation failure. A handler that returns `Result` works anywhere.

## Canonical implementation

This is the implementation we use in this codebase. Put it in `Shared/Errors/`. Keep it small.

```csharp
// Shared/Errors/Error.cs
namespace <App>.Shared.Errors;

public sealed record Error(string Code, string Message)
{
    public static Error Validation(string message) => new("validation", message);
    public static Error NotFound(string what) => new("not_found", $"{what} not found.");
    public static Error Conflict(string message) => new("conflict", message);
    public static Error Unauthorized() => new("unauthorized", "Unauthorized.");
}
```

**Use `Result<T>` only.** Do not use `Result<T, TError>` — multiple type parameters force every call site to specify both, and 95% of cases are well served by the unified `Error(Code, Message)`. Two-type-param Result is a phase 9+ "advanced" option, gated on a real need (a handler producing a closed set of error variants the caller must pattern-match exhaustively).

```csharp
// Shared/Errors/Result.cs
namespace <App>.Shared.Errors;

public readonly record struct Result<T>
{
    private readonly T? _value;
    private readonly Error? _error;

    public bool IsSuccess => _error is null;
    public bool IsFailure => _error is not null;

    public T Value => IsSuccess
        ? _value!
        : throw new InvalidOperationException("Result has no value; check IsSuccess first.");

    public Error Error => IsFailure
        ? _error!
        : throw new InvalidOperationException("Result has no error; check IsFailure first.");

    private Result(T value) { _value = value; _error = null; }
    private Result(Error error) { _value = default; _error = error; }

    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(Error error) => new(error);

    public static implicit operator Result<T>(T value) => Success(value);
    public static implicit operator Result<T>(Error error) => Failure(error);
}
```

That's the whole thing for phase 4. Do not pre-build pattern-matching helpers, monadic combinators, or async extensions. Add them when a real call site asks for them.

## Mapping to HTTP at the endpoint

The handler returns `Result<T>`. The endpoint maps to `IResult`. The handler does not know about HTTP.

```csharp
// In a feature endpoint:
app.MapPost("/hotels", async (CreateHotelRequest req, CreateHotelHandler handler, CancellationToken ct) =>
{
    var result = await handler.Handle(req, ct);
    return result.IsSuccess
        ? Results.Created($"/hotels/{result.Value}", new { id = result.Value })
        : MapError(result.Error);
});

static IResult MapError(Error error) => error.Code switch
{
    "validation" => Results.BadRequest(new { error.Code, error.Message }),
    "not_found" => Results.NotFound(new { error.Code, error.Message }),
    "conflict"  => Results.Conflict(new { error.Code, error.Message }),
    "unauthorized" => Results.Unauthorized(),
    _ => Results.Problem(error.Message)
};
```

A small `Results.FromResult(...)` helper is fine once you have three or four endpoints repeating the mapping. Don't extract it for the first one.

## Common pitfalls

1. **"It's just a NotFoundException, that's not really control flow."** It is. Anything caught and translated to a return value is control flow.
2. **Using exceptions inside the handler "for cleaner code".** If the catch block returns a value, it's control flow.
3. **Returning `Result<T>` from infrastructure but throwing from handlers.** Pick one. We pick `Result<T>` from phase 4 onward, including in adapters that translate exceptions at the boundary.
4. **Importing OneOf, ErrorOr, FluentResults at phase 4.** The hand-rolled version above is ~30 lines. Take a dependency only when you can name what you'd lose by writing it yourself.
5. **Building a discriminated union of every possible error variant up front.** Add variants when their first call site needs them. Phase 4 needs validation; phase 5 adds NotFound; later phases add more.
6. **Using `Result<T, TError>` with a generic error.** Disallowed in this codebase before phase 9. The shared `Error(Code, Message)` shape handles 95% of cases without forcing every call site to specify two type parameters.

## What you don't add yet

- LINQ-style monadic combinators (`Bind`, `Map`, `Select`).
- Async extensions (`MapAsync`, `BindAsync`).
- A fluent error builder.
- Multiple error types per result (`Result<T, TError1, TError2>`).
- `OneOf` or any discriminated-union NuGet package.

Each of those has a real trigger. Wait for it.

## Quick checklist when reviewing or writing

- [ ] Handler signature is `ValueTask<Result<T>>` (or `Task<Result<T>>`).
- [ ] No `throw new XxxException` in feature code.
- [ ] No `try/catch` whose catch block returns a value or branches.
- [ ] Error type used is the project's `Error` (not a feature-local `XxxError` unless there's a real reason).
- [ ] HTTP mapping is at the endpoint, not the handler.
