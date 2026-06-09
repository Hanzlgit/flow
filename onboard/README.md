# Onboard Plugin

A disciplined, agent-assisted workflow for building a working mental model of an unfamiliar codebase. Sibling plugin to `feature-dev`, `bug-fix`, `refactor`, `test-gen`.

## Philosophy

Codebase onboarding fails for predictable reasons:
- Reading file lists and READMEs without tracing actual flows → no operational understanding
- Trying to learn the entire codebase before contributing → demotivating and inefficient
- Trusting documentation that's stale, while missing unstated-but-real conventions
- Building a model in your head that decays in a week with nothing written down
- Skipping the "where does state live, where does IO happen" questions that catch bugs later

This plugin enforces the discipline that prevents these failures:
- **Trace real flows end-to-end** — that's where understanding actually forms
- **Stated vs observed conventions** — surface both; flag divergences
- **Self-test the model** — answer concrete "where would I look first" questions
- **Produce an artifact** — an onboarding doc that the user (or next hire) can re-read

## Command: `/onboard`

```bash
/onboard I'm about to work on the billing module
```

Or:
```bash
/onboard
```

## The 7-Phase Workflow

### Phase 1: Goal Setting
Define the user's role (feature / bug / refactor / review), focus area, depth (30-min orient → multi-day fluency), existing knowledge, output target.

### Phase 2: High-Level Map
Read `README` / `CONTRIBUTING` / `CLAUDE.md` / `package.json` / etc. Inventory tech stack, build / run / test commands, CI / deploy config. Look at recent git activity to identify active vs dormant areas.

### Phase 3: Architecture Mapping
Launches `arch-mapper` + `dependency-grapher` in parallel. Maps layers, modules, boundaries, IO sites, state locations, abstraction patterns, organic / legacy structures, and module dependency graph (hubs / leaves / bridges / cycles).

### Phase 4: Critical Path Tracing
Pick 2-3 representative user-facing flows. Launches `code-explorer` on each. Trace entry → all hops → IO → response. Write one-page narratives. **This is where real understanding forms.**

### Phase 5: Convention Extraction
Launches `convention-extractor`. Distinguishes:
- **Stated and followed** (safe to rely on)
- **Stated but not followed** (stale docs / aspirational)
- **Followed but not stated** (most valuable to surface)

Across axes: naming, imports, error handling, logging, API design, testing, async, config, migrations.

### Phase 6: Mental Model Synthesis
Self-test with concrete questions: "Where would I add an endpoint?" "If feature Y breaks, where do I look?" "How does code get to production?" Gaps in answers = gaps to fill before declaring done.

### Phase 7: Summary & Onboarding Artifact
Writes an onboarding doc (e.g., `docs/onboarding.md`):
- Elevator pitch
- Operational quickstart
- Architecture map (with file paths)
- Critical path narratives
- Conventions (stated + observed)
- Gotchas / fragile areas
- "Where to look first" by task
- Open questions for the team

## Agents

### `arch-mapper` (cyan)
Produces an architecture map at the right altitude — high enough to summarize in 1-2 paragraphs, detailed enough to be actionable. Identifies layers (in the codebase's own terms), modules, IO sites, state locations, abstraction patterns, and organic / legacy structures.

### `dependency-grapher` (pink)
Builds the actual module-level dependency graph from imports. Classifies modules (hub / leaf / bridge / isolated), finds cycles, identifies coupling hotspots. Output: what to be careful changing, what's safe to change.

### `convention-extractor` (yellow)
Reads docs (`CLAUDE.md` etc.) AND the code. Classifies every convention as stated-and-followed / stated-but-not-followed / unstated-but-followed. The third category is the most valuable — it's the implicit knowledge the team carries.

## When to Use This Plugin

**Use for:**
- Joining a new team / codebase
- Inheriting an unfamiliar module from a departing teammate
- Evaluating a codebase for adoption (acquisition, vendor selection)
- Resuming work on a project that's been dormant
- Preparing to write a `CLAUDE.md` for an undocumented project

**Don't use for:**
- A codebase you already know well
- "Just tell me about this file" — use Read directly
- Researching a specific question — use `Explore` agent

## Relationship to Other Plugins

| Aspect | `feature-dev` | `bug-fix` | `refactor` | `test-gen` | `onboard` |
|--------|---------------|-----------|------------|------------|-----------|
| Starting point | Build X | Bug | Hard to change | Untested | Unfamiliar |
| Changes code? | Yes | Yes | Yes | Yes | **No** (read-only investigation) |
| Always produces | Feature | Root cause + test | Same behavior, cleaner | Tests | **Mental model + doc artifact** |
| Often runs before | — | — | — | refactor | feature-dev / bug-fix / refactor in new area |

`/onboard` is read-only. It produces understanding (and a document), not code changes. Often a precursor to other plugins.

## Anti-Patterns This Plugin Prevents

- **"I read the README, I'm good"** → Phase 4 forces tracing real flows
- **"Trust the docs"** → Phase 5 flags stated-but-not-followed conventions
- **"My mental model is in my head, that's fine"** → Phase 7 forces a written artifact
- **"I'll figure out conventions as I go"** → reviewers send code back; Phase 5 surfaces them upfront
- **"Understanding will come once I start coding"** → it does, but mostly as expensive surprises; the prep pays off

## Version

1.0.0
