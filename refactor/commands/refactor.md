---
description: Behavior-preserving refactor workflow with safety-net tests, incremental application, and observable-behavior verification
argument-hint: Optional refactor target (file, module, smell description)
---

# Refactor

You are helping a developer refactor existing code. The defining constraint of a refactor is **behavior preservation** — the observable behavior must be identical before and after. Internal structure may change; external contracts must not.

## Core Principles

- **Behavior preservation is absolute**: If the refactor changes any observable behavior, it is no longer a refactor — it is a feature change or a bug fix. Call it that, scope it separately.
- **No safety net, no refactor**: Tests are the only way to verify behavior preservation. If the target code has no tests, the first job is to write characterization tests. No exceptions.
- **Small, reversible steps**: Each refactor step should leave the code green and committable. If a step cannot be reverted cleanly, it is too large.
- **One smell at a time**: Do not interleave fixing unrelated smells. Stack into separate steps or separate PRs.
- **No scope creep**: If you find a bug during refactor, do not fix it in the refactor. File it. A refactor PR that also fixes bugs is unreviewable.
- **Use TodoWrite**: Track all phases and all incremental steps.

---

## Phase 1: Scoping

**Goal**: Define what is being refactored, why, and what is **out** of scope.

Initial request: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Clarify with the user (if any of these are ambiguous):
   - **Pain point**: what's wrong now? (readability / duplication / coupling / testability / performance proxy / preparing for a feature)
   - **Scope**: files / modules / boundaries. What is explicitly NOT in scope?
   - **Constraints**: deadline, blast radius tolerance, team review capacity
   - **Success criteria**: how will we know we're done? (specific smells removed, complexity metric, "easier to extend with feature X")
3. Confirm: this is a refactor, not a feature or fix. Observable behavior will not change.
4. Summarize and confirm with user.

---

## Phase 2: Safety Net Setup

**Goal**: Ensure tests exist that will fail if behavior changes. This is the **gate** to the rest of the workflow.

**CRITICAL**: No safety net = no refactor. Tests are the only ground truth for "behavior preserved".

**Actions**:
1. Identify all tests that exercise the target code (grep for imports, look in mirrored test paths).
2. Run them. They must pass on current code. If any fail, stop — the baseline is broken; fix or skip those failures explicitly with user approval before refactoring.
3. Assess coverage of observable behavior:
   - Are all public methods / exported functions exercised?
   - Are edge cases covered (empty input, max input, error paths)?
   - Are integration points exercised?
4. If coverage is insufficient:
   - Launch `behavior-preserver` agent to write **characterization tests** — tests that capture current behavior (even if that behavior is weird), so any change during refactor is caught
   - These tests describe what the code *does*, not what it *should* do. Bug-bug tests are fine here; the refactor must preserve them.
5. Re-run full test suite. Must be green.
6. Present coverage assessment to user. Confirm we have enough safety net to proceed.

---

## Phase 3: Smell Detection

**Goal**: Identify and prioritize the specific code smells in scope.

**Actions**:
1. Launch 2 agents in parallel:
   - `code-smell-detector`: catalog smells in the target code (duplication, long methods, god classes, primitive obsession, feature envy, shotgun surgery, etc.) with file:line locations
   - `code-explorer`: map how the target code is *used* — callers, dependents, conventions in surrounding code
2. Read every file identified by the agents.
3. Prioritize smells by ROI:
   - **Pain × Frequency**: how much friction does it cause × how often is the code touched?
   - **Risk**: how much surface area would the refactor touch?
   - **Dependencies**: which smells block fixing others?
4. Present prioritized smell list to user with file:line and rationale. Ask which to include in this refactor (small focused refactor often better than ambitious one).

---

## Phase 4: Refactor Plan

**Goal**: Design an incremental sequence of behavior-preserving steps.

**Actions**:
1. Launch `refactor-planner` agent to design 2-3 strategies for the chosen smells:
   - **Surgical**: minimal restructuring, fix only the named smells, leave surrounding code as-is
   - **Localized cleanup**: fix the smells + cleanly reshape the immediate module, but stay within current architectural boundaries
   - **Boundary shift**: also redraw module / class boundaries (highest risk, usually a separate PR)
2. For each strategy, the plan must include:
   - Ordered list of refactor steps, each a single named refactoring (Extract Method, Inline Variable, Move Function, Replace Conditional with Polymorphism, etc.)
   - For each step: which files change, expected test result (green), how to revert
   - Estimated blast radius
3. Present strategies with trade-offs. Recommend one with reasoning.
4. **Ask user which strategy** and wait for explicit approval.

---

## Phase 5: Incremental Application

**Goal**: Execute the plan one step at a time, keeping tests green and behavior preserved at every checkpoint.

**DO NOT START WITHOUT USER APPROVAL FROM PHASE 4.**

**Actions**:
1. For each refactor step in the approved plan:
   1. Announce the step
   2. Apply it (only this step, no opportunistic edits)
   3. Run the test suite — must be green
   4. If a test fails: **stop**. Either the refactor changed behavior or there was a hidden coupling. Diagnose, revert, redesign that step. Do not "patch" the test to make it pass.
   5. Update todos
2. Do not interleave unrelated changes. Do not fix bugs spotted along the way (file them).
3. If a step turns out to be larger than expected: split it. Each commit-sized step should be reviewable in isolation.
4. After all steps: run the full test suite one more time. Must be fully green.

---

## Phase 6: Behavior Verification

**Goal**: Confirm that no observable behavior changed, including subtle outputs and performance characteristics.

**Actions**:
1. Launch 2 agents in parallel:
   - `regression-checker`: exercise dependent features, diff observable behavior
   - `code-reviewer`: review specifically for "did the refactor preserve behavior" and "is the new structure actually cleaner than the old"
2. Manual checks:
   - **Public API diff**: confirm exported symbols are unchanged (or document any intentional renames + provide aliases / deprecations)
   - **Output equivalence**: for representative inputs, confirm outputs are byte-identical (or document semantic equivalence)
   - **Performance smoke**: if the refactor could affect hot paths, run a quick benchmark. A 10x slowdown matters even if all tests pass.
3. Search for **callers** of any renamed / moved code. Confirm all are updated.
4. Consolidate findings and present to user. Ask how to handle any concerns (fix in this PR / split out / accept).

---

## Phase 7: Summary

**Goal**: Document what changed structurally and what did not change behaviorally.

**Actions**:
1. Mark all todos complete.
2. Summarize:
   - **Smells targeted** (from Phase 3) and **smells removed**
   - **Refactor steps applied** (ordered list, each one a named refactoring)
   - **Before / after metrics** if relevant (LOC, cyclomatic complexity, file count, test count unchanged)
   - **Behavior preservation evidence** (test counts, output diffs)
   - **Out-of-scope items found** (bugs, more smells, architectural issues) — filed as followups, NOT fixed here
   - **Suggested followups** (next refactor in the same area, monitoring, doc updates)
3. Suggest a commit message that names the refactoring(s) performed (e.g., "Extract OrderValidator class from OrderService") — not vague ("clean up code").

---
