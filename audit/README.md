# Audit Plugin

A disciplined, agent-assisted workflow for deep multi-perspective code review of PRs, branches, or diffs. Runs specialized review agents in parallel and consolidates findings into actionable, prioritized feedback.

## Naming Note

This command is `/audit`, not `/code-review` or `/review`. Reason:
- `/review` is reserved by built-in Claude Code skills
- `/code-reviewer` is the name of an agent inside the `feature-dev` plugin
- `/audit` is distinct, signals depth, and contrasts naturally with the lightweight reviews done elsewhere

## Philosophy

Reviews fail for predictable reasons:
- One generalist reviewer catches some things, misses others (security misses naming; quality reviewer misses race conditions)
- 50 nit-level comments train the team to ignore reviews
- Findings without file:line aren't actionable
- Findings without confidence levels can't be filtered
- "Pre-existing issues" get blocked into the current PR and never fixed

This plugin enforces the discipline that prevents these failures:
- **Specialized parallel reviewers** — correctness, security, maintainability each focused
- **Confidence threshold** — report only ≥75; below that is noise
- **Severity tagged** — Must Fix / Should Fix / Consider / Followup
- **In-PR vs pre-existing distinction** — pre-existing issues become followups, not blockers
- **Cite file:line for every claim** — opinions without evidence aren't review

## Command: `/audit`

```bash
/audit                          # current diff
/audit PR 142                   # a GitHub PR
/audit feature/oauth..main      # a branch range
/audit src/auth/                # specific directory
```

## The 7-Phase Workflow

### Phase 1: Scope Definition
Determine target (PR / branch / range / paths). Identify critical paths in the diff (auth / payment / migrations → heightened security pass). Confirm scope before deep work.

### Phase 2: Change Overview
Read the diff at high level. Read context (PR description, commit messages, recent history of touched files). Flag obvious red flags upfront (very large PR, mixed concerns, no tests added).

### Phase 3: Parallel Multi-Agent Review
Launches 3 agents in parallel:
- `correctness-reviewer` — bugs, logic, edge cases, race conditions, error handling
- `security-reviewer` — OWASP, auth, secrets, injection, validation
- `maintainability-reviewer` — clarity, naming, complexity, duplication, test quality

Optionally adds performance pass and convention compliance pass for larger scopes.

### Phase 4: Consolidation
Dedupe across reviewers. Tag each finding with severity / category / confidence / in-PR-vs-pre-existing. Verify high-severity items by reading cited code. Drop confidence <70 and pure nits.

### Phase 5: Prioritization
Group: Must Fix Before Merge / Should Fix / Consider / Followup (pre-existing, separate). Sanity-check size — 50+ findings = nobody acts on it; cut to top ~10-15.

### Phase 6: Review Output
Produce a structured review with verdict (approve / approve-with-comments / request-changes), grouped findings with file:line, suggested fixes, and positive observations. Format for paste into PR comment.

### Phase 7: Summary
Counts, themes (recurring patterns), highest-impact finding, suggested followups. Recommend next commands (`/bug-fix` for a discovered bug, `/refactor` for tangled structure, etc.).

## Agents

### `correctness-reviewer` (red)
Bugs, logic errors, off-by-ones, null handling, error swallowing, race conditions, edge cases, test quality. Confidence-rates each finding 0-100, reports ≥75. Group by Critical / Important / Minor.

### `security-reviewer` (purple)
OWASP top 10 patterns: injection (SQL / cmd / path / template), auth gaps, secrets in logs / hardcoded, input validation, deserialization, crypto misuse, CORS / CSRF, session handling, sensitive data exposure, dependency vulns. Each finding includes exploit path and concrete fix.

### `maintainability-reviewer` (cyan)
Naming, function shape, complexity, duplication, dead code, comments, module boundary, test quality, documentation gaps. Applies "next reader" + "next changer" tests. Surfaces positive observations to set norms.

## How `/audit` Differs from `/feature-dev`'s Built-in Review

| Aspect | `feature-dev` Phase 6 review | `/audit` |
|--------|------------------------------|----------|
| When | Automatically, during feature dev | On-demand, on any code |
| Depth | One generalist pass | 3+ specialized parallel passes |
| Output | Inline feedback for the workflow | Structured PR comment / report |
| Scope | The feature just built | Any PR / branch / diff |
| Use case | Self-check before declaring done | Reviewing others' code / inherited code / pre-merge gate |

Use `/audit` when:
- Reviewing a PR you didn't author
- Pre-merge gate for a feature branch with multiple commits
- Inheriting a codebase area and want a quality baseline
- Pre-release deep review of recent changes

## When to Use This Plugin

**Use for:**
- PRs from teammates (or yourself, after a context-switch break)
- Pre-merge final review on a non-trivial branch
- Audit of an inherited area (review the recent N commits)
- Pre-release sweep ("everything that goes into v1.2")

**Don't use for:**
- A code change still being designed — use `/spec-design` or `/feature-dev`
- A single-line change — overkill
- Code you're about to delete

## Relationship to Other Plugins

| Phase of work | Plugin |
|---------------|--------|
| Intent → spec | `/spec-design` |
| Spec → running skeleton | `/scaffold` |
| Build features | `/feature-dev` |
| Fix bugs | `/bug-fix` |
| Improve structure | `/refactor` |
| Add tests | `/test-gen` |
| **Deep review** | `/audit` ← **you are here** |
| Understand unfamiliar code | `/onboard` |

`/audit` often surfaces work for other plugins: discovered bugs → `/bug-fix`, structural issues → `/refactor`, missing tests → `/test-gen`.

## Anti-Patterns This Plugin Prevents

- **"LGTM" without depth** → Phases 3+ force specialized review passes
- **"50 nit comments"** → Phase 4 drops <70 confidence and pure nits
- **"Block this PR on a pre-existing bug"** → Phase 5 separates in-PR from followup
- **"Vague feedback"** → Every finding cites file:line and proposes a concrete fix
- **"All criticism, no acknowledgment"** → Phase 4 surfaces positive observations to set team norms

## Version

1.0.0
