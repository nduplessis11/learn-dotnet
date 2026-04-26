---
name: options-pattern
description: When and how to use the .NET options pattern (`IOptions<T>`, `IOptionsSnapshot<T>`, `IOptionsMonitor<T>`) in this codebase. Use this skill when configuration values cluster (3+ related settings, or a service needs a typed config snapshot), or when the user is reaching for `IConfiguration["Section:Key"]` directly inside a handler.
---

# Options pattern

## When to use

- **3+ related settings** belong together (`SmtpHost`, `SmtpPort`, `SmtpUser`, `SmtpPassword`).
- A handler or service needs a **typed snapshot** of config it shouldn't re-read on every call.
- Config might **change at runtime** (then `IOptionsMonitor<T>`).

**Don't use** for one-off scalars. `IConfiguration.GetValue<int>("MaxRetries")` at composition root is fine for a single value used once.

This is a **phase 9+** abstraction. Before that, inline `IConfiguration` reads in `Program.cs` are fine.

## Shape

```csharp
// Shared/Configuration/SmtpOptions.cs
public sealed class SmtpOptions
{
    public const string SectionName = "Smtp";
    public required string Host { get; init; }
    public int Port { get; init; } = 25;
    public required string User { get; init; }
    public required string Password { get; init; }
}
```

```csharp
// Program.cs
builder.Services
    .AddOptions<SmtpOptions>()
    .Bind(builder.Configuration.GetSection(SmtpOptions.SectionName))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

```csharp
// Adapter (NOT a handler — handlers don't read config)
public sealed class SmtpEmailGateway(IOptions<SmtpOptions> options) : IEmailGateway
{
    private readonly SmtpOptions _opts = options.Value;
    // ...
}
```

## Which interface

- `IOptions<T>` — singleton snapshot at startup. Default. Use this 95% of the time.
- `IOptionsSnapshot<T>` — re-resolved per request scope. Use only if config is reloaded mid-process and per-request consistency matters.
- `IOptionsMonitor<T>` — push-style updates. Use only for long-lived singletons that need to react to config changes.

## What you don't add

- A `ConfigurationManager` / `Settings` god class.
- `IOptions<T>` injected into handlers — that's a leak. Handlers depend on the *adapter* (e.g. `IEmailGateway`), and the adapter reads options.
- Multiple options classes for the same logical config section.
- `IOptions<T>` for values you read exactly once at startup — use direct `Configuration.GetValue` instead.

## Validation

Prefer `[Required]`, `[Range]`, etc. on the options class plus `.ValidateDataAnnotations().ValidateOnStart()`. Fail fast at boot, not on first request.
