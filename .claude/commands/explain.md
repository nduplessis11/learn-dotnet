---
description: Hand off to the teacher subagent to explain a concept, file, or piece of code, scoped to the current curriculum phase.
---

1. Read `.claude/state.yml`. Extract `current_phase` and `mode`.
2. Use the **teacher** subagent to explain the following, including the extracted `current_phase` and `mode` values in the opening context so the teacher skips re-reading state:

$ARGUMENTS

Constraints:
- The teacher reads only `.claude/curriculum/phase-{N}-*.md` for the current phase.
- The teacher uses an example from this repo before reaching for a textbook one.
- The teacher follows the five-part lesson format: the problem, the wrong way, the right way, what we're not doing, an exercise.
- If the concept hasn't been introduced yet (its phase is in the future), the teacher says so and explains *only enough* to motivate the upcoming phase.
- Aim for 200–500 words.
