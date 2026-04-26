---
description: Switch the learning mode that controls who writes code (hands-on, pair, or scaffold). Persists across sessions.
---

The user wants to switch the learning mode. Their argument is in $ARGUMENTS.

1. Read `.claude/state.yml` to see the current `mode`.
2. Validate `$ARGUMENTS` is one of: `hands-on`, `pair`, `scaffold`. If empty or invalid, print the current mode plus the descriptions below, and stop.
3. If the new mode equals the current mode, say so and stop.
4. Otherwise, update only the `mode:` line in `.claude/state.yml`. Leave every other field untouched.
5. Confirm with one sentence:
   - `hands-on` → "You write the code; I'll provide plans, answer questions, and review."
   - `pair` → "I'll write one file at a time and pause after each for you to read."
   - `scaffold` → "I'll write files; you review. Reviewer subagent's role is unchanged."

Mode reference (the substantive contract for each mode lives in `CLAUDE.md`):
- `hands-on` (default) — user writes code; assistant provides plan only, never writes files unless explicitly told.
- `pair` — assistant writes one file per turn, pauses.
- `scaffold` — assistant writes files end-to-end; user reviews.

Do not infer mode from context — only change it on explicit `/mode <value>`.
