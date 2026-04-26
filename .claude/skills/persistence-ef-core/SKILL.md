---
name: persistence-ef-core
description: EF Core 10 placement and patterns — repository vs datastore vs direct DbContext, configurations, queries (no lazy load, projections, no N+1), migrations, concurrency. Use when adding/changing data access or reviewing EF code.
---

# Persistence & EF Core

## Purpose
Use EF Core 10 effectively without letting it leak into the domain or invent ceremony around CRUD.

## When to use
- Adding a new entity, DbContext, migration, or query.
- Reviewing data-access code for boundary leakage, N+1, or accidental complexity.
- Deciding whether to introduce a repository, a datastore, or just call EF directly.

## Core rules

### Where EF lives
- In **Infrastructure/Platform** when the solution has a layered shape (see `architecture-selection`).
- In the only project when the solution is intentionally a single project — that's fine; don't fake a layer just to "isolate EF."
- Domain projects, when they exist, must have **no** EF reference.

### Repositories vs. datastores vs. direct EF
- **Repository** — for aggregates that own invariants. Returns whole aggregates. Methods speak the domain.
- **DataStore** — for read projections, integration records, raw vendor payloads. Generic over `<TModel, TRaw>` is acceptable; keep names explicit.
- **Direct DbContext use** — fine in handlers when there is no domain logic to protect (CRUD, admin, reporting).
- See `data-access-boundaries` skill for the decision flow.

### Modelling
- Configure mappings explicitly via `IEntityTypeConfiguration<T>` when the model is non-trivial. Avoid relying on convention magic for non-trivial schemas.
- Owned types (`OwnsOne`/`OwnsMany`) for value objects — `Money`, `Address`, etc.
- Private parameterless constructor only when EF requires it; pair with a `Rehydrate` factory if the domain needs construction-time rules skipped.
- Keep navigation properties minimal — don't model relationships you don't traverse.

### Querying
- **Disable lazy loading.** Explicit `.Include`s only.
- Watch for **N+1**: anytime you `foreach` over a result and call another query inside, you have an N+1.
- Prefer **projections** (`.Select(x => new ReadModel { ... })`) for read paths — don't materialize entities you'll never mutate.
- `AsNoTracking()` for read-only paths.
- `AsSplitQuery()` for large `Include` graphs that explode rows.
- Compile queries only after profiling shows query compilation is the bottleneck.

### Saving
- One `SaveChangesAsync` per use case unless you have a reason for multiple.
- Wrap multi-step writes in an explicit transaction when consistency requires it.
- Use **optimistic concurrency** (`xmin`/`rowversion`) for entities with concurrent writers. Surface `DbUpdateConcurrencyException` as a `Result` conflict at the handler boundary.
- Don't swallow `DbUpdateException`. Let it bubble to logging; map to a stable error code at the boundary.

### Migrations
- One migration per logical change. Review the SQL diff before committing.
- Don't edit applied migrations; add a new one.
- Name migrations after the change: `AddInvoiceTotalsIndex`, not `Update1`.
- Keep destructive operations (drop column, rename) deliberate; consider expand → migrate data → contract for live systems.

### Connection / lifetime
- `DbContext` is **scoped**. Don't hold one in a singleton.
- For background workers, create a scope per unit of work.
- Don't share a `DbContext` across threads.

### Performance
- Indexes are part of the model. Define them when you define the query.
- Don't hide expensive calls behind innocent-looking properties (a "computed" property that triggers a query).
- Bulk operations (`ExecuteUpdateAsync`, `ExecuteDeleteAsync`) for large set-based mutations; they bypass change tracking — be deliberate.

## Default approach
1. Decide: domain aggregate, projection, or raw record? → Repository / DataStore / direct EF.
2. Write the query you actually need; don't generalize.
3. Add the index when you write the query.
4. Test against a real database (or testcontainers) for non-trivial queries — InMemory provider lies about query semantics.

## Anti-patterns to avoid
- `IGenericRepository<T>` over every entity.
- Lazy loading enabled by default.
- Materializing an entity to read one column.
- Iterating a collection and querying inside the loop (N+1).
- EF entity types decorated with `[JsonPropertyName]` and returned from endpoints.
- Putting business rules in `OnSaveChanges` overrides.
- Using the EF InMemory provider as your "integration" test surface.

## Output expectations
- Configurations in their own files (`OrderConfiguration : IEntityTypeConfiguration<Order>`).
- Migrations checked in with descriptive names.
- Queries tested against a real provider for anything non-trivial.

## Small example
```csharp
public sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");
        builder.HasKey(o => o.Id);

        builder.Property(o => o.Id)
            .HasConversion(id => id.Value, value => new OrderId(value));

        builder.OwnsOne(o => o.Total, money =>
        {
            money.Property(m => m.Amount).HasColumnName("total_amount");
            money.Property(m => m.Currency).HasColumnName("total_currency").HasMaxLength(3);
        });

        builder.Property(o => o.Status)
            .HasConversion<string>()
            .HasMaxLength(32);

        builder.Property<uint>("xmin").IsRowVersion();

        builder.HasIndex(o => o.CustomerId);
    }
}
```

## See also
- `clean-architecture-ddd`
- `architecture-selection`
- `data-access-boundaries` (project skill)
- `testing-xunit-nsubstitute`
