---
description: Show the current curriculum phase, the active learning mode, what the exit criteria are, and what trigger will move us forward.
---

1. Read `.claude/state.yml` for `current_phase` and `mode`.
2. Read **only** `.claude/curriculum/phase-{N}-*.md` for the current phase, plus `phase-{N+1}-*.md` for the next-phase trigger line.
3. Print a compact summary:

```
Current phase: {N} — {phase name}
Mode: {mode} — {one-line description}
Goal: {one sentence}
Exit criteria: {bullet list}
Next phase trigger: {trigger of phase N+1}
What you're explicitly NOT doing yet: {Defer list, abbreviated}
```

Mode descriptions:
- `hands-on` — you write the code; Claude coaches and reviews
- `pair` — Claude writes one file at a time and pauses for review
- `scaffold` — Claude writes; you review

Read-only — do not modify any files.
