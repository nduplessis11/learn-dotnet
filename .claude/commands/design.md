---
description: Hand off to the mentor subagent to design something within the current curriculum phase, without over-abstracting.
---

1. Read `.claude/state.yml`. Extract `current_phase` and `mode`.
2. Use the **mentor** subagent to design the following, including the extracted `current_phase` and `mode` values in the opening context so the mentor skips re-reading state:

$ARGUMENTS

Constraints:
- The mentor reads only `.claude/curriculum/phase-{N}-*.md` for the current phase's Introduce/Defer lists.
- The mentor explicitly lists what is *not* being added and points at the curriculum trigger that would justify each deferred abstraction later.
- The mentor produces a file tree and type signatures only. No method bodies. No production code.
- When the design is settled, the mentor hands back with: "Design fits phase {N}. Implement it, then run `/review` before committing."
