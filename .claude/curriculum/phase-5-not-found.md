# Phase 5 — Not-found grows the Result type

**Trigger:** `GET /hotels/{id}` is still 500ing on missing IDs from phase 3. You now have `Result<T>`. Fix it.

**Goal:** `GET /hotels/{id}` returns 404, not 500. The handler doesn't throw.

**Build:**
- Add a `NotFound` factory on the shared `Error` type (`Error.NotFound("Hotel")`).
- Refactor `GetHotelById` handler to return `Result<Hotel>`.
- Update the endpoint to switch on `error.Code` to map `not_found` → 404, otherwise → 200.

**Introduce:** error codes as the discriminator, the rule "error codes are part of the public contract of the handler."

**Defer:**
- **A `Result<T>` library (OneOf, ErrorOr, FluentResults)** — your hand-rolled version is fine until it isn't.
- **`Result<T, TError>`** — still deferred; `Result<T>` + shared `Error` is enough.

**Exit:** every endpoint returns appropriate HTTP status codes. No `throw new XxxException` exists in feature code. The reviewer blocks new ones from now on.
