# Refactor Plugin

A disciplined, agent-assisted workflow for behavior-preserving refactors. Sibling plugin to `feature-dev` and `bug-fix`.

## Philosophy

Refactors fail for predictable reasons:
- "Refactor" PRs that secretly change behavior — caught months later as bugs
- Refactors done without tests, leaving behavior preservation unverifiable
- One-big-bang refactors that can't be reviewed and can't be reverted
- Refactors that creep into bug fixes and feature changes, becoming unreviewable

This plugin enforces the discipline that prevents these failures:
- **Safety net first** — no refactor without tests; characterization tests if needed
- **Named steps** — every step is a known refactoring from the catalog (Extract Method, Move Method, etc.)
- **Small and reversible** — each step stays green and can be committed independently
- **Strict scope** — bugs found during refactor are filed, not fixed; smells outside scope are filed, not fixed

## Command: `/refactor`

```bash
/refactor Extract validation logic out of OrderService — it's grown to 600 lines
```

Or:
```bash
/refactor
```

## The 7-Phase Workflow

### Phase 1: Scoping
Define pain, scope, constraints, success criteria. Confirm this is a refactor (not a fix or feature).

### Phase 2: Safety Net Setup — **Gate**
Run existing tests. Assess coverage. Launch `behavior-preserver` to add characterization tests for gaps. No refactor without sufficient safety net.

### Phase 3: Smell Detection
Launches `code-smell-detector` + `code-explorer` in parallel. Catalogs smells with file:line and prioritizes by ROI.

### Phase 4: Refactor Plan
Launches `refactor-planner` to design 2-3 strategies (Surgical / Localized / Boundary Shift). Each strategy is a sequence of **named refactorings**. **Waits for user choice.**

### Phase 5: Incremental Application
Executes the plan one step at a time. Each step: apply → run tests → commit-worthy state. Test failures halt the step (do not "patch" the test).

### Phase 6: Behavior Verification
Launches `regression-checker` + `code-reviewer` in parallel. Verifies public API unchanged, outputs equivalent, performance not regressed, callers updated.

### Phase 7: Summary
Documents smells removed, refactor steps applied, before/after metrics, behavior preservation evidence, out-of-scope items filed as followups.

## Agents

### `code-smell-detector` (cyan)
Scans the target area for named smells (duplication, bloaters, OO abusers, change preventers, dispensables, couplers). Ranks by Pain × Frequency ÷ Surface Area. Will not propose fixes.

### `behavior-preserver` (pink)
Inventories existing test coverage. Writes **characterization tests** for gaps — tests that capture current behavior (including quirks and bugs) so the refactor catches any deviation. Documents invariants not directly testable.

### `refactor-planner` (yellow)
Designs ordered sequences of **named refactorings** (Extract Method, Move Method, Replace Conditional with Polymorphism, etc.). Each step small, reversible, with predicted test state. Produces 2-3 strategies with different blast radii.

## When to Use This Plugin

**Use for:**
- Areas that have grown organically and now resist further change
- Pre-refactor for a feature that would be hard to add cleanly
- Code with sufficient test coverage (or capacity to add it)
- Smells you can name (long method, duplication, etc.)

**Don't use for:**
- "Rewrite" — a refactor preserves behavior; a rewrite usually doesn't
- Areas without tests and without capacity to add them
- Bugs (use `/bug-fix`) or features (use `/feature-dev`)
- Code you're about to delete

## Relationship to Other Plugins

| Aspect | `feature-dev` | `bug-fix` | `refactor` |
|--------|---------------|-----------|------------|
| Starting point | "I want to build X" | "Something is broken" | "This code is hard to work with" |
| Critical gate | Clarifying questions | Reproduction | Safety net |
| Behavior change? | Yes (adds new) | Yes (corrects wrong) | **No (must be identical)** |
| Always produces | New feature | Root cause + regression test | Same behavior, better structure |

## Anti-Patterns This Plugin Prevents

- **"Refactor PR" that secretly adds behavior** → Phase 1 confirms refactor scope; Phase 6 verifies behavior preserved
- **"Untested refactor"** → Phase 2 is a hard gate
- **"Big bang refactor"** → Phase 4 forces named, sequenced steps; Phase 5 forces green between each
- **"While I'm here..."** → Phases 5 and 7 explicitly file out-of-scope items rather than fixing them

## Version

1.0.0
