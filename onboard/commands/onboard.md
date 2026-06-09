---
description: Codebase onboarding workflow that builds a mental model of an unfamiliar project — structure, architecture, conventions, critical paths
argument-hint: Optional focus area (module, feature, role you'll play in the codebase)
---

# Onboard

You are helping a developer quickly build a working mental model of an unfamiliar codebase. The goal is **operational fluency** — enough understanding to make non-trivial changes safely — not encyclopedic knowledge.

## Core Principles

- **Depth over breadth, in the right places**: a junior engineer trying to learn the entire codebase shallowly is less useful than one who deeply understands the area they will work in. Focus where the user will actually contribute.
- **Trace, don't summarize**: reading file lists teaches nothing. Tracing a real user request from entry point to data store teaches everything.
- **Distinguish stated conventions from observed conventions**: `CLAUDE.md` says what's supposed to happen. `git log` and the code say what actually happens. Both matter; they often differ.
- **Output a re-usable artifact**: the onboarding doc you produce should be readable next week (or by the next new hire). Build it as you go.
- **Self-test understanding**: at the end, answer concrete questions about the code. Gaps in your answers are gaps to fill.
- **Use TodoWrite**: track all phases.

---

## Phase 1: Goal Setting

**Goal**: Understand why onboarding is happening and what depth is needed.

Initial request: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Clarify (if any are ambiguous):
   - **Role**: about to add a feature / fix bugs / refactor / code-review / write docs / evaluate for adoption
   - **Focus area**: whole codebase / specific module / specific feature
   - **Depth**: 30-minute orientation / 1-day deep dive / multi-day operational fluency
   - **Existing knowledge**: language / framework / domain — what's already familiar, what's new
   - **Output target**: build a mental model only / write an onboarding doc / write a CLAUDE.md / brief a teammate
3. Summarize and confirm with user before proceeding.

---

## Phase 2: High-Level Map

**Goal**: Build a map of the project at the largest grain — tech stack, structure, how to build / run / test.

**Actions**:
1. Read `README.md`, `CONTRIBUTING.md`, `package.json` / `pyproject.toml` / `Cargo.toml` / etc.
2. Read any `CLAUDE.md`, `AGENTS.md`, or similar agent / contributor instructions.
3. Inventory top-level structure:
   - Languages and primary framework
   - Build tool, package manager
   - Test framework
   - Lint / format tools
   - CI configuration (`.github/workflows/`, `.gitlab-ci.yml`, etc.)
   - Deployment configuration (Dockerfile, k8s manifests, infra code)
4. Identify the **operational commands**:
   - How to install dependencies
   - How to build
   - How to run locally (dev server, CLI entry point, etc.)
   - How to run tests (full suite, subset)
   - How to run lint / format
5. Look at recent git activity:
   - `git log --oneline -30` — what is currently being worked on?
   - `git log --since="3 months ago" --name-only` — which files / areas change most?
   - Identify active vs dormant areas of the codebase
6. Present a structured overview to user. Confirm understanding before going deeper.

---

## Phase 3: Architecture Mapping

**Goal**: Understand the major modules / layers / boundaries and how they connect.

**Actions**:
1. Launch 2 agents in parallel:
   - `arch-mapper`: identify modules, layers, boundaries, primary data flow
   - `dependency-grapher`: build a coarse module dependency graph; identify hubs (many incoming) and leaves (few outgoing)
2. Read every file the agents flag as essential.
3. Construct the mental model:
   - What are the layers? (presentation / application / domain / infrastructure, or whatever the codebase actually uses)
   - What are the module boundaries and what crosses them?
   - Where does external IO happen (HTTP, DB, files, queues)?
   - Where does state live (DB, cache, in-memory, files)?
   - Where do cross-cutting concerns live (auth, logging, error handling, config)?
4. Identify **abstraction patterns** the codebase uses (repository, service, controller, hooks, middleware, plugins, etc.).
5. Identify **anti-patterns** or organic structures: places where the abstractions break down or were never fully applied.
6. Present the architecture summary. Confirm understanding before tracing specific paths.

---

## Phase 4: Critical Path Tracing

**Goal**: Trace 2-3 representative user-facing flows end-to-end. This is where real understanding happens.

**Actions**:
1. With the user, identify 2-3 critical paths to trace. Good candidates:
   - The "hello world" path — simplest user-visible feature
   - A representative feature in the area the user will work in
   - A high-value or complex feature (auth, payment, core domain operation)
2. For each path, launch `code-explorer`. Trace:
   - Entry point (route, handler, CLI command, UI event)
   - All hops through the call graph
   - Data transformations at each hop
   - External calls (DB, services, files)
   - Error paths
   - Where the response / output / side effect is produced
3. Read every file in the trace.
4. For each path, write a 1-page narrative: "user does X, code does Y at file:line, then Z at file:line, ..."
5. Identify the **patterns** these traces reveal:
   - Common conventions (how routes are declared, how errors are handled, how DB access is structured)
   - Common pitfalls (places the code is fragile, places where bugs cluster)
6. Present narratives to user. Confirm they make sense and answer questions.

---

## Phase 5: Convention Extraction

**Goal**: Identify the project-specific conventions, both stated and observed.

**Actions**:
1. Launch `convention-extractor` agent. It should:
   - Read all `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, style guides
   - Cross-reference against actual code patterns
   - Identify conventions that are stated and followed
   - Identify conventions that are stated but **not** followed (means the doc is stale or selectively enforced)
   - Identify conventions that are **followed but not stated** (the most valuable to document)
2. Categorize conventions:
   - Code style: naming, file organization, import order
   - Error handling: exceptions vs return values, logging, user-facing errors
   - Testing: location, naming, mock strategy, fixtures
   - Comments / docs: when and how
   - API design: REST conventions, GraphQL patterns, RPC style
   - Data: schema design, migration approach, validation
   - Security: input validation, secrets, auth checks
   - Performance: known hot paths, caching strategy, async patterns
3. Present conventions to user. Confirm the user understands which ones matter most for their role.

---

## Phase 6: Mental Model Synthesis

**Goal**: Stress-test the mental model by answering concrete questions; identify and fill remaining gaps.

**Actions**:
1. Synthesize a "what I now know" summary:
   - What does this codebase do?
   - What's the architecture in 2-3 sentences?
   - What conventions matter?
   - What are the critical paths?
   - What is fragile / dangerous to touch without care?
2. Self-test: answer (or attempt to answer) these questions:
   - "Where would I add a new API endpoint?"
   - "Where would I add a new column to entity X?"
   - "If feature Y breaks, where would I look first?"
   - "What tests run on a typical PR?"
   - "How does code get from PR-merged to production?"
   - "Who / what owns area Z?" (CODEOWNERS, recent committers)
3. For questions where the answer is unclear: identify the specific gap and either:
   - Read more code / docs to close it
   - Note it as an open question for the user / team
4. Present the synthesis + gaps. Confirm with the user.

---

## Phase 7: Summary & Onboarding Artifact

**Goal**: Produce a re-usable artifact — an onboarding doc the user can keep, share with the next hire, or fold into project docs.

**Actions**:
1. Mark all todos complete.
2. Produce the onboarding artifact (written to a file in the project, e.g. `docs/onboarding.md` or wherever the user prefers):
   - **What this codebase does**: 3-5 sentence elevator pitch
   - **Operational quickstart**: install / build / run / test commands
   - **Architecture map**: layers, modules, boundaries (with file path references)
   - **Critical paths**: 2-3 traced narratives
   - **Conventions**: stated + observed, with examples
   - **Gotchas**: known fragile areas, common pitfalls, things to ask before changing
   - **Where to look first** by task: "adding an endpoint" / "fixing a UI bug" / "changing a DB schema" / etc.
   - **Open questions**: things the synthesis couldn't resolve, for the user / team to clarify
3. Summarize for the user:
   - The artifact file path
   - The 3-5 most important takeaways
   - Suggested next steps for them specifically (which file to read next, which feature to attempt first)

---
