---
description: Advance to the next curriculum phase. Validates that the current phase's exit criteria are met, then moves forward.
---

You are being asked to advance the project to the next curriculum phase.

1. Read `.claude/state.yml` for `current_phase`.
2. Read **only** these two files (not the whole curriculum):
   - `.claude/curriculum/phase-{N}-*.md` — current phase, for its **Exit** criteria.
   - `.claude/curriculum/phase-{N+1}-*.md` — next phase, for its **Goal**, **Introduce**, and **Defer** sections.
3. Check exit criteria for phase N: look at the actual code. Cite the file and line/behavior that satisfies each criterion. If any exit criterion is unmet, **stop here** — tell the user exactly what's missing and offer concrete steps.
4. If exit criteria pass, advance immediately:
   - Edit `.claude/state.yml`: bump `current_phase` to `N+1`, set `last_advanced` to today's date (YYYY-MM-DD), append to `history`: `- {date}: {N} -> {N+1} ({one-line reason})`.
   - Print a short summary of what was just completed (phase N exit) and what's next: the phase N+1 **Goal**, **Introduce**, **Defer**, and **Trigger** sections. Frame the Trigger as the concrete thing the user must implement or encounter *during* this phase — it's what will make `/advance` valid next time. E.g. "Your task for this phase is to [trigger]. When that's in place, run `/advance` again."

Optional argument: `$ARGUMENTS` may contain a target phase number. Advance directly only if every intervening phase's exit criteria are satisfied; otherwise refuse and explain which phase's exit is unmet.

Never skip phases silently. The only gate is exit criteria — not whether the trigger has already appeared in code.
