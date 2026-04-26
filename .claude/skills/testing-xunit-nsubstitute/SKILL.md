---
name: testing-xunit-nsubstitute
description: xUnit + NSubstitute defaults for .NET 10 — what to test where (domain vs handlers vs endpoints vs adapters), naming, AAA structure, fakes vs mocks, TimeProvider, cancellation, idempotency. Use when writing or reviewing any test.
---

# Testing — xUnit + NSubstitute

## Purpose
Write tests that document behavior, catch regressions, and don't lock in implementation details. xUnit is the default runner; NSubstitute is the default mocking library.

## When to use
- Writing or reviewing any test in a .NET 10 project.
- Deciding what to test for a new feature.
- Asking "should this be a unit test, integration test, or no test?"

## Core rules

### Stack
- **xUnit** as the test runner.
- **FluentAssertions** for readability where idiomatic in the project.
- **NSubstitute** as the default mocking library.
- **Hand-rolled fakes** when a substitute is misleading (e.g. an in-memory store that mimics behavior, not just signatures).
- **Testcontainers** or a real local DB for integration tests; not the EF InMemory provider.

### What to test where
- **Domain types** (entities, value objects): test directly. No mocks. Cover happy path, invariants, invalid inputs, equality semantics.
- **Application/use-case handlers**: test with fakes/substitutes for ports. Cover:
  - successful path
  - validation failure
  - dependency failure (port returns error / throws)
  - cancellation propagation when meaningful
  - expected side effects (saved, dispatched, called)
- **API endpoints**: test request binding, status codes, response shape, error responses. Use `WebApplicationFactory` for integration-level coverage.
- **Adapters / infrastructure**: integration tests against the real thing (DB, HTTP) — clearly marked, opt-in.
- **Background jobs**: test the batch logic with fakes; cover happy path, partial failure, cancellation.

### Naming
Pick a convention and apply consistently. Common ones:
- `MethodUnderTest_State_ExpectedResult` — `Cancel_AlreadyCancelled_ReturnsConflict`.
- `Should_DoX_When_Y` — `Should_RaisePlacedEvent_When_OrderIsCreated`.

Test names should read as a sentence about behavior, not a paraphrase of the code.

### Structure
- Arrange / Act / Assert with blank lines between sections.
- One logical assertion per test (FluentAssertions chains are fine).
- Avoid shared mutable fixtures across tests; prefer per-test setup or builders.

### Mocks vs fakes
- **Substitute** when you only need to verify "was this called with X?" or stub a return.
- **Hand-rolled fake** when behavior matters (e.g. `InMemoryOrderRepository` that actually stores and retrieves) — readability beats yet-another-Substitute setup.
- Mock external **boundaries** (ports), not domain logic.

### Time
- Inject `TimeProvider`. Use `FakeTimeProvider` (Microsoft.Extensions.TimeProvider.Testing) in tests.
- Never assert against `DateTime.UtcNow` — flaky and meaningless.

### Cancellation
- For handlers that take `CancellationToken`, include at least one test that passes a cancelled token and asserts the right behavior.

### Idempotency
- For consumers/handlers expecting at-least-once delivery, write a test that calls twice and asserts the side effect happens once.

### Negative tests
- Validation failures, not-found, conflict, invalid-state — these are first-class behaviors and deserve tests.

### Integration tests
- Mark clearly (`[Trait("Category", "Integration")]` or a separate test project).
- Self-contained: start their own dependencies (testcontainers) or skip when env not present.
- Don't run by default in fast unit-test loops.

## Default approach
1. Write the simplest failing test that describes the behavior.
2. Implement until it passes.
3. Add negative cases.
4. Refactor only after green.

## Anti-patterns to avoid
- Testing private methods directly.
- Mocking a value object or entity.
- Asserting on log output as a behavior contract.
- Brittle assertions on exact error messages (assert on codes/types).
- "Test" that calls the method and asserts nothing.
- Massive fixture hierarchies that hide what each test actually depends on.
- Using EF InMemory for integration coverage — its query semantics differ from real providers.
- Comments like `// Arrange` adding no value over a blank line.

## Output expectations
- Tests are self-readable: glance at the name → know the behavior. Glance at the body → see input, action, expectation.
- One test class per type under test, mirroring the source layout.
- Build and pass under the project's normal CI commands.

## Small example
```csharp
public sealed class CancelSubscriptionHandlerTests
{
    private readonly InMemorySubscriptionRepository _subs = new();
    private readonly FakeTimeProvider _clock = new();
    private readonly CancelSubscriptionHandler _sut;

    public CancelSubscriptionHandlerTests()
    {
        _sut = new CancelSubscriptionHandler(_subs, _clock);
    }

    [Fact]
    public async Task Cancel_ActiveSubscription_MarksCancelledAndRaisesEvent()
    {
        var sub = Subscription.Start(new CustomerId(Guid.NewGuid()));
        _subs.Add(sub);

        var result = await _sut.HandleAsync(new CancelSubscription(sub.Id), CancellationToken.None);

        result.IsSuccess.Should().BeTrue();
        sub.Status.Should().Be(SubscriptionStatus.Cancelled);
        sub.DomainEvents.Should().ContainSingle(e => e is SubscriptionCancelled);
    }

    [Fact]
    public async Task Cancel_AlreadyCancelled_ReturnsConflict()
    {
        var sub = Subscription.Start(new CustomerId(Guid.NewGuid()));
        sub.Cancel();
        _subs.Add(sub);

        var result = await _sut.HandleAsync(new CancelSubscription(sub.Id), CancellationToken.None);

        result.IsSuccess.Should().BeFalse();
        result.Error.Code.Should().Be("subscription.alreadyCancelled");
    }
}
```

## See also
- `dotnet-10-coding-style`
- `result-error-handling`
- `clean-architecture-ddd`
- `integration-sync-background-jobs`
