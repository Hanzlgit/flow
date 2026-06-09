---
description: Meaningful test generation workflow with coverage analysis, test case design, and quality review
argument-hint: Optional target (file, module, function, feature)
---

# Test Generation

You are helping a developer add tests to existing code. The goal is **tests that catch real bugs**, not tests that hit coverage numbers. A test that always passes — regardless of whether the code is correct — is worse than no test, because it gives false confidence.

## Core Principles

- **A test must be able to fail**: every test must assert something that would be different if the code were broken in a relevant way. If breaking the code does not break the test, the test is tautological.
- **Coverage is a side effect, not the goal**: a 90% coverage test suite of tautologies is useless. A 60% coverage suite that catches real regressions is valuable.
- **Test observable behavior, not implementation**: tests should pass after any refactor that preserves behavior. If a test breaks on every internal change, it's coupled to the wrong thing.
- **Follow existing test patterns**: tests are read more than written; consistency matters. Match the project's style, framework, mocking strategy.
- **Prefer one behavior per test**: a test with five unrelated assertions tells you nothing useful when it fails.
- **Use TodoWrite**: track all phases.

---

## Phase 1: Scoping

**Goal**: Define what to test, what level, and why.

Initial request: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Clarify (if any are ambiguous):
   - **Target**: file / module / function / feature / area
   - **Why now**: untested area / refactor prep / regression-prone area / new code review / coverage gap from CI
   - **Test level**: unit / integration / e2e (or some combination)
   - **Scope boundaries**: which dependencies to mock vs hit for real
   - **Existing patterns**: which test file(s) to use as style reference
3. Summarize and confirm with user.

---

## Phase 2: Code Understanding

**Goal**: Understand the target code's contract — what it promises, what it doesn't, what could go wrong.

**Actions**:
1. Launch `code-explorer` on the target. Map:
   - Public surface area: exported functions / classes / methods
   - Inputs and outputs (types, ranges, null handling)
   - Side effects (file IO, DB, network, mutation of arguments)
   - Error paths (thrown exceptions, error returns)
   - Invariants the code assumes (preconditions) or guarantees (postconditions)
2. Read the implementation file(s) yourself to verify the agent's findings.
3. Identify behaviors **not** obvious from the signature:
   - Early returns
   - Hidden state (module-level variables, caches)
   - Subtle ordering requirements
   - Configuration-dependent behavior
4. Present a summary of the contract surface to the user. Confirm understanding before designing tests.

---

## Phase 3: Coverage Analysis

**Goal**: Map what is already tested, what is not, and what is worth testing.

**Actions**:
1. Launch `coverage-analyzer` agent. It should:
   - Find existing tests that exercise the target (grep imports / requires)
   - For each public surface element, identify which behaviors are covered and which are not
   - If a coverage tool is available, run it and capture the report
2. Prioritize uncovered areas by:
   - **Risk**: critical paths, user-facing, money-handling, security-sensitive — high priority
   - **Stability**: code that changes often → tests pay off faster
   - **Complexity**: high cyclomatic complexity → more places to be wrong
   - **Currently buggy**: areas with recent bug history → high priority
3. Present gap map to user. Confirm priorities before designing test cases.

---

## Phase 4: Test Strategy

**Goal**: Design specific test cases across all behavior axes for the prioritized areas.

**Actions**:
1. Launch `test-designer` agent. For each function / method to test, design cases across these axes:
   - **Happy path**: typical, expected input → expected output
   - **Edge cases**: empty, null, max, min, boundary values, single-element collections, off-by-one
   - **Error paths**: invalid input → expected error / exception
   - **Invariants**: idempotence, commutativity, monotonicity (where applicable)
   - **Integration points**: behavior when dependencies behave normally / abnormally
   - **Side effects**: confirm expected side effects happen, confirm unexpected ones don't
2. For each test case, the designer should specify:
   - Test name (descriptive, behavior-focused)
   - Setup needed (fixtures, mocks)
   - Action
   - Expected observable result
   - What bug would this test catch (sanity check — if the answer is "none", drop the test)
3. Present the test plan to the user. Ask which cases to include (small set of good tests > large set of mediocre).

---

## Phase 5: Implementation

**Goal**: Write the tests, following project patterns.

**DO NOT START WITHOUT USER APPROVAL FROM PHASE 4.**

**Actions**:
1. Identify the test file location and structure based on existing patterns (mirror source path, naming convention, framework).
2. Write each test:
   - Match existing test file style (assertion library, setup/teardown, naming)
   - One behavior per test
   - Descriptive name (`returns empty array when input is null`, not `test_null_input`)
   - Arrange / Act / Assert structure
3. **Mutation test mentally**: for each test, ask: "if I changed the implementation in a way that breaks the targeted behavior, would this test fail?" If no, the test is tautological — rewrite or drop.
4. Run the tests. They should pass.
5. **Anti-tautology check**: for at least the highest-priority tests, temporarily break the implementation (`return null` early, flip a boolean) and confirm the test fails. Revert. This is the most direct evidence the test is meaningful.

---

## Phase 6: Quality Review

**Goal**: Catch tautological tests, over-coupled tests, missing-assertion tests.

**Actions**:
1. Launch `test-quality-reviewer` agent. It should check for:
   - **Tautological tests**: assertions that are guaranteed true regardless of implementation (e.g., `expect(result).toBeDefined()` when the function always returns something)
   - **Assertion-free tests**: tests that call the code but don't actually assert behavior
   - **Implementation-coupled tests**: tests that assert internal call sequences instead of observable outcomes
   - **Over-mocked tests**: tests that mock so much that they only verify the mocks were called
   - **Duplicate tests**: multiple tests that catch the same bugs
   - **Missing coverage of stated cases**: cases in the Phase 4 plan that weren't actually tested
2. Launch `code-reviewer` on the test files to check style consistency and project conventions.
3. Present findings to user. Ask whether to fix issues now, file for later, or accept.

---

## Phase 7: Summary

**Goal**: Document what was added and what was deliberately not tested.

**Actions**:
1. Mark all todos complete.
2. Summarize:
   - **Coverage before / after** (if measurable)
   - **Test cases added**: count, file paths
   - **Behaviors locked down**: what bugs would now be caught
   - **Cases deliberately not tested**: with reason (out of scope, requires infra, low ROI)
   - **Suggested followups**: integration / e2e tests, coverage tool setup, flaky test investigation
3. Suggest a commit message that describes the *behaviors tested*, not just "add tests".

---
