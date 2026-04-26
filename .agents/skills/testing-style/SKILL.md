---
name: testing-style
description: xUnit + FluentAssertions conventions for this codebase — naming, structure, fakes vs mocks, and what to test at each phase. Use this skill whenever the user is writing tests, refactoring tests, or asks "how should I test X?". From phase 6 onward.
---

# Testing style

## Stack

- **xUnit** as the test framework.
- **FluentAssertions** for all assertions. No `Assert.Equal` in this codebase.
- Hand-rolled fakes by default. **NSubstitute** when a fake gets repetitive. No Moq.

This is a **phase 6+** skill. Phases 0–5 deliberately defer tests.

## Naming

- Test project: `<App>.Tests` next to `src/<App>`. Mirror the production folder structure.
- Test class: `{TypeUnderTest}Tests` — e.g. `CreateHotelHandlerTests`.
- Test method: `MethodOrScenario_Condition_Expected` — e.g. `Handle_WithEmptyName_ReturnsValidationError`.

## Structure

Arrange / Act / Assert with blank lines between sections. No comments labelling them — the structure speaks.

```csharp
public sealed class CreateHotelHandlerTests
{
    [Fact]
    public async Task Handle_WithEmptyName_ReturnsValidationError()
    {
        var repo = new FakeHotelRepository();
        var handler = new CreateHotelHandler(repo);
        var request = new CreateHotelRequest(Name: "", StarRating: 4);

        var result = await handler.Handle(request, CancellationToken.None);

        result.IsFailure.Should().BeTrue();
        result.Error.Code.Should().Be("validation");
    }
}
```

## What to test

- **Handler tests**: every branch of business logic. Validation rules, success path, not-found, conflicts.
- **One assertion concept per test.** Multiple `.Should()` calls about the same outcome are fine; tests that assert two unrelated things should be split.
- **Endpoint tests**: only if HTTP mapping is non-trivial. Don't re-test the handler through HTTP.
- **Adapter tests**: integration-style, against real infrastructure (real DB, real HTTP), in a separate `*.IntegrationTests` project. Slow; run on CI, not on every save.

## Fakes vs mocks

- **Fake** (hand-rolled implementation of the port): preferred. `FakeHotelRepository` storing in a `List<Hotel>` is 15 lines and reads obvious.
- **Mock** (NSubstitute `Substitute.For<T>()`): use when the test cares about *which methods were called with what arguments*, not just behavioral outcomes.

A test that mocks a repository to return a value and then asserts the handler returned that value is a tautology — use a fake.

## What you don't do

- `Thread.Sleep` in tests. Use `TimeProvider` (phase 9+) or design the code to be deterministic.
- A real `DbContext` in handler tests. That's the phase 6 anti-pattern that drove the port introduction.
- Shared mutable test state between tests. Each test constructs its own collaborators.
- `TheoryData<T>` for cases that aren't actually parameterized over the same code path.
- Inheriting from a `TestBase` with helpers — flat tests are easier to read than nested ones.

## Speed

Handler tests: **<100ms each**. If a handler test is slow, the handler is talking to real infrastructure — that means the port doesn't exist or isn't being faked.
