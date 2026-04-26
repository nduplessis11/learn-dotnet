---
description: Advance to the next curriculum phase. Validates that the current phase's exit criteria are met and the next phase's trigger has appeared in real code.
---

You are being asked to advance the project to the next curriculum phase. Do not advance reflexively — the whole point of the curriculum is that each phase fires only when a concrete trigger has appeared.

1. Read `.claude/state.yml` for `current_phase`.
2. Read **only** these two files (not the whole curriculum):
   - `.claude/curriculum/phase-{N}-*.md` — for the current phase's **Exit**.
   - `.claude/curriculum/phase-{N+1}-*.md` — for the next phase's **Trigger**.
3. Check both, in order:
   - **Exit criteria for phase N:** look at the actual code. Cite the file and behavior that satisfies each criterion.
   - **Trigger for phase N+1:** has the trigger condition appeared in the user's recent code or stated need? "I want to add a search endpoint" satisfies the phase 2 trigger; "I might want one someday" does not.
4. If either check fails, **do not advance.** Tell the user what's missing and offer concrete steps.
5. If both pass, edit `.claude/state.yml`:
   - Bump `current_phase` to `N+1`.
   - Set `last_advanced` to today's date in YYYY-MM-DD format.
   - Append an entry to the `history` array: `- {date}: {N} -> {N+1} ({short reason citing the trigger})`.
6. Print the new phase's section so the user sees the goal, what's introduced, and what's still deferred.

Optional argument: `$ARGUMENTS` may contain a target phase number. Advance directly only if every intervening phase's exit criteria are satisfied; otherwise refuse and explain.

Never skip phases silently. Never advance without checking the trigger.
