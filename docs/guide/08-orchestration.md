# Chapter 8: Orchestration

Orchestration is where the superkit's components work together. Commands dispatch agents in parallel, collect results, and produce unified reports. This chapter explains how the three main orchestrators -- `/dev`, `/review`, and `/audit` -- work internally.

## The /dev Pipeline: 16 Phases

`/dev <task>` is the full development orchestrator. It triggers **automatically** for all code-changing tasks (always-on via `dev-workflow.md` rule). Phase 1 complexity assessment (5 factors: file count, line changes, novelty, risk, ambiguity) determines which phases to skip. On Standard and Complex tasks Phase 1 also asks up to 5 clarifying questions in one message when the answer would change the plan or the Sprint Contract; everything not asked is recorded as an explicit assumption.

```
Phase 0: Read Docs      Read architecture docs relevant to task scope
                        |
Phase 1: Understand     Detect stack, parse task, assess complexity (5 factors), search patterns, clarify unknowns (≤5 questions)
                        |
Phase 2: Architect      [Complex only] Dispatch architect: compare viable approaches, recommend one
                        |
Phase 3: Pseudocode     [Complex only] Draft pseudocode for core algorithm before full plan
                        |
Phase 4: Plan           Output structured checklist (DB, backend, frontend, docs)
                        |
Phase 5: Contract       Generate Sprint Contract — testable acceptance criteria (MUST/SHOULD)
                        |
Phase 6: Validate Plan  Dispatch plan-checker — PASS/REVISE/BLOCK
                        |
Phase 7: Implement      Execute plan in dependency order (migration → repo → service → handler → routes → UI)
                        |
Phase 8: Evaluate       Dispatch evaluator — conditional GAN loop (PROCEED/ITERATE/ESCALATE)
                        |
Phase 9: Verify         Dispatch health-checker or run compiler directly
                        |
Phase 10: Test          Dispatch test-generator agent, run generated tests
                        |
Phase 11: Verify Goals  Dispatch goal-verifier — EXISTS → SUBSTANTIVE → WIRED → DATA-FLOW
                        |
Phase 12: Review        Dispatch reviewer agents in parallel based on changed file types
                        |
Phase 13: Critic        [Complex only] Final quality gate: security, new-hire, ops perspectives
                        |
Phase 14: Document      Update docs; dispatch docs-reviewer (read-only gate: no MISSING)
                        |
Phase 15: Report        Summary table + metrics: files, tests, review, contract score, agent dispatches
```

Key design decisions:

- **Always-on**: `/dev` triggers automatically for all code-changing tasks. Phase 1 complexity assessment (5 factors) determines which phases to skip (simple tasks skip 2, 3, 5, 6, 8, 11, 13; standard tasks skip 2, 3, 13; complex tasks run all).
- **ADR nudge in Phase 2**: when the chosen architecture has real alternatives and lasting consequences (framework, data model, protocol, security choice), `/dev` appends an Architecture Decision Record from `docs-templates/adr-template.md` recording the rejected options and why — skipped for trivial or easily-reversible choices.
- **Sprint Contract (Phase 5)**: testable acceptance criteria defined BEFORE coding. Evaluator checks these in Phase 8.
- **Conditional GAN loop (Phase 8)**: evaluator scores the contract → ITERATE: fix and re-evaluate (max 2–3 passes) → ESCALATE (a MUST needs a contract or design decision, or stalls): architect reviews the evaluation report, once per task; a second ESCALATE goes to the user.
- **Dependency order in Phase 7**: migrations before repos, repos before services, services before handlers.
- **Solution Ladder in Phase 7**: before writing any new code, Claude walks the ladder from the coding-style rule and stops at the first rung that holds — not needed (YAGNI) → reuse in codebase → stdlib → native platform feature → installed dependency, with a new dependency the last resort.
- **Ordered phases, parallel reviewers**: Phase 10 tests precede Phase 11 goal verification and Phase 12 review. Reviewers within Phase 12 may run in parallel, selected by the changed scope. Phase 14 documentation follows review and any required critic gate.
- **Gate between phases**: if Phase 9 (verify) fails, Claude fixes errors before Phase 10 (test).
- **Critic as independent evaluator**: Phase 13 evaluates from security, new-hire, and ops perspectives — different from domain-specific reviewers in Phase 12.

## How /review Works

`/review` is the unified code review command. Its internal flow:

### Step 1: Detect changed files

```
/review             --> git diff --name-only HEAD~1
/review main        --> git diff --name-only main...HEAD
/review PR#42       --> gh pr diff 42 --name-only
/review --full      --> git ls-files (all tracked files)
```

It first resolves and records the base and head for that target (stopping with `REVIEW NOT RUN` when the base cannot be resolved), then gathers structured context from that same target: diff stat, full diff hunks, and recent commits (for intent). In PR mode these come from the PR via `gh`, not from the local checkout.

### Step 2: Map files to agents

Each file extension/path maps to one or more reviewer agents:

| Pattern | Agents dispatched |
|---------|-------------------|
| `*.go` (not tests, not migrations) | go-reviewer, security-scanner |
| `*.sql` in migrations/ | migration-reviewer, database-reviewer |
| Data-access files (`*_repo.go`, repositories) | database-reviewer |
| `*.tsx` | ts-reviewer, design-system-reviewer |
| `*.vue`, `*.svelte` | design-system-reviewer |
| `*.ts` | ts-reviewer |
| `*.py` | py-reviewer, security-scanner |
| `*.rs` | rs-reviewer |
| `**/bot*/**` | bot-reviewer |

Rules:
- Each agent is dispatched **at most once** even if 50 Go files changed
- Only agents present in `.claude/agents/` are dispatched
- If no files match any pattern, the review stops with "No reviewable changes"

### Step 3: Parallel dispatch

All triggered agents run simultaneously. Each agent receives a filtered diff containing only the file hunks relevant to it:

- go-reviewer gets only `*.go` hunks
- ts-reviewer gets only `*.ts` and `*.tsx` hunks
- security-scanner gets all hunks (cross-cutting)

### Step 4: Collect and deduplicate

After all agents finish, results are merged:

1. If two agents flag the same `file:line`, keep the higher-severity finding
2. Group findings by severity: Blocking > Important > Nit
3. Produce a summary table showing each agent's finding counts and status (PASS/WARN/FAIL)

## How /audit Works

`/audit` dispatches specialized audit agents:

```
/audit frontend    --> audit-frontend
/audit backend     --> audit-backend
/audit security    --> security-scanner
/audit infra       --> audit-infra
/audit all         --> all 4 agents in parallel (default)
```

Each audit agent runs its full checklist against the codebase (not just changed files). The output is a unified report with per-agent sections and a grand summary table.

## Parallel Dispatch Mechanics

When a command says "dispatch agents in parallel," it means Claude sends multiple Agent tool calls in a single message. Claude Code's runtime executes them concurrently.

```
Message from Claude:
  [Agent call 1: go-reviewer with prompt "Review these Go files..."]
  [Agent call 2: ts-reviewer with prompt "Review these TS files..."]
  [Agent call 3: security-scanner with prompt "Scan all files..."]

--> All three run simultaneously in separate sub-conversations
--> Results return to the command's conversation
```

Guidelines for parallel dispatch:

- **Independent agents only**: agents that do not depend on each other's output
- **Shared context injection**: each agent gets the relevant subset of the diff
- **No cross-talk**: agents cannot see each other's findings during execution
- **Collection happens after**: the command waits for all agents to complete, then merges

## Collecting and Merging Results

After agents return, the orchestrator command:

1. **Merges** all findings into a single list
2. **Deduplicates** by `file:line` -- if multiple agents flag the same location, the highest severity wins
3. **Groups by severity** for the final report:

```
### Blocking
- [security-scanner] auth/handler.go:42 -- Missing auth middleware on /v1/admin/users

### Important
- [go-reviewer] services/feed/service.go:118 -- rows.Err() not checked after the loop

### Nit
- [ts-reviewer] components/Card.tsx:15 -- useMemo wraps a constant; remove it (no memo child, sized work or hook dependency)
```

4. **Summary table**:

```
| Agent | Blocking | Important | Nit | Status |
|-------|----------|-----------|-----|--------|
| go-reviewer | 0 | 1 | 0 | WARN |
| ts-reviewer | 0 | 0 | 1 | PASS |
| security-scanner | 1 | 0 | 0 | FAIL |
```

## Error Handling

| Scenario | What happens |
|----------|-------------|
| Agent times out | Reported as "Agent timed out" in its section; other agents' results still used |
| Agent returns no findings | Reported as "Clean -- no issues found" |
| Two agents conflict | Higher-severity finding wins; both agent names shown |
| Agent not found in .claude/agents/ | Skipped with a note: "Agent unavailable" |
| All agents return clean | Overall verdict: PASS |
