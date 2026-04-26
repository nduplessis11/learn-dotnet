---
description: Run the reviewer subagent against pending changes. Enforces hard rules and flags premature abstraction relative to the current curriculum phase.
---

1. Read `.claude/state.yml`. Extract `current_phase` and `mode`.
2. Use the **reviewer** subagent, including the extracted `current_phase` and `mode` values in the opening context so the reviewer skips re-reading state.

Additional context for the reviewer:
- Run `git diff --name-only` and `git diff` first. If empty, fall back to whatever the user pointed at in: $ARGUMENTS — or the most recently modified files.
- Run `dotnet build`. Run `dotnet test` only if a test project exists OR `current_phase >= 6`. Otherwise report `TESTS: skipped (phase {N}, no test project)` instead of failing.
- Read only `.claude/curriculum/phase-{N}-*.md` to calibrate phase-specific rules. Do not load the whole curriculum.
- Produce structured output: BLOCKERS / CHANGES REQUESTED / PREMATURE ABSTRACTIONS / NITS / VERDICT.

Apply the verdict literally:
- **APPROVE** → say so and stop.
- **REQUEST CHANGES** → list the changes; do not edit; wait for user confirmation.
- **BLOCK** → do not propose merging. Explain the violation and the smallest fix; the user decides.

If BLOCK is due to a hard-rule violation (rule A or B), the user must address it before any subsequent commit. If PREMATURE ABSTRACTIONS exist, push back hard before letting them merge.
