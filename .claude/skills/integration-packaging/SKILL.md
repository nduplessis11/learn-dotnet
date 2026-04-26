---
name: integration-packaging
description: NuGet/package strategy, central package management, shared library policy, SemVer, configuration via IOptions, and secrets hygiene. Use when setting up a new solution, adding dependencies, deciding to publish a shared library, or reviewing config and secret handling.
---

# Integration & Packaging

## Purpose
Manage NuGet dependencies, shared packages, and configuration in a way that scales across multiple .NET 10 projects without sprawl or secret leakage.

## When to use
- Setting up a new solution.
- Adding a new package or external dependency.
- Deciding whether to publish a shared library.
- Reviewing config and secret handling.

## Core rules

### Central package management
- Use `Directory.Packages.props` at the repo root for any solution with more than one project. Pin versions centrally.
- Use `Directory.Build.props` for solution-wide MSBuild settings (`TargetFramework`, `LangVersion`, `Nullable`, `TreatWarningsAsErrors`, analyzers).
- Use `global.json` to pin the SDK version when the team needs determinism.

### When to publish a shared library
**Yes:**
- Two or more services consume the same contracts/events.
- A logging/HTTP/auth helper has stabilized and is genuinely reused.
- A team needs versioned releases of an integration contract.

**No:**
- Speculative reuse ("we might want this later").
- Internal helpers that only one service uses.
- Code that is still finding its shape.

### Versioning shared packages
- **SemVer.** `MAJOR.MINOR.PATCH`.
- Breaking changes bump MAJOR.
- New backwards-compatible features bump MINOR.
- Bug fixes bump PATCH.
- Pre-release: `-preview.N`, `-rc.N`. Don't ship un-suffixed versions from feature branches.
- Tag releases in source control to match the package version.

### Library design (don't dictate consumer policy)
A library that is consumed by many apps:
- May ship sinks, enrichers, default behaviors.
- Should let the consumer override **levels, filters, registration, and policies**.
- Shouldn't force application-specific opinions (e.g. log level minimums, retry counts) on every consumer.

Example: a logging library can configure Serilog sinks and base enrichers; the application controls minimum levels and source-context overrides via configuration.

### Configuration
- Use the .NET configuration model: `appsettings.json` → `appsettings.{Environment}.json` → environment variables → command-line.
- Use `IOptions<T>` / `IOptionsSnapshot<T>` / `IOptionsMonitor<T>` to bind sections to typed records.
- Validate configuration at startup (`ValidateDataAnnotations().ValidateOnStart()`).
- For local development: **user secrets**, environment variables, or local-only ignored files.
- For non-local: environment variables, key vaults, or your platform's secret manager.

### Secrets — non-negotiable
- **Never** commit secrets to source — not in `appsettings.json`, not in `launchSettings.json`, not in code, not in tests.
- **Never** log secrets, tokens, connection strings, or PII. See `logging-observability`.
- Connection strings with embedded credentials belong in env vars or a secret manager.
- Rotate compromised secrets; don't merely remove them from history.
- Use `.gitignore` and a secret-scan tool; assume contributors will sometimes paste a key by accident.

### Messaging / queue infrastructure
- Choose deliberately. Don't introduce Kafka, RabbitMQ, Service Bus, etc. unless an actual requirement justifies it.
- Strongly typed messages. See `contracts-published-language`.
- Prefer **conventions** (envelope, naming, versioning) over a single monolithic central schema every domain must conform to.

### Distributed infrastructure
- Don't introduce service discovery, sidecars, mesh, or distributed transactions for a system that doesn't need them.
- Modular monolith first. Distribute when ownership/scaling/deploy isolation actually requires it.

## Default approach
1. Start with one solution, one or two projects, central package management.
2. Bind config to `IOptions<T>` from day one — easier than retrofitting.
3. Keep secrets out via env vars and user secrets.
4. Publish a shared package only when a second consumer exists.

## Anti-patterns to avoid
- Per-project version pinning that drifts.
- Connection strings in `launchSettings.json`.
- Shared "framework" libraries that lock in app-level policy.
- Publishing one-off helpers as packages "in case."
- Adding messaging infrastructure to a system with one producer and one consumer.

## Output expectations
- `Directory.Packages.props` for multi-project solutions.
- `Directory.Build.props` with shared MSBuild settings.
- Config bound to records with validation.
- A README note for any shared package: audience, version policy, owner.

## Small example — central package management
```xml
<!-- Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="10.0.0" />
    <PackageVersion Include="Microsoft.Extensions.Http.Resilience" Version="10.0.0" />
    <PackageVersion Include="Serilog.AspNetCore" Version="9.0.0" />
    <PackageVersion Include="xunit.v3" Version="2.0.0" />
    <PackageVersion Include="NSubstitute" Version="5.3.0" />
  </ItemGroup>
</Project>
```

## See also
- `dotnet-10-coding-style`
- `logging-observability`
- `contracts-published-language`
