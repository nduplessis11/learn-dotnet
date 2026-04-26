---
name: result-error-handling
description: When to model failure as a Result<T> value vs throwing — canonical Result/Error shape, mapping to HTTP, what to actually throw. Use whenever writing or reviewing error handling, validation, not-found, conflict, or business-rule failures, or when someone reaches for ValidationException/NotFoundException.
---

# Result vs Exceptions

## Purpose
Decide when to model failure as a value (`Result<T>`) and when to throw. Apply consistently so the caller can branch on expected outcomes without try/catch and the runtime still surfaces real bugs.

## When to use
- Adding error handling to a handler, validator, domain method, or adapter.
- Reviewing code that throws `ValidationException`, `NotFoundException`, `BusinessRuleException`, etc.
- Designing how application failures map to HTTP responses.

## Core rules

### The rule
- **Expected outcomes → values.** Use `Result<T>` for validation, not-found, conflict, business-rule violations, optimistic concurrency.
- **Unexpected failures → exceptions.** Network blip, DB down, NRE in code that should be unreachable, programmer error.

If the caller would write a `try/catch` to *make a decision*, you wanted a `Result`.

### Result shape (canonical, simple)
```csharp
public readonly record struct Error(string Code, string Message, ErrorKind Kind = ErrorKind.Failure);

public enum ErrorKind { Validation, NotFound, Conflict, Unauthorized, Forbidden, Failure }

public readonly struct Result<T>
{
    public T Value { get; }
    public Error Error { get; }
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;

    private Result(T value) { Value = value; Error = default; IsSuccess = true; }
    private Result(Error error) { Value = default!; Error = error; IsSuccess = false; }

    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(Error error) => new(error);

    public static implicit operator Result<T>(T value) => Success(value);
    public static implicit operator Result<T>(Error error) => Failure(error);

    public TOut Match<TOut>(Func<T, TOut> ok, Func<Error, TOut> err)
        => IsSuccess ? ok(Value) : err(Error);
}
```

A non-generic `Result` (no value, just success/failure) is fine to add when needed.

### One type parameter, not two
- Stick to `Result<T>`. The `Error` carries a code/kind — that's enough for branching at the boundary.
- `Result<T, TError>` is rarely worth it; it pushes type ceremony onto every layer for marginal benefit. Don't introduce it without explicit justification (and only in larger systems).

### Mapping to HTTP
At the API boundary, map `Error.Kind` → status code:
- `Validation` → 400 (or 422 if the project distinguishes)
- `NotFound` → 404
- `Conflict` → 409
- `Unauthorized` → 401
- `Forbidden` → 403
- `Failure` → 500 (rarely — most generic failures should still be a more specific kind)

Use `ProblemDetails` with the `Error.Code` as `type` or as a custom field.

### When to actually throw
- `ArgumentNullException` on public boundary parameters that documented non-null.
- `InvalidOperationException` when a class is in a state where the called method makes no sense and the caller broke the contract.
- Genuine infrastructure failures (DB, network) — let them propagate; log at the boundary; map to a generic 500.

### Don't
- Don't throw `ValidationException`, `NotFoundException`, `BusinessRuleException`, `ConflictException`, etc. to control HTTP status.
- Don't `try/catch` at every layer to convert exceptions to results — it's noise. Throw at the source you control; return Results from your own code.
- Don't bury all errors in plain strings. Codes are for branching; messages are for humans.
- Don't create a giant Result hierarchy with subtypes per error kind.

### Tiny projects
For a 200-line CRUD API, full `Result<T>` infrastructure may be overkill. A nullable return + a couple of typed exceptions caught in middleware is fine. Match the tool to the size — see `architecture-selection`.

## Default approach
1. In domain factories and methods, return `Result<T>` for invariant violations.
2. In handlers, return `Result<T>`; aggregate errors from sub-calls.
3. In endpoints, `Match` on the result and produce the HTTP response.
4. Reserve `throw` for the genuinely exceptional.

## Anti-patterns to avoid
- Mixing throw-for-validation in some places and Result in others.
- Catching `Exception` to produce a Result.
- A `Result<T>` whose `Error` is just a `string`.
- Pattern-matching on `Error.Message` (assert on `Code`).
- Wrapping every method in Result, including methods that genuinely cannot fail.

## Output expectations
- Domain methods that can fail return `Result<T>` (or `Result`).
- Handlers return `Result<T>`.
- Endpoints `Match` to HTTP.
- Tests assert on `Error.Code`, not `Error.Message`.

## Small example
```csharp
public Result<Quantity> Decrease(int by)
{
    if (by < 0) return Error.Validation("quantity.negativeDecrement", "Decrement must be non-negative.");
    if (by > Value) return Error.Conflict("quantity.exceedsAvailable", "Cannot decrease below zero.");
    return new Quantity(Value - by);
}
```

## See also
- `dotnet-10-coding-style`
- `api-design`
- `clean-architecture-ddd`
- `testing-xunit-nsubstitute`
