---
name: logging-observability
description: Structured logging, log levels, secret redaction, useful context, Serilog patterns, OpenTelemetry/metrics for .NET 10 services and background workers. Use when adding logs/metrics, reviewing observability, or debugging production behavior.
---

# Logging & Observability

## Purpose
Make .NET 10 services observable: structured logs that explain what happened, metrics that show whether the system is healthy, and traces that connect work across boundaries.

## When to use
- Adding logging to a new feature, handler, or worker.
- Reviewing logs for noise, missing context, or secret leakage.
- Setting up a service's observability story (Serilog, OpenTelemetry, metrics).
- Debugging production behavior.

## Core rules

### Logs vs metrics vs traces
- **Logs** explain what happened — discrete events with context.
- **Metrics** show whether the system is healthy — rates, counts, latencies, backlogs, error rates.
- **Traces** connect work across boundaries — request → handler → DB → vendor.

A "log every metric" approach floods storage and tells you nothing. Use the right tool.

### Structured logging
- Use **message templates** — never string interpolation, never concatenation.
  - `log.LogInformation("Order {OrderId} placed by {CustomerId}", orderId, customerId);` ✅
  - `log.LogInformation($"Order {orderId} placed");` ❌
- Properties should be named consistently across the codebase (`OrderId`, not `id` here and `order_id` there).
- Include useful context: correlation/trace IDs, operation names, entity identifiers, counts, elapsed time.
- For background jobs, log per batch: batch size, processed count, success/failure count, elapsed time, queue depth.

### Log levels
- `Trace` — diagnostics during dev only.
- `Debug` — detailed flow, off in prod by default.
- `Information` — normal operations worth knowing about (request handled, batch processed).
- `Warning` — something unexpected but recovered.
- `Error` — operation failed.
- `Critical` — service-level failure that needs immediate attention.

Don't log every successful method call. Don't log nothing.

### Never log
- Secrets, tokens, API keys, connection strings.
- Passwords, in any form, hashed or not.
- PII unless your audit policy explicitly requires it (and then redact).
- Full request bodies on auth/payment endpoints.

If a property might contain sensitive data, redact it with a destructuring policy, not "I'll remember to be careful."

### Serilog patterns (when used)
- Configure sinks in code or `appsettings`. Sinks are deployment concerns.
- Use enrichers for `Application`, `Environment`, `MachineName`, trace IDs.
- A shared logging library may set sinks/enrichers; the consuming app controls minimum levels and source-context overrides.
- Use `LogContext.PushProperty` (or `BeginScope`) for per-request/per-batch context.

### OpenTelemetry / metrics
- Use `System.Diagnostics.Metrics` (`Meter`, `Counter<T>`, `Histogram<T>`) for cross-platform metrics.
- Emit metrics at meaningful boundaries: request start/end, queue add/process, downstream call success/failure/latency.
- Use OpenTelemetry for traces — incoming HTTP, outgoing HTTP, DB calls.
- Propagate `traceparent` across vendor calls so traces connect.

### Useful metrics for sync/queue workloads
- `queue.records_added_per_minute`
- `queue.records_processed_per_minute`
- `queue.depth`
- `queue.oldest_unprocessed_age_seconds`
- `worker.batch_processed_count`
- `worker.batch_failure_count`
- `vendor.http.request.duration` (with success label)

## Default approach
1. Add a `Meter` and a `Logger<T>` per feature/worker.
2. Log at each meaningful boundary with structured properties.
3. Emit a metric for any rate/latency you'd want during an incident.
4. Verify in dev that logs include trace IDs and that secrets aren't leaking.

## Anti-patterns to avoid
- `log.LogInformation($"...")` (interpolated).
- Generic catch-and-log without context.
- Logging the entire request object.
- Counting things via log queries instead of metrics.
- Inconsistent property names (`UserId` vs `userId` vs `user_id`).
- Sampling everything, including errors.
- Trace logs left enabled in production.

## Output expectations
- Per feature: `Meter` named after the feature, a logger, and structured templates.
- Background workers log per-batch with elapsed and counts.
- A short README/doc note listing the metrics the service exposes and what they mean.

## Small example
```csharp
public sealed class OutboxBatchProcessor(
    IOutboxStore store,
    IDownstreamWriter writer,
    ILogger<OutboxBatchProcessor> log,
    Meter meter)
{
    private readonly Counter<long> _processed = meter.CreateCounter<long>("outbox.batch.processed");
    private readonly Counter<long> _failed    = meter.CreateCounter<long>("outbox.batch.failed");
    private readonly Histogram<double> _duration = meter.CreateHistogram<double>("outbox.batch.duration_ms");

    public async Task<int> ProcessBatchAsync(int batchSize, CancellationToken ct)
    {
        var sw = ValueStopwatch.StartNew();
        var rows = await store.LeaseBatchAsync(batchSize, ct);
        log.LogInformation("Outbox batch leased {Count} rows", rows.Count);

        int ok = 0, failed = 0;
        foreach (var row in rows)
        {
            try { await writer.WriteAsync(row, ct); ok++; }
            catch (Exception ex)
            {
                failed++;
                log.LogWarning(ex, "Outbox row {RowId} failed (attempt {Attempt})", row.Id, row.Attempts + 1);
            }
        }

        await store.MarkResultsAsync(rows, ct);

        _processed.Add(ok);
        _failed.Add(failed);
        _duration.Record(sw.GetElapsedTime().TotalMilliseconds);

        log.LogInformation("Outbox batch done: {Ok} ok, {Failed} failed in {Elapsed}ms", ok, failed, sw.GetElapsedTime().TotalMilliseconds);
        return rows.Count;
    }
}
```

## See also
- `integration-sync-background-jobs`
- `dotnet-10-coding-style`
- `code-review`
