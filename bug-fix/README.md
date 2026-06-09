# Bug Fix Plugin

A disciplined, agent-assisted workflow for investigating and fixing bugs. Sibling plugin to `feature-dev` — same structure, different lifecycle phase.

## Philosophy

Bug fixing fails for predictable reasons:
- The bug is "fixed" but the symptom returns later (symptom treated, root cause missed)
- The fix breaks something else (no regression check)
- The fix cannot be verified because the bug was never reproduced reliably
- The same bug pattern exists in five other places, undiscovered (no sibling search)

This plugin enforces the discipline that prevents these failures:
- **Reproduce first** — no fix without a deterministic repro
- **Root cause, not symptom** — 5-Whys, explained-all-symptoms check
- **Regression test required** — every fix locks in a test that fails before, passes after
- **Sibling search** — once you know the pattern, grep for it elsewhere

## Command: `/bug-fix`

```bash
/bug-fix Login button returns 500 when email contains '+'
```

Or:
```bash
/bug-fix
```

The command walks 7 phases interactively.

## The 7-Phase Workflow

### Phase 1: Triage
Classify the bug (regression / new / edge case / data / heisenbug). Gather symptom, expected behavior, steps, environment, frequency.

### Phase 2: Reproduction
Launches `bug-reproducer` to produce a deterministic, minimal repro. **Gate**: no Phase 3 without a working repro.

### Phase 3: Root Cause Analysis
Launches `code-explorer` + `root-cause-analyzer` in parallel. Produces a cause chain that explains every observed symptom. Validates with 5-Whys.

### Phase 4: Fix Design
Proposes 2-3 fix approaches: hotfix / defensive fix / refactor fix. Each with regression risk and scope. **Waits for user choice.**

### Phase 5: Implementation
Writes the regression test first (red), then applies the fix (green). Reruns the Phase 2 repro to confirm symptom is gone.

### Phase 6: Verification
Launches `regression-checker` + `code-reviewer` in parallel. Greps for **sibling bugs** — the same pattern elsewhere in the codebase. Reports findings.

### Phase 7: Summary
Documents symptom → root cause chain, fix applied, regression test, sibling bugs, suggested followups. Proposes a commit message that names the root cause.

## Agents

### `bug-reproducer` (purple)
Turns fuzzy reports into deterministic, minimal repros. Produces a recipe, captures actual vs expected output, classifies determinism. **Will not fix** — only reproduce.

### `root-cause-analyzer` (orange)
Hypothesis-driven debugging. Forms 3-5 hypotheses, tests each with evidence, walks cause chain backwards via 5-Whys until reaching a fixable root. Confirms the root cause explains every symptom.

### `regression-checker` (blue)
Re-runs the repro, runs the new regression test, runs nearby suites, exercises dependent features, diffs observable behavior. Flags masked failures (new try/catch, weakened invariants). Verdict: ship / fix / re-examine.

## When to Use This Plugin

**Use for:**
- Reported bugs with unclear cause
- Production incidents requiring post-mortem-quality investigation
- Regressions in features you don't own
- Intermittent / flaky bugs (the discipline matters most here)

**Don't use for:**
- One-line typo fixes
- Bugs you already understand and can fix in 30 seconds
- Linter / formatter complaints

## Relationship to `feature-dev`

`feature-dev` and `bug-fix` share a structural pattern (7 phases, parallel agents, user-gated transitions) and can share agents (`code-explorer`, `code-reviewer`).

| Aspect | `feature-dev` | `bug-fix` |
|--------|---------------|-----------|
| Starting point | "I want to build X" | "Something is broken" |
| Critical gate | Phase 3 clarifying questions | Phase 2 reproduction |
| Design phase output | New architecture | Cause chain + fix approaches |
| Verification focus | Code quality + correctness | Symptom gone + no regressions + no sibling bugs |
| Always produces | New feature | Root cause documentation + regression test |

## Anti-Patterns This Plugin Prevents

- **"Wrapped it in try/catch"** → Phase 3 forces root cause, not symptom suppression
- **"Works on my machine"** → Phase 2 requires deterministic repro
- **"It's fixed, ship it"** → Phase 6 forces regression verification before close
- **"That's a separate bug"** → Phase 6 sibling search makes you look

## Version

1.0.0
