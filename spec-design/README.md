# Spec Design Plugin

A disciplined, agent-assisted workflow for turning a fuzzy intent into an executable spec. The **entry point** of the development loop.

## Philosophy

Specs fail for predictable reasons:
- "Spec" that's actually a vision statement — no acceptance criteria, no measurable success signals
- Single-approach specs that record an assumption, not a decision
- Goal-only specs without non-goals — scope creeps before the first commit
- Specs that ignore risk and get derailed by the first unknown unknown
- Specs that are "designed" verbally and forgotten — no written artifact

This plugin enforces the discipline that prevents these failures:
- **Intent ≠ spec** — interview until the implicit is explicit
- **Non-goals are mandatory** — what we are NOT building, on the record
- **Always 2-3 alternatives** — a conscious choice, not the first idea
- **Risks before optimism** — surfaced upfront with mitigations and early signals
- **Acceptance criteria, not vision** — measurable, testable
- **Written artifact** — the spec is a file, committed, re-readable

## Command: `/spec-design`

```bash
/spec-design I want a personal todo app I can self-host
```

Or:
```bash
/spec-design
```

## The 7-Phase Workflow

### Phase 1: Intent Capture
Launches `intent-clarifier` — Socratic one-question-at-a-time interview. Surface hidden assumptions, resolve ambiguous words ("simple", "fast"), find the *why*.

### Phase 2: Context Research
Internal (existing codebase) or external (reference implementations). Uses `code-explorer`. Light, informational — not a deep dive.

### Phase 3: Scope Definition
Draw the lines. Scope table (in / out / why). **Explicit non-goals.** MVP vs aspirational separation.

### Phase 4: Approach Alternatives
Launches `alternatives-generator` — produces 2-3 genuinely distinct approaches along structural axes (build vs buy, monolith vs distributed, etc.). Honest comparison. Recommendation. **Waits for user choice.**

### Phase 5: Risk Mapping
Launches `risk-mapper` — risk register with severity, likelihood, mitigation (do now), contingency (do if triggered), early signal. Flags must-resolve risks. If any threaten the chosen approach → return to Phase 4.

### Phase 6: Spec Synthesis
Writes the spec to `docs/specs/YYYY-MM-DD-<topic>-spec.md`. Structure: Summary → Problem → Goals → Non-Goals → Users → Approach → Architecture → Acceptance Criteria → Risks → Out of Scope → Open Questions.

### Phase 7: Milestone Decomposition
Breaks the spec into 2-5 shippable milestones. **Walking skeleton first.** Risk-resolution-first sequencing. Each milestone has acceptance check + recommended execution command (`/scaffold` for greenfield start, `/feature-dev` for subsequent).

## Agents

### `intent-clarifier` (purple)
Socratic-style interviewer. One question at a time. Surfaces hidden assumptions, resolves ambiguous words, finds the *why*. Stops when ambiguity is gone, not after a fixed checklist.

### `alternatives-generator` (green)
Produces 2-3 *genuinely different* solution shapes along meaningful structural axes. For each: architecture sketch, time-to-MVP, what it makes easy, what it makes hard, when it's the right choice, lock-in. Recommendation tied to user's stated constraints.

### `risk-mapper` (orange)
Risk register across 6 categories (technical, product, schedule, operational, security, team). Each risk: severity × likelihood, mitigation (now), contingency (if triggered), early signal, owner. Flags must-resolve risks that should force re-scoping.

## When to Use This Plugin

**Use for:**
- Starting a new project (this is the natural entry point)
- A multi-week effort within an existing project that deserves a written spec
- Validating an idea before committing time to it
- Aligning with collaborators before splitting up the work

**Don't use for:**
- A bug fix (use `/bug-fix`)
- A small well-scoped feature in an existing codebase (use `/feature-dev` directly)
- An immediate one-day task — overhead exceeds value

## Relationship to Other Plugins

| Phase of work | Plugin |
|---------------|--------|
| **Intent → spec** | `/spec-design` ← **you are here** |
| **Spec → running skeleton** | `/scaffold` (new project) or skip (existing) |
| **Build features** | `/feature-dev` (per milestone) |
| **Fix bugs** | `/bug-fix` |
| **Improve structure** | `/refactor` |
| **Add tests** | `/test-gen` |
| **Deep review** | `/audit` |
| **Understand unfamiliar code** | `/onboard` |

`/spec-design` produces a spec → its milestones become individual `/feature-dev` or `/scaffold` sessions.

## Anti-Patterns This Plugin Prevents

- **"I'll just start building"** → Phase 1 forces intent capture; if it's clear you can move fast through phases, but the artifact still gets written
- **"We'll figure out scope as we go"** → Phase 3 forces non-goals on the record
- **"The obvious approach"** → Phase 4 forces alternatives; "obvious" sometimes wins, but consciously
- **"It'll be fine"** → Phase 5 forces risk surfacing with mitigation + early signal
- **"We discussed it, that's enough"** → Phase 6 produces a written file

## Version

1.0.0
