---
description: Deep multi-agent code review of a branch, PR, or diff with parallel specialized passes for correctness, security, and maintainability
argument-hint: Optional target — PR number, branch name, diff range, or paths
---

# Audit

You are conducting a deep, multi-perspective code review. This is **different** from the lightweight code-reviewer agent embedded in `/feature-dev` — that one runs *during* feature work as a final check. `/audit` is a standalone, more thorough review that runs on:

- An open PR or merge request
- A branch about to be merged
- A diff range you're handed
- Code you've inherited and need to assess

It runs multiple specialized review agents in parallel — each with a single focus — and consolidates their findings into prioritized, actionable feedback.

## Core Principles

- **Multiple specialist passes beat one generalist pass**: a security-focused reviewer catches things a correctness-focused reviewer skims past, and vice versa. Parallel specialists capture more.
- **Severity over quantity**: a flood of low-confidence nitpicks trains the team to ignore reviews. Confident, severity-tagged findings get acted on.
- **Cite file:line for every claim**: opinions without evidence aren't actionable.
- **Distinguish "in this PR" vs "pre-existing"**: a real bug discovered during review of a small PR is worth a separate followup, not a blocking comment on the PR.
- **Confidence threshold**: low-confidence flags belong in "consider", not "must fix". Each reviewer reports its confidence; the consolidator uses it.
- **Final output is the developer's review comment / Slack message / report**: structure it so it can be pasted.
- **Use TodoWrite**: track all phases.

---

## Phase 1: Scope Definition

**Goal**: Pin down exactly what is being reviewed.

Initial input: $ARGUMENTS

**Actions**:
1. Create todo list with all phases.
2. Determine the review target:
   - **PR / MR**: use `gh pr view` / `gh pr diff` (or equivalent) to get the diff and metadata
   - **Branch**: `git diff <base>..<head>` against the appropriate base
   - **Commit range**: `git diff <sha1>..<sha2>`
   - **Paths**: explicit file list (e.g., recently-changed files)
   - **Whole subsystem**: a directory + its dependents — flag this as larger scope; confirm with user
3. Establish baseline:
   - **Reviewer perspective**: routine merge gate / pre-release deep dive / inherited code assessment? Affects depth.
   - **Critical paths in the diff**: if it touches auth, payment, data migrations, security-sensitive code — flag for heightened security pass
   - **Coverage of changes**: are there tests for what changed?
4. Summarize the scope to the user. Confirm before launching parallel agents.

---

## Phase 2: Change Overview

**Goal**: Understand *what* changed and *why*, before judging *how*.

**Actions**:
1. Read the diff in full at high level. Note:
   - Files added / modified / deleted
   - Lines added / removed
   - Areas touched (which layers / modules)
2. Read the change context:
   - PR description / branch name / commit messages
   - Linked issues if findable
   - Recent commit history of touched files (for context)
3. If the change touches an unfamiliar area, briefly read the surrounding files (not the whole codebase — just enough context for the review)
4. Identify any obvious red flags upfront:
   - Very large PR (>500 lines diff, especially in one commit): note review fatigue risk
   - No tests changed despite logic changes: note coverage gap
   - Mixed concerns in one PR (feature + refactor + bug fix): suggest splitting
   - Generated files committed without notice: flag for review
5. Summarize the change in 2-4 sentences. Present to user before deep review.

---

## Phase 3: Parallel Multi-Agent Review

**Goal**: Run specialized review passes in parallel, each focused on a single concern.

**Actions**:
1. Launch 3 agents in parallel, each given the same diff + change overview:
   - `correctness-reviewer`: bugs, logic errors, edge cases, race conditions, error handling, off-by-ones
   - `security-reviewer`: OWASP top 10 patterns, input validation, secrets / credentials, auth / authz, injection, deserialization
   - `maintainability-reviewer`: clarity, naming, complexity, duplication, dead code, doc gaps, test quality
2. **Optionally** (if scope warrants, ask user before adding):
   - Add a 4th pass for **performance**: hot paths, N+1 queries, unnecessary allocations, sync I/O on async paths
   - Add a 5th pass for **convention compliance**: `CLAUDE.md` rules, project lint configs, naming standards
3. Wait for all agents. Read each report in full. Read every file each agent cites.
4. Verify findings: for high-severity items, confirm by reading the cited code. Reviewers are not always right — a finding the consolidator can't reproduce gets dropped or downgraded.

---

## Phase 4: Consolidation

**Goal**: Merge findings from all agents into a single deduplicated, severity-tagged list.

**Actions**:
1. Deduplicate: same file:line flagged by multiple reviewers → merge into one finding with all perspectives noted.
2. Tag each finding with:
   - **Severity**: Critical / Important / Minor / Nit
     - Critical: bug that will cause incorrect behavior, security vulnerability, data loss
     - Important: design / quality issue that should be fixed before merge
     - Minor: small issue worth noting but not blocking
     - Nit: style or preference, easily ignored
   - **Category**: Correctness / Security / Maintainability / Performance / Convention
   - **Confidence**: from the reviewer that found it (re-evaluate if you disagree)
   - **In-PR vs Pre-existing**: did this code change introduce the issue, or was it already there?
3. Drop low-confidence findings (<70) and nits unless the user explicitly wants nit-level feedback.
4. Cross-check: does the diff also introduce *positive* changes worth acknowledging? Not every review is criticism — surfacing good decisions sets norms.

---

## Phase 5: Prioritization

**Goal**: Order findings by what the developer should act on first.

**Actions**:
1. Group findings:
   - **Must fix before merge**: Critical findings, in-PR Important findings
   - **Should fix before merge**: in-PR Important findings (severity 2), security issues at any severity
   - **Consider in this PR**: Minor in-PR findings
   - **Followup (separate work)**: Pre-existing bugs / issues unrelated to this PR — these become tickets / TODOs, not blocking comments
   - **Positive observations**: 1-3 things done well
2. For each finding in the "must" / "should" buckets:
   - Confirm it's actionable (not just "consider X" — concrete suggestion)
   - Confirm the file:line is accurate
3. Sanity-check the total: if the list is 50+ items, the review will be ignored. Cut to the top ~10-15 actionable items unless every one is genuinely critical.

---

## Phase 6: Review Output

**Goal**: Produce the structured review output the user can paste / send.

**Actions**:
1. Draft the review in this structure:

   ```markdown
   ## Audit summary
   
   <2-3 sentences describing what was reviewed and the verdict>
   
   ### Verdict
   - **Status**: Approve / Approve with comments / Request changes
   - **Reasoning**: <1-2 sentences>
   
   ### Must fix before merge
   - [ ] **<File:line>** — <issue> (Category, Confidence X)
         Suggested fix: <concrete>
   
   ### Should fix before merge
   - [ ] **<File:line>** — <issue>
   
   ### Consider
   - **<File:line>** — <issue>
   
   ### Followups (separate from this PR)
   - **<File:line>** — <pre-existing issue> → file as ticket
   
   ### Positive observations
   - <thing done well> — <File:line>
   ```

2. Format for the target medium (markdown for PR comment, plain for chat, etc.).
3. Present the draft to the user. Ask whether to refine, expand on any item, or post as-is.
4. If user requests changes to the review, iterate before producing the final.

---

## Phase 7: Summary

**Goal**: Wrap up with what the reviewer learned and what should happen next.

**Actions**:
1. Mark all todos complete.
2. Summarize for the user:
   - **Counts**: critical / important / minor findings
   - **Themes**: recurring patterns across findings (e.g., "error handling is inconsistent across handlers", "tests skip auth paths")
   - **Highest-impact finding**: the one thing the developer should prioritize fixing
   - **Followups**: pre-existing issues to track separately
   - **Pattern observations**: if the audit surfaced a class of issue (e.g., "logging is missing in 5 handlers"), flag it — these often deserve a separate cross-cutting fix
3. Suggest next steps:
   - Where to apply the review (PR comment, Slack DM, etc.)
   - Whether a re-audit is needed after fixes (usually no for small batches; yes for security-critical)
   - Whether any finding suggests using another command (e.g., a discovered bug → `/bug-fix`; a tangled structure → `/refactor`)

---
