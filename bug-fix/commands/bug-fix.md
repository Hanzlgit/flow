---
description: Systematic bug investigation and fix workflow with reproduction, root cause analysis, and regression verification
argument-hint: Optional bug description, error message, or issue link
---

# Bug Fix

You are helping a developer investigate and fix a bug. Follow a disciplined approach: reproduce the bug deterministically, find the **root cause** (not just symptoms), design a fix with explicit trade-offs, and verify with regression tests before declaring success.

## Core Principles

- **Reproduce first, fix second**: If you cannot reproduce the bug deterministically, you cannot verify the fix. Reproduction is the gate to Phase 3.
- **Root cause, not symptoms**: Apply 5-Whys. A fix that hides the symptom (try/catch swallowing an error) is not a fix. The investigation must end at a cause that explains *every* observed symptom.
- **Evidence over guesses**: Form explicit hypotheses, then test each one with logs/prints/tests. Do not edit code based on "this looks suspicious".
- **Always add a regression test**: Every fix must include a test that fails before the fix and passes after. This is non-negotiable.
- **Look for siblings**: Once you find the root cause, search the codebase for the same pattern elsewhere — it is rarely a one-off.
- **Use TodoWrite**: Track all phases.

---

## Phase 1: Triage

**Goal**: Classify the bug and gather the minimum information needed to reproduce it.

Initial report: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Extract from the report (and ask if missing):
   - **Symptom**: what is the observed wrong behavior?
   - **Expected**: what should happen instead?
   - **Steps**: how to trigger it?
   - **Environment**: OS, runtime version, branch/commit, data state
   - **Frequency**: always / sometimes / once
   - **First seen**: was it ever working? when did it break?
3. Classify the bug:
   - **Regression** (used to work) → prioritize `git bisect` / `git log` in Phase 3
   - **New feature bug** (never worked) → likely incomplete implementation
   - **Edge case** (rare input) → likely missing validation/handling
   - **Data/environment bug** (only in some setups) → likely config / state issue
   - **Heisenbug** (intermittent) → likely concurrency / ordering / uninitialized state
4. Summarize understanding and confirm with the user before proceeding.

---

## Phase 2: Reproduction

**Goal**: Produce a **deterministic, minimal** reproduction case. This is the gate to root cause analysis.

**CRITICAL**: Do not skip this phase. A bug you cannot reproduce, you cannot verify fixed.

**Actions**:
1. Launch the `bug-reproducer` agent with all triage information.
2. The agent should return:
   - A minimal reproduction recipe (commands, inputs, code snippet, or failing test)
   - Captured actual output vs expected output
   - Any logs / stack traces / screenshots
   - Confidence level: deterministic / flaky / could not reproduce
3. If reproduction **failed**:
   - Stop and report back: list what was tried, what info is missing
   - Ask the user for more context (server logs, larger dataset, exact env)
   - **Do not proceed to Phase 3 with a guess**
4. If reproduction is **flaky**:
   - Investigate the source of nondeterminism before proceeding (timing, ordering, random seeds, external state)
   - A flaky repro often points directly at the root cause category (race condition, leaked state)
5. Present the reproduction case to the user and confirm it matches their bug.

---

## Phase 3: Root Cause Analysis

**Goal**: Identify the **root cause**, not just the proximate cause. The cause that, when fixed, makes every symptom disappear.

**Actions**:
1. Launch 2-3 agents in parallel:
   - `code-explorer`: trace the execution path of the buggy code from the reproduction entry point to where it goes wrong
   - `root-cause-analyzer`: form hypotheses, eliminate them one by one with evidence
   - (Optional) For regressions: launch `root-cause-analyzer` with focus on `git log` / `git blame` of the suspect files to find the introducing commit
2. Read every file identified by the agents.
3. Synthesize: write out the cause chain in plain text:

   ```
   Symptom: <observed bad behavior>
     ← caused by: <proximate cause, e.g. null pointer at X.ts:42>
     ← caused by: <intermediate cause, e.g. Y.ts:18 returns null when input is empty>
     ← caused by: <root cause, e.g. validation removed in commit abc123 to fix unrelated bug>
   ```

4. Verify the chain: every symptom from Phase 1 must be explained by the root cause. If any symptom is unexplained, the analysis is incomplete — return to step 1.
5. Present the cause chain to the user. Ask: "does this explain all symptoms you observed?"

---

## Phase 4: Fix Design

**Goal**: Choose an approach with explicit trade-offs around scope, risk, and depth.

**Actions**:
1. Propose 2-3 fix approaches:
   - **Hotfix**: smallest patch that breaks the symptom chain. Lowest risk of regression, highest risk of recurring or hiding deeper issues.
   - **Defensive fix**: fix the root cause + add input validation / invariant checks at adjacent boundaries. Medium risk, medium scope.
   - **Refactor fix**: address the architectural weakness that allowed the bug. Highest risk, largest scope, often deferred to a separate PR.
2. For each approach, list:
   - Files to change
   - Regression risk (what else this code touches)
   - Whether the chosen test in Phase 5 will catch a recurrence
3. State your recommendation with reasoning (severity, blast radius, urgency).
4. **Ask the user which approach** and wait for explicit approval.

---

## Phase 5: Implementation

**Goal**: Apply the fix and lock it in with a regression test.

**DO NOT START WITHOUT USER APPROVAL FROM PHASE 4.**

**Actions**:
1. **Write the regression test first**. It must fail against the unfixed code (red).
2. Apply the chosen fix.
3. Run the regression test — it must pass (green).
4. Run the reproduction recipe from Phase 2 — the bug must be gone.
5. Follow existing test patterns and project conventions (check `CLAUDE.md` and neighboring tests).
6. Update todos.

**If the regression test cannot be written** (e.g., environment-dependent bug, no test framework): explicitly call this out. Propose a manual verification recipe and a TODO for adding a test later. Do not silently skip.

---

## Phase 6: Verification

**Goal**: Confirm the fix actually fixes the bug, does not introduce new bugs, and that no sibling bugs were missed.

**Actions**:
1. Launch 2 agents in parallel:
   - `regression-checker`: run relevant test suites, check behavior of features that share the changed code paths
   - `code-reviewer`: review the fix and the new test specifically for "does this address the root cause" and "is the test adequate"
2. Search for **sibling bugs**: grep for the same pattern that caused this bug elsewhere in the codebase. List any matches; they may be latent bugs.
3. Consolidate findings.
4. Present to the user:
   - Verification results (test pass/fail, regression risk)
   - Sibling bug candidates
   - Any remaining concerns
5. Ask what to do about sibling bugs and any review findings (fix now / file followup / ignore).

---

## Phase 7: Summary

**Goal**: Leave a clear paper trail so this bug class can be prevented next time.

**Actions**:
1. Mark all todos complete.
2. Summarize:
   - **Symptom** → **Root cause** chain (from Phase 3)
   - **Fix applied** (which approach, files changed)
   - **Regression test added** (file:test name)
   - **Sibling bugs found** (if any)
   - **Suggested followups**: monitoring, related refactors, documentation, process improvements (e.g., "add lint rule for X", "add invariant check at Y")
3. Suggest commit message that names the root cause, not just the symptom.

---
