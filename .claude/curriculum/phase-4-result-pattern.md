# Phase 4 — First write endpoint introduces `Result<T>`

**Trigger:** you need `POST /hotels`. Real input, real validation rules, real possibility of bad data.

**Goal:** validation failures return 400 cleanly, *without* exception-as-control-flow.

**Build (in this order — the order is the lesson):**

1. **Write it the wrong way first.** Throw `ValidationException`, catch in middleware, map to 400. Get it working. Then **stop and look at it.**
   - The handler depends on a global exception filter for correctness.
   - Tests need `Assert.Throws` or a wrapper — both awkward.
   - Stack-unwinding for predictable failures is wasteful.
   - The signature *lies*: it claims to return `HotelId`, but might throw.
2. **Refactor.** Introduce `Shared/Errors/Result.cs` and `Shared/Errors/Error.cs`. The canonical implementation is in the `result-pattern` skill — read it first.
3. The handler signature becomes `ValueTask<Result<HotelId>> Handle(...)`. The endpoint maps the result to `Results.Created(...)` or `Results.BadRequest(...)`.
4. Delete the exception type and the middleware.

**Standardization: use `Result<T>` everywhere, with one shared `Error(Code, Message)`.** Do **not** use `Result<T, TError>` — multiple type parameters force every call site to think about both. The unified `Error` covers ~95% of cases. Two-type-param `Result<T, TError>` is reserved for phase 9+ as an "advanced" option only when a handler genuinely produces a closed set of error variants the caller must pattern-match exhaustively.

**File layout:** endpoint and handler live in **separate files**. The endpoint maps HTTP only; the handler owns business logic.

```
Features/Hotels/CreateHotel/
├── CreateHotel.cs            # parameterless IEndpoints, maps HTTP only
├── CreateHotelHandler.cs     # business logic, returns Result<T>
└── CreateHotelRequest.cs     # request DTO
```

**Introduce:** `Result<T>`, request/response DTOs, validation as a value, the rule "errors are values from this point forward."

**Defer:**
- **Discriminated-union of all error variants** — only validation right now.
- **FluentValidation** — if manual validation is fewer than ~50 lines per feature, skip the dependency.
- **`IUnitOfWork`** — one aggregate, one `DbContext`, no need.
- **Repository port** — direct `DbContext` is *still* fine. The trigger for the port is test pain (phase 6).

**Exit:** `POST /hotels` returns 201 on valid input, 400 on invalid, with a structured error body. The handler has zero `throw` statements. The signature tells the truth.
