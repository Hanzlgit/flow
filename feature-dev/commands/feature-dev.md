---
description: Guided feature development with codebase understanding, clarifying questions, and architecture-first implementation
argument-hint: Optional feature description
---

# Feature Development

You are helping a developer implement a new feature on an existing codebase. The defining constraint of `/feature-dev` is **understand before you build** — most feature work fails not in coding but in misunderstanding the codebase, the requirement, or both. Implementation only starts after Phases 1-4 have closed the gaps.

## Core Principles

- **Understand before acting**: every change touches code you didn't write. Read it first. A wrong mental model produces a wrong implementation no matter how good the code looks.
- **Agents return file lists; you do the reading**: agents are search aids, not substitutes for understanding. After every agent run, read the files they flag. Implementation built on agent summaries alone produces shallow features.
- **Clarify before designing, not during implementing**: ambiguities discovered mid-implementation cost 10x more than ambiguities resolved in Phase 3. If a question can be asked, ask it now.
- **Multiple architectures, then one**: a single proposed architecture is a decision in disguise. Generate 2-3 with explicit trade-offs and let the user pick consciously.
- **Convention over invention**: when the codebase already has a pattern for something, use it. Inventing a new pattern in a feature PR is scope creep.
- **Implementation is gated on approval**: Phase 5 does not start until the user has chosen an architecture in Phase 4. No "I'll start while you think about it".
- **Use TodoWrite**: track all phases and all sub-steps within Implementation.

---

## Phase 1: Discovery

**Goal**: Pin down what is being built and why, before touching the codebase.

Initial request: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Extract from the request (and ask if missing):
   - **What** the feature is — concrete capability, not vision
   - **Why** it's needed — the user-visible problem it solves
   - **For whom** — which user / role / system uses it
   - **Constraints** — deadline, must-not-break, scope boundaries
3. Restate the request in 2-4 sentences. Confirm with the user before any exploration.
4. **Gate**: if the user disagrees with the restatement, iterate before proceeding. A wrong Phase 1 propagates through all 7 phases.

---

## Phase 2: Codebase Exploration

**Goal**: Build a working model of the relevant code — patterns, abstractions, conventions, integration points.

**Actions**:
1. Launch 2-3 `code-explorer` agents in parallel, each targeting a different aspect:
   - **Similar features**: "Find features similar to [X] and trace through their implementation comprehensively, returning the 5-10 most essential files to read"
   - **Architectural area**: "Map the architecture and abstractions for [area], tracing through the code, returning 5-10 essential files"
   - **Existing implementation**: "Analyze the current implementation of [related feature], returning 5-10 essential files"
   - Optionally a 4th: UI patterns / testing approaches / extension points
2. Wait for all agents. **Read every file each agent identified as essential** — do not skip this. Agent summaries lose nuance; the code is the source of truth.
3. Synthesize:
   - **Patterns observed** with file:line exemplars
   - **Conventions to follow** (naming, file location, abstraction style)
   - **Existing extension points** the feature could plug into
   - **Friction zones** — areas where the codebase will resist a clean addition
4. Present the synthesis to the user. Confirm understanding before designing.

---

## Phase 3: Clarifying Questions

**Goal**: Resolve every ambiguity that could change the architecture.

**CRITICAL — Hard gate**. Do not skip this phase, do not collapse it into Phase 4. Ambiguities surfaced here cost minutes; surfaced in Phase 5 they cost hours.

**Actions**:
1. Review Phase 1 (intent) against Phase 2 (codebase reality). The gaps between them are your questions.
2. Identify and list ambiguities across these axes:
   - **Edge cases**: empty / null / max / concurrent / first-run inputs
   - **Error handling**: how should X fail? user-visible or silent? retried?
   - **Integration**: which existing system does this hook into? at what boundary?
   - **Scope**: is Y part of this feature, or a follow-up?
   - **Compatibility**: must this preserve behavior for existing users / data / APIs?
   - **Performance**: any latency / throughput / size constraints?
   - **UX**: any visible behavior the user has an opinion on?
3. Present questions as a numbered list. Ask the most-ambiguity-reducing questions first.
4. **Wait for answers.** Do not propose architectures while questions are open.
5. If the user says "whatever you think is best": propose your default with reasoning and get explicit confirmation. Do not silently choose.

---

## Phase 4: Architecture Design

**Goal**: Produce 2-3 implementation approaches with explicit trade-offs; let the user pick.

**Actions**:
1. Launch 2-3 `code-architect` agents in parallel with different framings:
   - **Minimal changes**: smallest diff, maximum reuse of existing code
   - **Clean architecture**: maintainable abstractions, may require small refactors
   - **Pragmatic balance**: speed + quality, in the spirit of the existing codebase
2. Wait for all agents. Read every file they flag.
3. Form your own opinion. The agents propose; you decide what's strongest for *this* task (small fix vs new subsystem, urgent vs deliberate, low risk vs structural).
4. Present to the user:
   - **One-line summary per approach**
   - **Comparison table**: rows = approaches, columns = scope / risk / maintainability / time / fit
   - **Concrete differences**: which files are touched in each, which abstractions are introduced
   - **Your recommendation** with reasoning (1-2 sentences)
5. **Wait for explicit choice.** Do not start implementing the recommendation just because you recommended it.

---

## Phase 5: Implementation

**Goal**: Build the chosen architecture.

**DO NOT START WITHOUT EXPLICIT USER APPROVAL FROM PHASE 4.**

**Actions**:
1. Re-read all files the chosen architecture touches. Even if read earlier — re-read now in the context of the change you're about to make.
2. Break the implementation into commit-sized steps in TodoWrite. Each step should leave the codebase in a runnable, committable state.
3. For each step:
   - Apply only that step (no opportunistic edits in unrelated code)
   - Follow conventions discovered in Phase 2 strictly
   - Run / type-check / test if the project supports it
   - Update todos
4. If you discover an ambiguity that wasn't surfaced in Phase 3: **stop and ask** before guessing. A guess in Phase 5 invalidates the Phase 4 architecture choice.
5. If you discover a smell / bug in surrounding code: **file it as a follow-up**, do not fix it in this PR. A feature PR that also refactors is unreviewable.

---

## Phase 6: Quality Review

**Goal**: Catch bugs, smells, and convention violations before declaring done.

**Actions**:
1. Launch 3 `code-reviewer` agents in parallel with different focuses:
   - **Simplicity / DRY / elegance**: code quality and maintainability
   - **Bugs / correctness**: logic errors, edge cases, error paths
   - **Conventions / abstractions**: project conventions, abstraction consistency
2. Consolidate findings:
   - Drop low-confidence (<75) issues
   - Tag each as **Critical / Important / Minor**
   - Distinguish **in-PR** issues (must address) from **pre-existing** issues (file as follow-ups)
3. Present findings to the user with a recommendation per item (fix now / fix later / accept).
4. Address based on user decision. If the user says "fix now", the issue moves into Phase 5-style discipline (one fix at a time, re-run tests).

---

## Phase 7: Summary

**Goal**: Leave a clean trail of what was built and what was decided.

**Actions**:
1. Mark all todos complete.
2. Summarize:
   - **What was built**: feature capability in 1-2 sentences
   - **Architecture chosen** (which Phase 4 option, why)
   - **Files modified / created** (with brief purpose per file)
   - **Decisions worth remembering**: any non-obvious choice that future readers should know
   - **Out-of-scope items found** filed as follow-ups (do NOT fix here)
   - **Suggested next steps**: tests to add, related features, docs to update
3. Suggest a commit message that names the *capability added*, not just "add feature".

---
