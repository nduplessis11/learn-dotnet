---
name: integration-sync-background-jobs
description: Reliable sync/integration workflows — DB-backed queues/outboxes, triggers, BackgroundService, batching, idempotency, retries, queue metrics. Use when designing a sync between systems, building a worker, or debugging a queue that's "falling behind".
---

# Integration, Sync & Background Jobs

## Purpose
Build reliable sync/integration workflows: database-backed queues, scheduled syncs, vendor adapters, retries, idempotency, and observable backpressure.

## When to use
- Designing a sync between two systems (e.g. internal store ↔ vendor).
- Adding a database-backed outbox/queue.
- Writing a `BackgroundService` or scheduled worker.
- Reviewing a sync that's "falling behind."

## Core rules

### Database-backed queues / outboxes
A useful queue table exposes:
- A **stable queue identity** (`bigint` PK or sortable GUID).
- **Entity name/type** — what kind of thing this row refers to.
- **Record key** — the source-of-truth identifier.
- **Operation type** — `Create | Update | Delete` (or domain-specific verbs).
- **Created at** (UTC).
- **Attempt count** and **last error** (nullable) for retry diagnostics.
- A dedicated **schema** (e.g. `sync.OutboundQueue`) — clear ownership, easy permissions.

Processing rules:
- Process in **batches** (e.g. 100–1000 rows). Order by queue identity ascending.
- **Tolerate duplicates**: the consumer fetches current state before writing downstream — don't trust the queued snapshot, fetch fresh.
- Mark complete (delete or `processed_at`) **only after** the downstream write succeeds.
- Retries: exponential backoff with a jitter, capped attempts before parking the row.
- Dead-letter / parking lot for rows that exceed retries — don't loop forever.
- Use `SELECT ... FOR UPDATE SKIP LOCKED` (Postgres) / `READPAST` (SQL Server) when multiple workers consume the same queue.

### Triggers (when used to feed a queue)
- Keep them **minimal** — insert one row per change, nothing more.
- Don't put business decisions in triggers.
- Handle **multi-row** ops correctly (the `inserted`/`deleted` pseudo-tables can have any number of rows).
- Don't assume one row per trigger execution.
- For change-column diagnostics:
  - Allow **nullable** changed-columns for CREATE/DELETE (no comparison possible).
  - Compute changed columns only for UPDATE.
  - Prefer **JSON output** when downstream needs to group/filter by changed field.
  - Don't hardcode business conclusions ("if column X changed, then status is Y") — capture the fact, let the consumer decide.

### Scheduled jobs / `BackgroundService`
- Use the .NET hosted services API (`BackgroundService` / `IHostedService`).
- Resolve scoped services per iteration (`IServiceScopeFactory.CreateScope()`); don't capture a `DbContext` for the lifetime of the service.
- Honor the stopping token: pass it down to every async call.
- Catch and log per-iteration exceptions; do not let one bad batch crash the host.
- Backoff on persistent failure; don't hot-loop.
- Make the loop interval configurable (`IOptions<T>`).

### Idempotency and retries
- Every consumer must be safe to call twice. Use idempotency keys, source IDs, or natural keys.
- "At-least-once" delivery is the default. Plan for it.
- Retry transient failures (network, 5xx, lock conflicts). Don't retry validation/contract failures.

### External calls
- Use `IHttpClientFactory`. Configure resilience (timeout, retry, circuit breaker) via Polly / `Microsoft.Extensions.Http.Resilience`.
- Set realistic per-call **timeouts** — don't inherit infinite defaults.
- Keep vendor DTOs in the adapter; map to internal/domain types at the boundary.

### Metrics for queues / sync
Expose at minimum:
- **records added per minute** (producer rate)
- **records processed per minute** (consumer rate)
- **queue depth**
- **oldest unprocessed age**
- **retry count** / **failure count**

A queue growing faster than it's processed is **consumer lag / backpressure** — surface it as a real signal, not a vibe.

## Default approach
1. Define the queue schema and ownership.
2. Make the producer trivial (trigger / outbox insert in the same transaction).
3. Write a consumer that's idempotent and batch-aware.
4. Instrument from day one — metrics + structured logs.
5. Test with duplicates, with cancellation, with downstream failures.

## Anti-patterns to avoid
- Trusting queued payloads as the truth instead of refetching current state.
- One queue row per trigger execution (breaks on bulk updates).
- Triggers full of `IF/ELSE` business logic.
- Background services that swallow all exceptions silently.
- Holding a `DbContext` for the worker's lifetime.
- "Just delete and re-insert" sync strategies that lose history without thinking about consequences.
- Retries with no backoff and no max attempts.
- No observability at all — discovering the queue is broken via user complaints.

## Output expectations
- Queue table DDL with explicit columns and indexes (queue id, processed flag, created_at).
- Worker class registered as `BackgroundService` with config bound via `IOptions<T>`.
- Tests covering: happy path, duplicate, downstream failure + retry, cancellation.
- Metrics names documented.

## Small example — worker skeleton
```csharp
public sealed class OutboxWorker(
    IServiceScopeFactory scopes,
    IOptionsMonitor<OutboxOptions> options,
    ILogger<OutboxWorker> log,
    TimeProvider clock) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await using var scope = scopes.CreateAsyncScope();
                var processor = scope.ServiceProvider.GetRequiredService<OutboxBatchProcessor>();
                var processed = await processor.ProcessBatchAsync(options.CurrentValue.BatchSize, stoppingToken);
                if (processed == 0)
                    await Task.Delay(options.CurrentValue.IdleDelay, clock, stoppingToken);
            }
            catch (OperationCanceledException) { }
            catch (Exception ex)
            {
                log.LogError(ex, "Outbox batch failed");
                await Task.Delay(TimeSpan.FromSeconds(5), clock, stoppingToken);
            }
        }
    }
}
```

## See also
- `logging-observability`
- `testing-xunit-nsubstitute`
- `result-error-handling`
- `persistence-ef-core`
