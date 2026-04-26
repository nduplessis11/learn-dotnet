---
name: dotnet-10-coding-style
description: Everyday C# 14 / .NET 10 coding style — nullability, modern idioms, async/CancellationToken, immutability, DI, time/IDs, secrets. Use when writing, reviewing, or refactoring any C# in a .NET 10 project.
---

# .NET 10 / C# Coding Style

## Purpose
Encode the everyday code-style and language-feature defaults for .NET 10 / C# 14 codebases so that any agent (writing, reviewing, refactoring, mentoring) produces consistent, modern, readable code.

## When to use
- Writing or generating any C# code targeting .NET 10.
- Reviewing C# for style, idioms, or modernization.
- Mentoring on "what should this look like in current C#?".
- Refactoring older code (pre-.NET 8) toward current idioms.

## Core rules

### Language and toolchain
- Target `net10.0`. No multi-targeting unless the project is a library that demonstrably needs it.
- `Nullable` = `enable`. `ImplicitUsings` = `enable`. `TreatWarningsAsErrors` strongly preferred.
- File-scoped namespaces. One public type per file. Filename matches the type.

### Nullability
- Treat `?` as a real type signal. Never silence a warning with `!` to "make it compile" — fix the model.
- Public APIs: prefer non-nullable parameters and return types; let the contract say what it means.
- Use `ArgumentNullException.ThrowIfNull(x)` at public boundaries when a non-nullable reference comes in from outside-trust code.
- `required` for non-nullable invariants on records/DTOs that have no constructor.

### Modern C# idioms (use when natural — never cargo-cult)
- Primary constructors for DI-only types: `public sealed class Foo(IBar bar)`.
- Old-style constructors when initialization logic is non-trivial — primary constructors are not always clearer.
- Records and `record struct` for value-like data. Use `readonly record struct` for small immutables.
- Collection expressions: `[1, 2, 3]`, `[..first, ..second]`.
- Pattern matching and switch expressions over chains of `if/else if` when shape-checking.
- `is not null`, `is { Prop: var x }` over `!= null` and casts.
- Target-typed `new()` only when the type is unambiguous on the right side.
- Raw string literals for embedded SQL/JSON/HTML.

### Async
- `async`/`await` end-to-end. No `.Result`, `.Wait()`, `GetAwaiter().GetResult()` in normal code paths.
- `CancellationToken ct` as the **last** parameter on every async method that does I/O.
- Don't fake-async (`Task.FromResult`) just to satisfy a signature unless the interface forces it.
- `ConfigureAwait(false)` only in **library** code that may be consumed from sync contexts. Do not sprinkle it through ASP.NET request pipelines — there's no captured SynchronizationContext.
- `ValueTask` only for hot paths with measured allocation pressure.

### Immutability and types
- Prefer `sealed` on classes by default. Unseal when there's a designed extension point.
- Prefer `internal` for implementation details. Only `public` when the type is part of the package/project public surface.
- Prefer `readonly` fields and `init` setters.
- Small immutable value objects for domain concepts with rules (e.g. `Email`, `Money`, `OrderNumber`). See `clean-architecture-ddd`.

### Time, IDs, ranges
- `TimeProvider` over `DateTime.UtcNow` whenever time matters for tests or logic.
- `DateOnly`/`TimeOnly` over `DateTime` for date-only or time-of-day concepts.
- `Guid.CreateVersion7()` (.NET 9+) for sortable IDs when you control generation.

### Collections and LINQ
- Return `IReadOnlyList<T>` / `IReadOnlyCollection<T>` from public APIs that don't intend to be mutated.
- Don't expose `List<T>` if callers shouldn't `.Add`.
- Avoid multiple enumeration of `IEnumerable<T>` — materialize once with `ToList()` if you'll iterate twice.

### Errors and exceptions
- See `result-error-handling`. Briefly: exceptions are exceptional; expected outcomes are values.

### DI and configuration
- Constructor injection. No service locators, no `IServiceProvider.GetService<T>()` from inside business code.
- Configuration via `IOptions<T>` / `IOptionsSnapshot<T>` / `IOptionsMonitor<T>` — not by reaching into `IConfiguration` from inside handlers.
- Never put secrets in source, `appsettings.json`, or `launchSettings.json`. Use user secrets, environment variables, or a secret manager.

## Default approach
1. Write the simplest code that expresses intent.
2. Reach for a modern feature only when it makes the code clearer — not because it is new.
3. Keep public surface area minimal. Add `public` deliberately.
4. Make invalid states unrepresentable; validate at construction and at boundaries.

## Anti-patterns to avoid
- `var` everywhere when the right-hand side does not name the type (e.g. `var x = GetThing();` where `GetThing` returns something unobvious).
- `null!` to silence nullable warnings.
- Catching `Exception` to "log and continue" without a real recovery path.
- Async void (except event handlers).
- Static singletons holding mutable state.
- Reflection or dynamic where a switch / interface would do.
- Big `using static` lists that obscure where members come from.

## Output expectations
- Code blocks compile under nullable-enabled, warnings-as-errors.
- Each file: one public type, file-scoped namespace, ordered usings (System first), no dead `using`s.
- No trailing TODOs in core logic.

## Small example
```csharp
namespace Billing.Invoicing;

public sealed class IssueInvoiceHandler(IInvoiceStore store, TimeProvider clock)
{
    public async Task<Result<InvoiceId>> HandleAsync(IssueInvoice cmd, CancellationToken ct)
    {
        var invoice = Invoice.Create(cmd.CustomerId, cmd.Lines, clock.GetUtcNow());
        if (invoice.IsFailure) return invoice.Error;

        await store.SaveAsync(invoice.Value, ct);
        return invoice.Value.Id;
    }
}
```

## See also
- `result-error-handling`
- `clean-architecture-ddd`
- `testing-xunit-nsubstitute`
