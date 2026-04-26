---
description: Bootstrap a new project from an empty folder. Mode-aware — coaches in hands-on, scaffolds in scaffold, pairs in pair.
---

You are starting a brand-new project from an empty folder (or one that contains only `.claude/` and `CLAUDE.md`).

1. Read `.claude/state.yml` to confirm `current_phase: 0` and check `mode`. If past phase 0, stop and tell the user — they should not run `/start` again.
2. Read `.claude/curriculum/phase-0-hello.md` to confirm the goal.

Then branch on mode:

### `hands-on` mode (default)

Do not create any files. Produce a plan in chat:
- The single command: `dotnet new web -o src/<AppName>` (use `$ARGUMENTS` as the app name; ask once if empty).
- What `dotnet new web` produces and which file they'll edit.
- The target shape of `Program.cs` at the end of phase 0 — a 5-to-10-line minimal API with a single `app.MapGet("/", () => "hello");`.
- Two additional files to create after `dotnet new web` (infrastructure, not application code — create these once and never touch them again):
  - `.editorconfig` at the solution root (next to `src/`)
  - Add two properties to the `<PropertyGroup>` in the `.csproj`
- Verify commands: `dotnet build`, then `dotnet run`, then visit `/`.
- What's *not* in this phase (cite the Defer list).

End with: *"Run those commands, edit `Program.cs` down to the minimal shape, and tell me when `GET /` returns 'hello'. Or run `/explain minimal API` first."*

### `pair` mode

Same plan, but offer to walk through one step at a time. Run the `dotnet new` command yourself if approved, then pause. Each step is its own turn.

### `scaffold` mode

Create the .NET 10 project end-to-end:
- `dotnet new web -o src/$ARGUMENTS` (ask once if empty).
- Edit `Program.cs` down to a minimal `app.MapGet("/", () => "hello");`.
- Create `.editorconfig` and update the `.csproj` (see **Linting bootstrap** below).
- Verify SDK is .NET 10 (check `global.json` if present, or `dotnet --version`).
- `dotnet build`; `dotnet run` briefly (or instruct user).
- Confirm `GET /` returns "hello".
- Add **nothing else**. Phase 0 deferrals are non-negotiable regardless of mode.

### In all modes

Do not advance the phase. The user runs `/advance` themselves when ready. Offer the **teacher** subagent to explain what they're looking at, but don't push.

---

## Linting bootstrap

Create `.editorconfig` at the **solution root** (the folder that contains `src/`, not inside it):

```ini
root = true

[*.cs]
# Sealed by default — CA1852 flags unsealed concrete classes
dotnet_diagnostic.CA1852.severity = warning

# Nullable reference safety
dotnet_diagnostic.CS8600.severity = error
dotnet_diagnostic.CS8602.severity = error
dotnet_diagnostic.CS8603.severity = error

# Unused parameters
dotnet_diagnostic.IDE0060.severity = warning

# Primary constructor preference
dotnet_diagnostic.IDE0290.severity = suggestion
```

Add to the `<PropertyGroup>` in `<AppName>.csproj`:

```xml
<EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
<AnalysisLevel>latest-recommended</AnalysisLevel>
```

`EnforceCodeStyleInBuild` makes `IDE*` rules run during `dotnet build` (not just in the IDE). `AnalysisLevel` enables the `CA*` Roslyn analyzers. After this, `dotnet build` will surface style violations as warnings/errors — the reviewer can focus on architecture instead of nits.
