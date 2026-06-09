# Scaffold Plugin

A disciplined, agent-assisted workflow for bootstrapping a new project from a spec — stack selection, structure, engineering baseline, walking skeleton.

## Philosophy

Scaffolding fails for predictable reasons:
- Stack chosen by default (whatever's familiar / trending) — not for the actual constraints
- "Hello world" mistaken for a walking skeleton — the integration risks remain hidden until late
- Engineering baseline that doesn't actually enforce — CI passes on broken commits, lint config is decorative
- Conventions invented as you go — every contributor adds a different style
- No CLAUDE.md / README → every new session re-discovers the project

This plugin enforces the discipline that prevents these failures:
- **Stack chosen consciously** — 2-3 options with trade-offs, tied to constraints
- **Walking skeleton, not hello world** — touches every layer, ends with a working test
- **Baseline proven to fail** — every tool gets a deliberate-violation test
- **Conventions decided upfront** — directory layout, naming, where new code goes
- **CLAUDE.md from day one** — future sessions and collaborators are immediately productive

## Command: `/scaffold`

```bash
/scaffold docs/specs/2026-06-09-todo-app-spec.md
```

Or:
```bash
/scaffold
```

Use this **once per project**. After this, subsequent feature work uses `/feature-dev` and friends.

## The 7-Phase Workflow

### Phase 1: Constraints Capture
Reads spec (if given) and clarifies: target platform, deployment, team familiarity, quality bar, hard exclusions, budget.

### Phase 2: Stack Selection
Launches `stack-selector`. Produces 2-3 stacks (familiar / best-fit / pragmatic middle) with trade-offs, lock-in, time-to-skeleton estimate. **Waits for user choice.**

### Phase 3: Reference Discovery
Find 1-2 well-regarded reference implementations or starter kits to model conventions after. Avoids reinventing every choice.

### Phase 4: Project Structure Design
Top-level directories, module boundaries, naming conventions, configuration approach. Documented decisions feed into CLAUDE.md.

### Phase 5: Engineering Baseline
Launches `baseline-enforcer`. Sets up formatter, linter, type-checker, test runner, pre-commit, CI. **Each tool verified to fail on a deliberate violation, then reverted.** Decoration baselines are caught here.

### Phase 6: Walking Skeleton
Launches `skeleton-builder`. Builds the smallest end-to-end runnable that touches every layer — for a web app, route → handler → DB → response → client render. Includes one real (non-trivial) test. Verified to actually run.

### Phase 7: Documentation
Writes README.md (one-paragraph what / how to install / run / test, project layout) and CLAUDE.md (commands, conventions, guardrails for future sessions). Final summary points to next command (`/feature-dev` on milestone 1).

## Agents

### `stack-selector` (blue)
Recommends 2-3 stacks tied to actual constraints. For each: components, why-fit, what's easy, what's hard, concrete struggles, ecosystem notes, lock-in, scale cost, time-to-skeleton. Recommendation + tiebreakers. Honest about bias.

### `skeleton-builder` (green)
Builds a walking skeleton — every layer touched, real (not trivial) test, runs end-to-end. Verifies by actually starting and exercising it. Surfaces integration risk early. Ruthless about what's NOT in the skeleton (no auth, no biz logic, no observability — those come later).

### `baseline-enforcer` (red)
Sets up formatter / linter / type-checker / test runner / pre-commit / CI / editor config / `.gitignore` / `.env.example`. **Critically: verifies each tool can fail** by introducing a deliberate violation, confirming detection, reverting. Decoration baselines are caught here.

## When to Use This Plugin

**Use for:**
- A new project from zero (this is the natural use case)
- A new service inside a larger codebase that needs its own scaffold (rare)
- Resurrecting a project where the baseline is broken or missing

**Don't use for:**
- A new feature in an existing project — use `/feature-dev`
- A bug fix — use `/bug-fix`
- Adding tests to an existing project — use `/test-gen`

## Relationship to Other Plugins

| Phase of work | Plugin |
|---------------|--------|
| Intent → spec | `/spec-design` |
| **Spec → running skeleton** | `/scaffold` ← **you are here** (run once) |
| Build features | `/feature-dev` (per milestone) |
| Fix bugs | `/bug-fix` |
| Improve structure | `/refactor` |
| Add tests | `/test-gen` |
| Deep review | `/audit` |
| Understand unfamiliar code | `/onboard` |

The natural sequence on a new project:
```
/spec-design → /scaffold → /feature-dev (milestone 1) → /feature-dev (milestone 2) → ...
```

## Anti-Patterns This Plugin Prevents

- **"I'll just use what I know"** → Phase 2 forces conscious choice with trade-offs
- **"Hello world is good enough"** → Phase 6 forces every layer to be touched
- **"CI is set up"** (but nothing fails) → Phase 5 verifies each tool actually catches violations
- **"We'll figure out conventions later"** → Phase 4 sets conventions before they're inconsistent
- **"The README will come later"** → Phase 7 is the gate to completion

## Version

1.0.0
