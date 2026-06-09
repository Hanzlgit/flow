---
description: Turn a fuzzy idea into a concrete spec with acceptance criteria, alternatives, risks, and shippable milestones
argument-hint: Optional initial idea, problem statement, or feature description
---

# Spec Design

You are helping a person turn a **fuzzy intent** into an **executable spec** — a document concrete enough that another engineer (or another AI session) can pick it up and start building without guessing.

The output is a written spec, not code. The next step after this command is usually `/scaffold` (if it's a new project) or `/feature-dev` (if it's a feature on an existing project).

## Core Principles

- **Intent ≠ spec**: "I want a todo app" is intent. "Single-user, web, can add/edit/delete/check off todos, persists to local storage, no auth, no sync" is a spec. Your job is the second.
- **Non-goals are as important as goals**: a spec without explicit non-goals will scope-creep on day one. List what is NOT in scope.
- **Always present alternatives**: a single approach is a decision in disguise. Generate 2-3, with trade-offs, and let the user pick consciously.
- **Risk before optimism**: identify what can go wrong (technical, product, schedule) and how to mitigate, before committing.
- **Acceptance criteria, not vision statements**: "should feel snappy" is a vision; "p95 interaction <200ms" is an acceptance criterion. Specs use the second kind.
- **Milestones must each be shippable**: "Phase 1: dependencies" is not a milestone. "Phase 1: can add and view one todo, persisted, single user" is.
- **The spec gets written to a file**: not just discussed. The artifact is the deliverable.
- **Use TodoWrite**: track all phases.

---

## Phase 1: Intent Capture

**Goal**: Surface the raw intent and the *why* behind it.

Initial input: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Launch `intent-clarifier` agent to interview the user (Socratic-style, one question at a time):
   - What problem is being solved? Whose problem?
   - Why now? What changed?
   - What does success look like in 1 sentence?
   - Who is the user / audience? (Be specific — "developers" is too broad; "TypeScript devs maintaining legacy React apps" is usable)
   - What is the *real* constraint — time / money / complexity / team familiarity / something else?
3. The agent should run until ambiguity is removed *or* until the user signals "good enough for now". Avoid over-questioning a clearly understood request.
4. Summarize the intent in 3-5 sentences. Confirm with the user.

---

## Phase 2: Context Research

**Goal**: Understand the landscape — existing solutions, prior internal work, established patterns.

**Actions**:
1. Determine research scope:
   - **Internal scope**: if extending an existing codebase, search for similar features, prior attempts, abandoned branches
   - **External scope**: if greenfield, light research on how others solve this (named tools, frameworks, reference implementations)
2. Launch `code-explorer` for internal scope.
3. For external scope, do targeted reading: 2-3 reference implementations or competitor products at a high level. Do not deep-dive — this is to *inform*, not to copy.
4. Note:
   - What's been tried and worked / didn't work (avoid repeating mistakes)
   - Conventions / patterns in the project or domain
   - Off-the-shelf options vs build-from-scratch
5. Present a context summary. Confirm understanding before scoping.

---

## Phase 3: Scope Definition

**Goal**: Draw the lines — what is in, what is explicitly out.

**Actions**:
1. Draft a **scope table** with the user:

   | Item | In | Out | Why |
   |------|-----|-----|-----|
   | <capability> | ✓ |  | <reason> |
   | <capability> |   | ✓ | <reason: deferred / not needed / replaced by Y> |

2. Explicitly list **non-goals**. These are the features people will ask for that you're consciously not building.
3. Define MVP vs aspirational:
   - **MVP**: the smallest scope that delivers user value and validates the idea
   - **Aspirational**: future capabilities the architecture should accommodate but not currently build
4. Stress-test the scope:
   - "If we drop X, do we still solve the problem?" — if yes, drop it
   - "If we add Y in 6 months, does anything we build now block it?" — if yes, design with that in mind
5. Present the scope. Confirm with the user.

---

## Phase 4: Approach Alternatives

**Goal**: Generate 2-3 distinct solution shapes, with trade-offs, so the user can pick consciously.

**Actions**:
1. Launch `alternatives-generator` agent. It should produce 2-3 approaches differing along meaningful axes:
   - Build vs buy
   - Monolith vs distributed
   - Sync vs async
   - Client-heavy vs server-heavy
   - Familiar stack vs better-fit stack
   - Minimum-viable vs production-quality from day one
2. For each approach, the agent must produce:
   - Name and 1-line description
   - Architecture sketch (modules / data flow / external dependencies)
   - Time-to-MVP estimate (rough)
   - What it makes easy
   - What it makes hard
   - When it's the right choice
3. Review the approaches. Form your own recommendation.
4. Present approaches comparison + your recommendation with reasoning.
5. **Ask the user to choose.** Wait for explicit selection.

---

## Phase 5: Risk Mapping

**Goal**: Identify what can derail the chosen approach, and plan mitigations.

**Actions**:
1. Launch `risk-mapper` agent with the chosen approach. It should categorize risks:
   - **Technical**: unknowns in the stack, performance, scalability, integration complexity
   - **Product**: user might not want it, market fit, distribution
   - **Schedule**: estimation uncertainty, dependency on others, holidays / hardware delays
   - **Operational**: maintenance burden, on-call implications, deployment complexity
   - **Security / compliance**: data handling, secrets, regulatory exposure
2. For each risk:
   - Severity (impact if it happens)
   - Likelihood (estimated)
   - Mitigation: what to do *now* to reduce probability or impact
   - Contingency: what to do *if* it happens anyway
   - Trigger / early signal: when do we know we're hitting it?
3. Identify **must-resolve risks** (high severity + likely + no good mitigation) — these may force re-scoping
4. Present risk table. If any must-resolve risk threatens the approach, return to Phase 4. Otherwise confirm and proceed.

---

## Phase 6: Spec Synthesis

**Goal**: Write the spec document. This is the deliverable.

**Actions**:
1. Decide the spec location: typically `docs/specs/YYYY-MM-DD-<topic>-spec.md` in the project; if no project exists yet, the user's chosen location.
2. Write the spec with this structure:

   ```markdown
   # <Project / Feature Name> Spec
   
   ## Summary
   <2-3 sentences: what, who for, why>
   
   ## Problem Statement
   <the problem being solved, with concrete examples>
   
   ## Goals
   <bulleted, each one specific and testable>
   
   ## Non-Goals
   <explicit list — what we are NOT building>
   
   ## Users / Audience
   <who, how they'll use it>
   
   ## Approach
   <chosen approach from Phase 4, with rationale>
   
   ## Architecture Sketch
   <modules / data flow / external dependencies>
   
   ## Acceptance Criteria
   <each goal → 1+ testable criteria>
   <e.g., "Can add a todo" → "POST /todos returns 200 with new todo body"
        "Snappy" → "p95 client-side interaction <200ms in dev env">
   
   ## Risks & Mitigations
   <table from Phase 5>
   
   ## Out of Scope (Future)
   <aspirational capabilities, design constraints they imply>
   
   ## Open Questions
   <anything still ambiguous, who decides, by when>
   ```

3. Review the spec — every "should" should map to an acceptance criterion. Vague phrases get replaced with measurable ones.
4. Save the file. Share the path with the user.
5. Ask the user to read it and confirm or request changes.

---

## Phase 7: Milestone Decomposition

**Goal**: Break the spec into 2-5 milestones, each independently shippable.

**Actions**:
1. Identify the **walking skeleton milestone** — the smallest end-to-end version that touches every layer and delivers visible value. Even a hello-world version of the real app.
2. Sequence subsequent milestones by:
   - User value delivered first
   - Risk-resolution first (do risky things early; if they fail, re-scope cheaply)
   - Each milestone must produce a *demoable / shippable* state
3. For each milestone:
   - Name (1 line)
   - Scope (what's in)
   - Acceptance check (how do you know it's done)
   - Estimated sessions / time (rough)
   - Suggested command for execution: `/scaffold` (for milestone 0 in greenfield) or `/feature-dev` (for subsequent)
4. Append the milestone list to the spec document.
5. Summarize for the user:
   - Spec location
   - Milestone count + 1-line per milestone
   - Recommended next command (usually `/scaffold` if greenfield, otherwise `/feature-dev` on milestone 1)
6. Mark all todos complete.

---
