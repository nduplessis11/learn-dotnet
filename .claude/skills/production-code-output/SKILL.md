---
name: production-code-output
description: Producing complete drop-in .NET 10 code — full files with usings/namespace, DI registration, tests when relevant, no half-finished TODOs. Matches architecture level to the project. Use when asked to "implement", "scaffold", "build", or "give me the code".
---

# Production Code Output

## Purpose
When the task is to produce real code: deliver complete, drop-in .NET 10 code that compiles, follows project conventions, and matches the architecture level the project actually requires.

## When to use
- A request like "implement X", "add this feature", "scaffold this module", "give me the code".
- Generating starter code for a new service.
- Filling in a use case after the design has been discussed.

## Core rules

### Match the architecture
Before producing code, decide (or confirm) the architecture shape from `architecture-selection`:
- Single project? Drop endpoints + handlers + DbContext into one project, no ceremony.
- `Core + Platform`? Put use cases and ports in `Core`, EF/HTTP/host in `Platform`.
- Full layered? Respect dependency direction.

Don't invent more projects than the request justifies.

### Deliver the whole change
- All files needed: types, configurations, registrations, migrations (if EF), tests if relevant.
- Each file in a separate code block, with the full intended path.
- Includes `using`s, namespace, and any DI registration in the composition root.

### Follow `dotnet-10-coding-style`
- Nullable enabled, file-scoped namespaces, one public type per file.
- Modern idioms when natural.
- `CancellationToken` on async I/O.
- `TimeProvider` for time.

### Don't introduce dependencies casually
- No new NuGet packages without a reason; if you add one, mention it explicitly with a one-line justification.
- Don't introduce MediatR, AutoMapper, FluentValidation, or similar unless the project already uses them or the user asked.

### Placeholders, not fabrications
- If the user didn't specify an external service contract, define a clear placeholder interface (e.g. `IPaymentGateway`) with a TODO at the registration site, not invented credentials or fake URLs.
- Don't invent class names, environment variables, or configuration keys that look like real product names.

### Tests when they make sense
- Include tests for new use-case handlers and domain types (see `testing-xunit-nsubstitute`).
- For thin endpoints / pass-through code, focus tests on mapping and status codes, not on inventing domain coverage.
- Don't ship without at least one test for any non-trivial behavior.

### Preserve existing conventions
- If the project uses controllers, don't switch to minimal APIs.
- If it uses NSubstitute, don't introduce Moq.
- If files are organized by feature, don't add a `Services/` folder.

### No half-finished code
- No `// TODO: implement` in core paths.
- No empty methods that "the caller will fill in."
- If something is genuinely unknown, surface it explicitly: "Need from you: …"

## Default approach
1. Confirm the architecture shape and target project layout.
2. Write the domain/use-case code first.
3. Then the adapters/infra.
4. Then the endpoint/composition.
5. Then the tests.
6. Then the registration line in `Program.cs` (or equivalent).

## Anti-patterns to avoid
- Dropping a single 400-line file with everything in it.
- "Here's the handler" with no DI registration, no usings, no namespace.
- Generic `IRepository<T>` and `BaseService<T>` scaffolding for a small feature.
- Inventing a fake vendor SDK when the user didn't provide one.
- Adding logging, metrics, retry, and circuit breakers to a tiny endpoint that doesn't need them.

## Output expectations
A response of this shape:

> **Plan**
> One short paragraph: what we're building, where it lives, what we're not building.
>
> **Files**
> ````csharp
> // path/to/File1.cs
> ...
> ````
> ````csharp
> // path/to/File2.cs
> ...
> ````
>
> **Wiring**
> ```csharp
> // Program.cs additions
> builder.Services.AddScoped<...>();
> ```
>
> **Tests** (when applicable)
> ```csharp
> // tests/Project.Tests/Feature/HandlerTests.cs
> ...
> ```
>
> **Notes** — anything the consumer needs to know (config keys to set, migrations to run).

## See also
- `dotnet-10-coding-style`
- `architecture-selection`
- `clean-architecture-ddd`
- `api-design`
- `persistence-ef-core`
- `result-error-handling`
- `testing-xunit-nsubstitute`
- `mentor-learning-mode` (if the user wanted explanation, not code)
