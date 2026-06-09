---
description: Bootstrap a new project from a spec — stack selection, directory structure, engineering baseline, walking skeleton
argument-hint: Optional spec file path, or short project description
---

# Scaffold

You are helping a developer bootstrap a **new** project from zero. The end state of this command is a project that:
- Has a chosen, justified tech stack
- Has a clear directory structure and naming conventions
- Has a working engineering baseline (CI, lint, format, test runner, pre-commit)
- Has a **walking skeleton**: end-to-end minimal runnable that touches every layer
- Has a README that lets a new contributor get running in <10 minutes
- Has a CLAUDE.md so the next Claude session is productive immediately

Use this only once per project. After this, subsequent work uses `/feature-dev` and friends.

## Core Principles

- **Walking skeleton beats vertical slice**: a project that has hello-world working end-to-end (request → handler → DB → response, or equivalent) is more useful than a beautifully-built single component with no integration.
- **Baseline must actually enforce**: a CI config that doesn't fail on lint errors, or a test runner without any tests, is a fake baseline. Verify it can fail.
- **Choose stack consciously**: 2-3 options with trade-offs, not whatever was on top of mind.
- **Conventions early**: directory names, file naming, import order — set them now, when the project is small. Changing later costs N×.
- **Documentation that survives the founder**: README and CLAUDE.md should let someone new (or you in 6 months) reorient quickly.
- **Don't over-engineer day 1**: skip premature abstractions, optional services, "we might need this" tooling. Add when needed.
- **Use TodoWrite**: track all phases.

---

## Phase 1: Constraints Capture

**Goal**: Surface the constraints that narrow the stack choice.

Initial input: $ARGUMENTS (typically a spec file path or short description)

**Actions**:
1. Create todo list with all phases.
2. If a spec file path was provided, read it. Extract relevant constraints (target platform, performance, deployment, scale, audience).
3. Clarify with the user (if not in the spec):
   - **Target platform**: web app / native / CLI / mobile / library / multiple?
   - **Deployment target**: local-only / self-host (Docker / k8s / VPS) / managed cloud (Vercel / Render / Fly) / serverless (Lambda / CF Workers) / desktop installer / mobile store?
   - **Languages the user is most fluent in**, ranked
   - **Team size now and in 6 months**
   - **Quality bar**: prototype / production-quality from day one / phased
   - **Hard exclusions**: any tech they specifically don't want (and why)
   - **Soft preferences**: anything they'd like to use if it fits
   - **Hosting / runtime budget**: roughly
4. Summarize constraints. Confirm with user before stack selection.

---

## Phase 2: Stack Selection

**Goal**: Choose a stack consciously, with trade-offs visible.

**Actions**:
1. Launch `stack-selector` agent. It should produce 2-3 stack options:
   - One that matches the user's familiarity (lowest risk, fastest start)
   - One that matches the problem (might be a stretch, but better long-term fit)
   - Optionally one that splits the difference
2. For each, document:
   - Stack (language, runtime, primary framework, DB if applicable, deployment target)
   - Why this stack fits the constraints
   - What's good about it (ecosystem maturity, developer experience, deployment story)
   - What's painful (known sharp edges, learning curve, gotchas)
   - Concrete: what the user will likely struggle with
   - Lock-in: how hard to migrate later
3. Present the options + your recommendation.
4. **Ask the user to choose**. Wait for explicit selection.

---

## Phase 3: Reference Discovery

**Goal**: Find 1-2 reference implementations to model after — instead of inventing every convention.

**Actions**:
1. Identify well-regarded reference projects / templates / starter kits for the chosen stack:
   - Official starters (`create-next-app`, `cargo new`, `npm create vite`, etc.)
   - Community templates with strong opinions
   - The user's own past projects, if any, where conventions are familiar
2. Read / skim the structure of 1-2 references. Note:
   - Directory layout conventions
   - Module boundaries
   - Test file location and naming
   - Config file conventions
   - CI / lint / format setup
3. Present the references and which conventions to inherit. Confirm with user.

---

## Phase 4: Project Structure Design

**Goal**: Decide directory layout, naming, and module boundaries before any code is written.

**Actions**:
1. Sketch the top-level directory structure. Examples:
   ```
   <project>/
     src/            (or pkg/ or lib/ — match the stack)
     tests/          (or src/<module>/__tests__/ — match convention)
     scripts/
     docs/
     .github/workflows/  (or .gitlab-ci.yml etc.)
     README.md
     CLAUDE.md
     <stack config files>
   ```
2. Define module boundaries (even if minimal at this stage):
   - Entry point (`main.ts`, `index.py`, `cmd/server/main.go`)
   - Domain layer (where business logic lives)
   - Interface layer (HTTP / CLI / UI)
   - Storage / IO layer
3. Naming conventions:
   - File names (kebab-case / snake_case / PascalCase per stack)
   - Test file names (`foo.test.ts` / `test_foo.py` / `foo_test.go`)
   - Configuration approach (env vars + a `.env.example` / config files)
4. Document these decisions briefly. They will become a section of CLAUDE.md.
5. Present and confirm with user.

---

## Phase 5: Engineering Baseline

**Goal**: Set up CI, lint, format, test runner, pre-commit — and verify each actually catches what it should.

**Actions**:
1. Launch `baseline-enforcer` agent. It should:
   - Choose tools standard for the stack (formatter, linter, type-checker, test runner, pre-commit hook system)
   - Configure each with strict-but-reasonable defaults
   - Wire them into CI
2. **Verify each baseline tool can fail**:
   - Introduce a deliberate lint error → run lint → confirm fail → revert
   - Introduce a deliberate type error (if typed) → confirm fail → revert
   - Introduce a deliberate test failure → confirm fail → revert
   - Push a deliberately-broken commit branch through CI (if cheap to do) → confirm fail
3. **Verify pre-commit / pre-push hooks** if used: try to commit something that violates lint → confirm hook blocks → revert
4. Document the baseline in README:
   - How to install dependencies
   - How to run lint, format, test, type-check (each as a single command)
   - How CI runs them
5. Present what was set up + the verification evidence. Confirm with user.

---

## Phase 6: Walking Skeleton

**Goal**: Build the smallest end-to-end runnable that touches every layer.

**Actions**:
1. Launch `skeleton-builder` agent. It should implement:
   - For a web app: a single route that returns a hardcoded response, plus a single client page that fetches and renders it
   - For a CLI: a single subcommand that does one thing
   - For a library: a single exported function, with a test
   - For a service: a health endpoint + a startup log line + a graceful shutdown
2. The skeleton must include:
   - One real test (not commented out, not "TODO")
   - Logging at startup confirming the app is alive
   - The hello-world is actually wired through the *chosen architecture* — not bypassing layers
3. Run the skeleton locally. Confirm it works end-to-end (start, hit it, see output, shut down).
4. Run the test suite. Confirm it passes (and at least one test is non-trivial).
5. Commit the skeleton. The repo is now in a state any contributor can clone, run, and see working.

---

## Phase 7: Documentation

**Goal**: Produce README.md and CLAUDE.md so future-you and future-collaborators can pick up fast.

**Actions**:
1. Write `README.md` containing:
   - One-paragraph what / why
   - Prerequisites (versions of language runtime, OS notes)
   - Install dependencies (one command)
   - Run locally (one command)
   - Run tests (one command)
   - Project layout (1 paragraph summarizing the directory structure)
   - Where to start reading
   - Link to the spec from `/spec-design` if it exists
2. Write `CLAUDE.md` containing (this is for future Claude Code sessions):
   - One-line project summary
   - Tech stack
   - Commands: install / run / test / lint / format / deploy (each one line)
   - Directory conventions (where new code goes)
   - Naming conventions
   - Testing conventions (where tests live, what framework, what's mocked vs not)
   - "When you make changes" rules (run X before declaring done)
   - Any guardrails (do not commit secrets, do not bypass CI, etc.)
3. Commit both files.
4. Final summary to the user:
   - Project location
   - Stack chosen and why
   - Status: skeleton runs, baseline enforces, docs in place
   - Suggested next command: `/feature-dev` on milestone 1 from the spec (if a spec exists), or just `/feature-dev` to start building
5. Mark all todos complete.

---
