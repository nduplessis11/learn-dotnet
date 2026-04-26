---
description: Diagnose the .claude workflow and codebase for drift. Prints current phase/mode and verifies common consistency issues.
---

Run a workflow health check. Read-only — do not modify anything. Report findings as a checklist.

## Steps

1. **Print state.** Read `.claude/state.yml`. Print `current_phase`, `mode`, `last_advanced`, and the last entry in `history` (if any).

2. **Verify phase file exists.** Confirm `.claude/curriculum/phase-{N}-*.md` exists for the current phase. If not, that's a BLOCK — the workflow can't function.

3. **Result pattern consistency** (only if `current_phase >= 4`):
   - Grep `src/` for `Result<` — list any matches that look like `Result<T, TError>` (two type parameters). Flag as drift.
   - Grep `src/` for `throw new` followed by `Validation|NotFound|BusinessRule|Conflict|DomainException`. Flag each — these should be `Result<T>` returns.
   - Confirm `Shared/Errors/Result.cs` and `Shared/Errors/Error.cs` exist.

4. **Endpoint scanner compatibility** (only if `current_phase >= 3`):
   - Grep `src/Features/**/*.cs` for classes implementing `IEndpoints`.
   - For each, check the class declaration: `public sealed class XxxEndpoint : IEndpoints` is fine. `public sealed class XxxEndpoint(...) : IEndpoints` (primary constructor with parameters) is BROKEN — the scanner uses `Activator.CreateInstance` and will throw.
   - Flag any endpoint class with a non-default constructor.

5. **Endpoint/handler separation** (only if `current_phase >= 4`):
   - For each feature folder under `src/Features/`, check that the endpoint file and handler file are separate (e.g. `CreateHotel.cs` and `CreateHotelHandler.cs`). A single file containing both is a phase-4-onward smell.

6. **Direct DbContext usage in handlers** (only if `current_phase >= 6`):
   - Grep `src/Features/**/*Handler.cs` for `AppDbContext` or `using Microsoft.EntityFrameworkCore`. Flag matches — handlers should depend on a feature-local port.

7. **Domain purity** (any phase with domain types):
   - Grep `src/Features/**/*.cs` excluding handlers and adapters for `Microsoft.AspNetCore` or `Microsoft.EntityFrameworkCore`. Flag any in entity files.

8. **Test gating sanity:**
   - Look for any `*.Tests.csproj`. If none and `current_phase < 6`, that's expected — note it.
   - If a test project exists and `current_phase < 6`, flag as "tests appeared early — consider whether the phase 6 trigger has fired and `/advance` is appropriate."

9. **CLAUDE.md & state alignment:** Confirm CLAUDE.md does not still reference `state.md` or `curriculum.md` (singular). Flag stale references.

## Output

```
DOCTOR REPORT
=============
Phase: {N} ({phase name})
Mode: {mode}
Last advanced: {date or "never"}

CHECKS
[OK|WARN|FAIL] Phase file present
[OK|WARN|FAIL] Result pattern consistency
[OK|WARN|FAIL] Endpoint scanner compatibility (parameterless classes)
[OK|WARN|FAIL] Endpoint/handler separation
[OK|WARN|FAIL] Handler DbContext usage (phase {N})
[OK|WARN|FAIL] Domain purity
[OK|WARN|FAIL] Test gating
[OK|WARN|FAIL] Workflow file references

FINDINGS
- {file:line} — {issue} — {suggested fix}
- ...

VERDICT: HEALTHY | DRIFT DETECTED | BROKEN
```
