# Test Generation Plugin

A disciplined, agent-assisted workflow for adding meaningful tests to existing code. Sibling plugin to `feature-dev`, `bug-fix`, `refactor`.

## Philosophy

Test-writing fails for predictable reasons:
- Coverage-driven tests that hit every line but assert nothing meaningful
- Happy-path-only tests that miss the edge cases where bugs actually live
- Implementation-coupled tests that break on every refactor, training the team to ignore failures
- Over-mocked tests that verify the mocks, not the code
- "I'll just write a quick test" that turns into a tautology

This plugin enforces the discipline that prevents these failures:
- **Each test must be able to fail** — mutation-test mentally before shipping
- **Test behavior, not implementation** — tests should survive refactors
- **Walk all five axes** — happy / edge / error / invariant / side effect
- **Name the bug each test catches** — if you can't, drop the test

## Command: `/test-gen`

```bash
/test-gen Add tests to OrderValidator
```

Or:
```bash
/test-gen
```

## The 7-Phase Workflow

### Phase 1: Scoping
Define target, level (unit / integration / e2e), why now, mock boundaries.

### Phase 2: Code Understanding
Launches `code-explorer`. Maps public surface, inputs, outputs, side effects, error paths, invariants.

### Phase 3: Coverage Analysis
Launches `coverage-analyzer`. Maps existing test coverage by behavior axis. Prioritizes gaps by Risk + Change frequency + Complexity.

### Phase 4: Test Strategy
Launches `test-designer`. For each function, walks all five axes (happy / edge / error / invariant / side effect). Each test case is justified by the bug it would catch. **Waits for user approval.**

### Phase 5: Implementation
Writes tests following project patterns. **Mutation-test mentally**: each test must fail if the relevant implementation is broken. Anti-tautology check on high-priority tests (break impl → confirm fail → revert).

### Phase 6: Quality Review
Launches `test-quality-reviewer` + `code-reviewer`. Catches tautological tests, assertion-free tests, implementation coupling, over-mocking, duplicate tests, cleanup gaps, sleep-and-pray timing.

### Phase 7: Summary
Documents coverage delta, behaviors locked down, cases deliberately not tested with reason.

## Agents

### `coverage-analyzer` (cyan)
Maps existing test coverage by behavior axis (not just lines). Prioritizes gaps by Risk × Change-frequency × Complexity. Flags files with recent bug history as high-ROI targets.

### `test-designer` (pink)
Designs test cases across happy / edge / error / invariant / side-effect axes. Each case justified by the bug it would catch. If a case has no nameable bug, it gets dropped. Matches project's existing test style.

### `test-quality-reviewer` (yellow)
Catches **tests that cannot catch bugs**:
- Tautological assertions (`toBeDefined`, `toBeTruthy` where always true)
- Assertion-free tests
- Implementation-coupled tests (assert internal calls instead of observable behavior)
- Over-mocked tests (circular verification of mocks)
- Duplicate tests, setup-without-cleanup, sleep-and-pray timing, unreviewed snapshots

Optionally performs mutation testing on high-priority tests: break impl → run test → confirm fail → revert.

## When to Use This Plugin

**Use for:**
- Adding tests to legacy code with little coverage
- Test prep before a refactor (`/refactor` Phase 2 may invoke this)
- Locking down a regression-prone area
- Designing the test suite for a new module before / alongside implementation

**Don't use for:**
- One-line "add a test for this" tasks
- Test infrastructure / framework setup (different concern)
- Manual / exploratory testing (no automation possible)

## Relationship to Other Plugins

| Aspect | `feature-dev` | `bug-fix` | `refactor` | `test-gen` |
|--------|---------------|-----------|------------|------------|
| Starting point | Build X | Bug | Hard to change | Untested |
| Behavior change? | Yes (new) | Yes (fix) | No | No |
| Always produces | Feature | Root cause + regression test | Same behavior, better structure | New tests |
| Common in workflow | Initial dev | After report | Pre-feature | Pre-refactor / post-bug |

`bug-fix` Phase 5 produces one regression test. `test-gen` produces a whole suite for an area. Different scope, same discipline.

## Anti-Patterns This Plugin Prevents

- **"Coverage to 90% by Friday"** → Phase 3 prioritizes by ROI, not raw coverage
- **"Tests that always pass"** → Phase 5 mutation check; Phase 6 catches tautologies
- **"Tests that break on every refactor"** → Phase 6 flags implementation coupling
- **"Tests that verify the mocks"** → Phase 6 flags over-mocking
- **"Add tests, ship it"** → Phase 6 quality review is a real gate

## Version

1.0.0
