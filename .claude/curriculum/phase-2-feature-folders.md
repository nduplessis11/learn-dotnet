# Phase 2 — Second feature reveals folder structure

**Trigger:** adding `GET /hotels/search?location=...` and `Program.cs` is starting to clutter.

**Goal:** two endpoints work; `Program.cs` doesn't grow linearly with features.

**Build:**
- Move `Hotel.cs` to `Features/Hotels/Hotel.cs`.
- Create `Features/Hotels/ListHotels/ListHotels.cs` — endpoint definition + handler logic in one file.
- Create `Features/Hotels/SearchHotels/SearchHotels.cs` — same shape.
- Each feature exposes a static `Map(IEndpointRouteBuilder app)` method.
- `Program.cs` calls each feature's `Map` explicitly: `ListHotels.Map(app); SearchHotels.Map(app);`.

**Introduce:** feature folders, the convention "one file per feature, named after the use case," `Hotel.cs` as a context-shared entity (shared *within* `Features/Hotels/`, not globally).

**Defer:**
- **Auto-discovery / `IEndpoints` scanner** — explicit registration with two features is fine. Wait for the third call to feel awkward. Trigger is *"I'm tired of typing this,"* not *"the textbook says use reflection."*
- **`Result<T>`**, **repository**, **tests** — still deferred.

**Exit:** two endpoints work. `Program.cs` is short and readable; each feature lives in its own folder.
