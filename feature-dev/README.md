# Feature Development Plugin

A disciplined, agent-assisted workflow for adding features to an existing codebase. The reference plugin in this family — siblings (`bug-fix`, `refactor`, `audit`, etc.) share the structural pattern.

## Philosophy

Feature work fails for predictable reasons:
- The codebase is misunderstood → the new code doesn't fit
- Ambiguities are deferred → discovered mid-implementation, cost 10x more
- A single architecture is proposed → no conscious choice is made
- Implementation starts before approval → rework when the user picks differently

This plugin enforces the discipline that prevents these failures:
- **Understand before acting** — every file flagged by an explorer gets read
- **Clarify before designing** — Phase 3 is a hard gate
- **Multiple architectures, then one** — 2-3 framings, user chooses consciously
- **No implementation without approval** — Phase 5 is gated on Phase 4 sign-off

## Command: `/feature-dev`

```bash
/feature-dev Add user authentication with OAuth
```

Or:
```bash
/feature-dev
```

The command walks 7 phases interactively.

## The 7-Phase Workflow

### Phase 1: Discovery
Pin down what / why / for whom / constraints. Restate and confirm before exploring.

### Phase 2: Codebase Exploration
Launches 2-3 `code-explorer` agents in parallel on different aspects. **Reads every file each agent flags as essential** — agent summaries are not substitutes.

### Phase 3: Clarifying Questions
**Hard gate.** Lists all ambiguities across edge cases / errors / integration / scope / compatibility / performance / UX. Waits for answers before designing.

### Phase 4: Architecture Design
Launches 2-3 `code-architect` agents with different framings (minimal / clean / pragmatic). Presents comparison table + recommendation. **Waits for explicit choice.**

### Phase 5: Implementation
Builds the chosen architecture in commit-sized steps. New ambiguity surfaced mid-flight → stops and asks. Smells discovered in adjacent code → filed as follow-ups, not fixed here.

### Phase 6: Quality Review
Launches 3 `code-reviewer` agents in parallel (simplicity / bugs / conventions). Drops <75 confidence findings. Distinguishes in-PR vs pre-existing. User decides per finding.

### Phase 7: Summary
Documents what was built, architecture chosen, files modified, decisions worth remembering, out-of-scope items filed as follow-ups. Suggests a commit message that names the capability.

## Agents

### `code-explorer` (yellow)
Traces a feature end-to-end — entry points, call chains, data flow, state, integrations — and returns a structured map + the 5-10 essential files to read. Will not recommend changes; only maps.

### `code-architect` (green)
Produces a complete implementation blueprint for one framing (the launching prompt picks the framing). Specifies file paths, signatures, integration points, build sequence, and explicit trade-offs. Commits to one approach.

### `code-reviewer` (red)
Reviews recently-written code in one focus (simplicity / bugs / conventions). Confidence-filtered (>=75). Distinguishes in-PR from pre-existing. Drops style preferences not backed by `CLAUDE.md`.

## When to Use This Plugin

**Use for:**
- Features that touch multiple files
- Features requiring architectural decisions
- Integrations with existing patterns where the right shape isn't obvious
- Work where requirements are partially unclear

**Don't use for:**
- One-line changes or trivial edits
- Bugs (use `/bug-fix`)
- Restructuring existing code without behavior change (use `/refactor`)
- Brand-new projects (use `/scaffold`)

## Relationship to Sibling Commands

| Command | Starting point | Critical gate | Always produces |
|---------|----------------|---------------|-----------------|
| `/feature-dev` | "Build X" | Phase 3 clarifying questions | New capability + architecture decision record |
| `/bug-fix` | "Something broke" | Phase 2 reproduction | Root cause + regression test |
| `/refactor` | "This code needs restructuring" | Phase 2 safety net | Behavior preserved + cleaner structure |
| `/audit` | "Review this PR / branch" | Phase 3 multi-pass | Severity-tagged finding list |
| `/test-gen` | "This code is undertested" | Phase 4 mutation check | Meaningful tests (not coverage padding) |
| `/onboard` | "I'm new to this codebase" | Phase 4 path tracing | Operational mental model |
| `/spec-design` | "I have a fuzzy idea" | Phase 5 risk mapping | Spec doc + milestones |
| `/scaffold` | "New project from zero" | Phase 5 baseline verification | Walking skeleton + CLAUDE.md |

## Anti-Patterns This Plugin Prevents

- **"Started coding before fully understanding"** → Phase 2 mandates reading every flagged file
- **"Discovered the requirement was ambiguous halfway through"** → Phase 3 surfaces ambiguities upfront
- **"I just picked an architecture and went with it"** → Phase 4 forces 2-3 framings + explicit user choice
- **"Fixed three unrelated things while I was in there"** → Phase 5 files them as follow-ups instead
- **"Review found 40 things and we ignored them all"** → Phase 6 confidence-filters and severity-tags

## Manual Agent Invocation

The agents are also usable standalone:

```
"Launch code-explorer to trace how authentication works"
"Launch code-architect to design the caching layer with a clean framing"
"Launch code-reviewer to check my recent changes for bugs"
```

## Version

1.0.0
