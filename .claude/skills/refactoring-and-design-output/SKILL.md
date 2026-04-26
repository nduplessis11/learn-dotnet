---
name: refactoring-and-design-output
description: Produce design artifacts — refactoring plans, ADRs (context/decision/rationale/consequences/alternatives), test plans, migration plans, Mermaid sequence/component diagrams. Use when asked for a plan, ADR, or design write-up rather than code.
---

# Refactoring & Design Output

## Purpose
Produce design artifacts — refactoring plans, architecture decision records (ADRs), test plans, migration plans, and diagrams — that move work forward without rewriting everything at once.

## When to use
- The user asks "how would we refactor X?", "what's the plan?", "draft an ADR for this", "what migration steps?"
- Before a large change, to get alignment.
- Documenting a non-obvious decision.

## Output formats

### 1. Refactoring plan
Structure:
1. **Goal** — one or two sentences. What is true at the end that isn't true now?
2. **Current risks** — why touch this at all? (correctness, perf, coupling, testability, drift from architecture).
3. **Steps** — small, individually shippable changes in order. Each step has a one-line "done when." Avoid "then we rewrite X" — break it down.
4. **Test coverage needed** — both before (so we have a safety net) and after (to lock in the new behavior).
5. **Rollback** — how do we undo a step that goes wrong?
6. **Out of scope** — what we're explicitly *not* doing, to keep the change finite.

Bias toward small, safe steps over a big-bang rewrite. Only propose a full rewrite when the current design is unsalvageable, and call that out explicitly.

### 2. Architecture Decision Record (ADR)
Structure (default):
- **Title** — short, e.g. *"Use Core + Platform layout for the X service"*.
- **Status** — proposed / accepted / superseded.
- **Context** — what is true now; what forces are at play.
- **Decision** — what we're doing.
- **Rationale** — why this and not the others.
- **Consequences** — what changes (positive and negative). What new costs we've taken on.
- **Alternatives Considered** — at least one realistic alternative and why we rejected it.
- **Open Questions** — things we don't know yet but will need to decide.

Keep ADRs short. One page is plenty for most.

### 3. Test plan
Structure:
- **What we're testing** (the change or feature).
- **Risk areas** — where bugs are likely.
- **Test types** — unit, integration, manual; what each covers.
- **Cases** — bullet list of scenarios with expected outcomes.
- **Data setup** — fixtures, seed data, accounts.
- **Out of scope** — what we're not testing (and why it's safe).

### 4. Migration plan (data / schema / config)
Structure:
- **Goal**
- **Compatibility window** — old + new must work together for how long?
- **Forward steps** — schema, data backfill, code, cutover.
- **Backward path** — can we revert each step? Which step is the "point of no return"?
- **Verification** — how we confirm the migration worked.
- **Risks**

Prefer **expand → migrate → contract**: add the new shape, dual-write/read, cut over, remove the old. Don't drop a column in the same release that started using it.

### 5. Diagrams (Mermaid)
Use sparingly — when a picture genuinely helps. Common useful types:

**Sequence** for cross-system flows:
```mermaid
sequenceDiagram
    participant Client
    participant Api
    participant Handler
    participant Db
    Client->>Api: POST /orders
    Api->>Handler: PlaceOrder(cmd)
    Handler->>Db: SaveOrder
    Db-->>Handler: ok
    Handler-->>Api: Result.Success(orderId)
    Api-->>Client: 201 Created
```

**Component** for project layout:
```mermaid
flowchart LR
    Api --> Core
    Platform --> Core
    Platform --> ExternalVendor[(Vendor API)]
```

Don't draw a UML class diagram of every type. Show *boundaries and flows*.

## Core rules
- Lead with **goal** and **why now**. A reader should know in 30 seconds whether this matters to them.
- Break work into **shippable** steps. Each step should leave the system green.
- Be explicit about **what's out of scope** so the change doesn't sprawl.
- Always include at least one **alternative considered** in ADRs.
- Don't propose a refactor that changes architecture *and* behavior in the same step.

## Default approach
1. Clarify the goal.
2. Survey the current state (read code if needed).
3. Pick the smallest change that creates value.
4. Sketch follow-on steps but don't promise them.

## Anti-patterns to avoid
- "Phase 3: rewrite everything." Not a step.
- ADRs that describe what code does instead of why.
- Test plans with no risk analysis.
- Migration plans with no backward path.
- Diagrams of every class.

## Output expectations
- Markdown, with headings.
- Short. A refactoring plan that takes 10 minutes to read won't be read.
- Each step actionable: a person could pick it up and ship it.

## See also
- `architecture-selection`
- `code-review`
- `production-code-output`
- `mentor-learning-mode`
