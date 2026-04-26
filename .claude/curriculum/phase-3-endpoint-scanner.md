# Phase 3 — Third feature, scanner pays for itself

**Trigger:** adding `GET /hotels/{id}` means a third explicit `XxxFeature.Map(app)` call. You feel it.

**Goal:** features register themselves; new ones just need to exist in the right folder.

**Build:**
- Create `Shared/Endpoints/IEndpoints.cs` — one method: `void Map(IEndpointRouteBuilder app);`.
- Each feature class implements `IEndpoints`. **The class is parameterless** — the scanner uses `Activator.CreateInstance(type)`, so any constructor parameter breaks discovery. DI for the handler happens in the endpoint method parameters, not the constructor.
- A small reflection-based scanner in `Program.cs` finds every `IEndpoints` implementer and calls `Map`.
- Add `GET /hotels/{id}`. **For now, when the hotel is missing, throw or return 500.** Yes, deliberately. We want to feel the wrongness in phase 5.

**Introduce:** the `IEndpoints` interface, reflection-based registration, the convention "every feature is a parameterless class implementing `IEndpoints`."

**Defer:**
- **`Result<T>`** — still deferred. The 500-on-missing is intentional pedagogy.
- **Validation, error mapping** — no inputs yet.
- **Tests** — soon. Not yet.

**Exit:** adding a fourth endpoint requires zero edits to `Program.cs`.
