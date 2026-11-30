---
description: Incremental documentation update — detect drift, fix stale docs, add missing coverage; `design` records this session's design corrections in DESIGN.md
argument-hint: "[--fix-all | design]"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Agent
---

# Superkit Evolve — Incremental Documentation Update

Detect what is outdated or missing in the documentation of a project already using superkit, then fix it. Six drift checks → report → confirmed fixes → verified commit. `design` mode is separate: it records the design decisions of the current session.

## Mode

$ARGUMENTS

| Arguments | Mode | Behavior |
|-----------|------|----------|
| (empty) | interactive | Report issues in Step 7, ask before fixing |
| `--fix-all` | automatic | Print the Step 7 scan block, skip the prompt, fix everything except [UNKNOWN] |
| `design` (also `--design`) | design capture | Run "Design mode" below instead of Steps 1–9 |

## Hard Rules

1. Run ALL six checks (Steps 1–6) before reporting. A check whose command fails or whose value cannot be parsed records an **[UNKNOWN]** issue with the reason — never guess a value, never claim drift from an unparsed value.
2. Interactive mode: fix NOTHING until the user confirms in Step 7.
3. Touch only documentation and config: `docs/`, `CLAUDE.md`, `AGENTS.md`, `DESIGN.md`, `.claude/rules/`, `.claude/scripts/hooks/`. Never edit application source code.
4. Canonical architecture doc names are the shipped template names (Step 2 table): `api-reference.md`, `frontend-state.md`, etc. Do not check for or generate other spellings.
5. A fix counts as FIXED only after re-running the check that produced the issue and seeing it pass.
6. Use the portable commands below as written — they run on both macOS and Linux. Do not substitute `grep -P` or `stat -f` variants.
7. Zero issues is a valid result — emit the final report saying so; do not manufacture drift.

## Step 1 — Migration Counter Drift

```bash
# Count actual migrations
ACTUAL=$(find . -path "*/migrations/*" -name "*.up.sql" -not -path "*/node_modules/*" 2>/dev/null | wc -l | tr -d ' ')
# Extract claimed upper counter from CLAUDE.md: last NNN..NNN range on the first matching line, zero-padding stripped
CLAIMED=$(grep -E '[0-9]{3,}\.\.[0-9]{3,}' CLAUDE.md 2>/dev/null | head -1 | sed -n 's/.*\.\.0*\([1-9][0-9]*\).*/\1/p')
```

Branches (exactly one applies):
- `ACTUAL` is 0 but a `migrations/` directory exists → recount with `-name "*.sql"` (project without `.up/.down` split), then continue below.
- No migrations in the project at all → no issue, done.
- `CLAIMED` empty while `ACTUAL > 0` → issue `[UNKNOWN] Migration counter not parseable from CLAUDE.md (actual: $ACTUAL)`.
- `CLAIMED != ACTUAL` → issue `[DRIFT] Migration counter (CLAUDE.md: $CLAIMED, actual: $ACTUAL)`.
- `CLAIMED == ACTUAL` → no issue.

Done when: one branch recorded.

## Step 2 — Missing Architecture Docs

For each detected component, run the check:

| Component present | Expected doc | Check |
|-------------------|-------------|-------|
| `go.mod` or backend code | `backend-layers.md` | `test -f docs/architecture/backend-layers.md` |
| API route files | `api-reference.md` | `test -f docs/architecture/api-reference.md` |
| `migrations/` dir | `database-schema.md` | `test -f docs/architecture/database-schema.md` |
| Auth code | `auth-and-sessions.md` | `test -f docs/architecture/auth-and-sessions.md` |
| Frontend code | `frontend-state.md` | `test -f docs/architecture/frontend-state.md` |
| Docker/CI files | `deployment.md` | `test -f docs/architecture/deployment.md` |

Component present + check fails → issue `[MISSING] docs/architecture/<doc>`.

Done when: every row with a present component was tested.

## Step 3 — Tree Freshness

```bash
NEWEST_TREE=$(ls -t docs/trees 2>/dev/null | grep '^tree-.*\.md$' | head -1)
if [ -n "$NEWEST_TREE" ]; then
  NEWEST_TREE="docs/trees/$NEWEST_TREE"
  # Parentheses group the -name alternatives so -newer applies to ALL of them
  NEW_FILES=$(find . -newer "$NEWEST_TREE" \
    \( -name "*.go" -o -name "*.ts" -o -name "*.tsx" -o -name "*.py" \) \
    -not -path "*/node_modules/*" -not -path "*/.git/*" | wc -l | tr -d ' ')
fi
```

Branches:
- `NEWEST_TREE` empty → issue `[MISSING] No tree files in docs/trees/`.
- `NEW_FILES > 10` → issue `[STALE] Tree outdated — $NEW_FILES new source files since last generation`.
- Otherwise → no issue.

Done when: one branch recorded.

## Step 4 — Rule Path Validity

Verify every path referenced in `.claude/rules/documentation.md` still exists:

```bash
grep -o '`[^`]*`' .claude/rules/documentation.md 2>/dev/null | tr -d '`' | while read -r pattern; do
  case "$pattern" in
    */*) sh -c "ls -- $pattern" >/dev/null 2>&1 || echo "BROKEN PATH: $pattern" ;;  # sh -c expands globs in any parent shell
  esac
done
```

Only strings containing `/` are treated as paths; other backticked spans (commands, names) are skipped.

- Rule file absent → issue `[MISSING] .claude/rules/documentation.md not installed`.
- Each `BROKEN PATH` line → issue `[BROKEN] Rule path: <pattern>`.

Done when: rule file checked and every path-like span tested.

## Step 5 — New Components Without Docs

```bash
for dir in */ ; do
  d=${dir%/}
  case "$d" in node_modules|vendor|dist|build|docs|test|tests) continue ;; esac
  SRC=$(find "$d" \( -name "*.go" -o -name "*.ts" -o -name "*.tsx" -o -name "*.py" -o -name "*.rs" \) \
    -not -path "*/node_modules/*" 2>/dev/null | wc -l | tr -d ' ')
  if [ "$SRC" -ge 5 ] && ! ls docs/architecture 2>/dev/null | grep -Fq -- "$d"; then
    echo "UNDOCUMENTED: $d ($SRC source files)"
  fi
done
```

Then filter: drop any `UNDOCUMENTED` line whose directory is a conventional source root (`src`, `app`, `cmd`, `internal`, `pkg`, `lib`) already covered by an existing Step 2 doc (`backend-layers.md` for backend roots, `frontend-state.md` for frontend roots). Each remaining line → issue `[MISSING] No docs for <dir>/ component`.

Done when: every top-level code directory flagged or explicitly covered.

## Step 6 — CLAUDE.md Staleness

Read `CLAUDE.md` and run three sub-checks:
- **Versions** — compare each version in the tech-stack table against actual `go.mod` / `package.json`. Mismatch → issue `[DRIFT] CLAUDE.md stack table: <component> says X, actual Y`.
- **Coverage** — list `docs/architecture/` (Glob or `ls`); a doc on disk missing from the Architecture Reference table → issue `[DRIFT] Architecture table missing <doc>`.
- **Dead links** — a doc path referenced in CLAUDE.md that fails `test -f` → issue `[BROKEN] Dead reference: <path>`.

Done when: all three sub-checks ran.

## Step 7 — Report and Confirm

Print the scan block (both modes):

```
📊 superkit-evolve scan complete — 6/6 checks run

Found N issues:

  1. [DRIFT]   Migration counter: CLAUDE.md says 48, actual is 50
  2. [MISSING] No docs for workers/ component
  3. [STALE]   Tree outdated — 22 new files since last generation
  4. [BROKEN]  Rule path: services/feed/*.go → should be services/feed_engine/*.go
  5. [UNKNOWN] Migration counter not parseable from CLAUDE.md

Fix? [yes / issue numbers / no]
```

If `N == 0`: skip Steps 8–9, go straight to Output.

**Interactive mode** — handle the reply:

| Reply | Action |
|-------|--------|
| `yes` | fix every issue |
| issue numbers (e.g. `1 3`) | fix only those; mark the rest `SKIPPED (user)` |
| `no` / `skip` | fix nothing; mark all `SKIPPED (user)`; still emit the Output report |
| anything else | ask once more; still unclear → treat as `no` |

**--fix-all mode**: print the scan block without the final `Fix?` line; fix every issue without waiting. In BOTH modes, `[UNKNOWN]` issues are never fixed automatically — mark them `SKIPPED (needs human)`.

Done when: every issue has a decision (fix or skip).

## Step 8 — Fix

For each issue selected for fixing:

| Issue | Fix |
|-------|-----|
| Migration counter drift | Update the migration range in CLAUDE.md to the actual count |
| Missing architecture doc | Generate from code following the /superkit-init doc-generation procedure; use the canonical name from the Step 2 table |
| Stale tree | Regenerate `docs/trees/` using tree/find |
| Broken rule path | Grep for where the files moved, update the rule with the correct path |
| CLAUDE.md staleness | Re-read go.mod/package.json, update versions; sync the Architecture Reference table |
| New component without docs | Generate an architecture doc named `<component>-<topic>.md` |
| Dead architecture reference | Doc should exist → regenerate it; obsolete → remove the reference |

After each fix, re-run the Step 1–6 check that produced the issue: pass → `FIXED`; fail → retry the fix once; still failing → `SKIPPED (fix failed: <error>)`.

Done when: every selected issue is FIXED or SKIPPED (fix failed).

## Step 9 — Commit

Only when at least one issue is FIXED:

```bash
git add docs/ CLAUDE.md .claude/rules/ .claude/scripts/hooks/
git commit -m "docs: superkit-evolve — fix N documentation issues

Fixed:
- [list of fixes]

Co-Authored-By: Claude <noreply@anthropic.com>"
git rev-parse --short HEAD
```

Done when: commit created and sha captured, or no fixes were applied.

## Output

End with exactly this report:

```
✅ superkit-evolve complete

| # | Issue | Result |
|---|-------|--------|
| 1 | [DRIFT] Migration counter 48 → 50 | FIXED |
| 2 | [MISSING] No docs for workers/ | SKIPPED (user) |

Checks run: 6/6 · Found: 2 · Fixed: 1 · Skipped: 1
Commit: a1b2c3d
```

- `Found: 0` → table replaced by the line `No documentation drift detected.`
- No fixes applied → `Commit: none`.

## Design mode — `/superkit-evolve design`

It turns the design decisions the user made by correcting you into written rules. It runs instead of Steps 1–9; the Output format and the Done checklist belong to the drift modes, and `--fix-all` has no effect here. Hard Rules 3 and 7 apply; the others are drift-only.

Limits of this mode:

- The only source is this conversation: what the user told you to change, changed themselves, or chose. Your own view of good design is not a source.
- A reason is the user's or absent. You may offer a guess, labelled as one; an unconfirmed guess is never written.
- An item is written only after the user accepts it (`yes` or its number).
- Documentation only (Hard Rule 3): a decision that code could enforce is mentioned as a possible lint check, never implemented.

### E1 — List the decisions

One entry per decision, each with evidence you can show:

| Evidence | Counts when |
|----------|-------------|
| The user's message | it changes or confirms how the UI looks, moves or reads. Quote it only if the text is still visible verbatim |
| The user's edit to a file you wrote | the file differs from your last Write/Edit of it in this conversation, and not in a way a formatter, linter or hook produces (ordering, whitespace, quotes). Unsure who made it → ask |
| An option they picked, an undo, a deletion of something you added | the rejected side is the decision |

- Several messages homing in on one value ("tighter", "more", "that's it") are one entry: the final value.
- A decision that survives only in a compaction summary is marked `(from summary)`, paraphrased without quotation marks, and listed for the user to confirm.
- Not design decisions: misunderstandings of the request, the text or data of one particular screen, fixes to broken behavior.

### E2 — Turn each into a rule

1. **Reach.** Keep a decision only if it would matter on a screen that does not exist yet; otherwise it goes under "Not recorded". Phrase it for the kind of element it concerns ("Buttons and inputs share `--radius-sm`"), not the one place it came up ("the Save button is square"), and no wider than the user's words support. Reach unclear → ask in the report.
2. **Precision.** Use the project's own token names and values, and state it as a requirement unless the user framed it as taste. Check it alone: a reader with only this line must not be able to reproduce what the user rejected — if they could, name the token, the number or the case it excludes.
3. **Reason.** The user's, in their words. None given → your guess, labelled `(your guess)`.
4. **Existing guidance.** Search `DESIGN.md`, `CLAUDE.md`/`AGENTS.md` and `.claude/rules/` for the same subject, then tag the item:
   - `[NEW]` — nothing covers it.
   - `[TIGHTEN]` — a line already says it and did not hold: propose a stricter line to replace it where it stands.
   - `[CLASH]` — a line says the opposite: list both sides; accepting the item keeps the new one, which replaces the old line where it stands.

   A file under `.claude/rules/` is never edited here (often superkit-shipped and auto-updated): the stricter or new rule goes to `DESIGN.md`, naming the `file:line` it overrides.

### E3 — Report, then wait

```
🎨 superkit-evolve design — 4 decisions found

  1. [NEW]     Buttons and inputs share `--radius-sm`; no pill-shaped buttons
               reason: "pills next to square inputs look like two products" (user)
               evidence: "not a pill — square the corners like the inputs"
               → DESIGN.md § Components
  2. [NEW]     Form rows use `gap-3`
               reason: (your guess) the wider gap pushed the form below the fold
               evidence: user edit, SettingsForm.tsx: `gap-6` → `gap-3`
               → DESIGN.md § Layout
  3. [TIGHTEN] CLAUDE.md:41 "prefer off-white backgrounds" → "Page backgrounds are never `#fff`: use `--surface-0`"
               evidence: "no pure white — I said this last time"
               → CLAUDE.md:41, replaced in place
  4. [CLASH]   CLAUDE.md:12 "cards have a 1px border" vs new "cards use `shadow-sm`, no border"
               evidence: user deleted the border you added to PlanCard.tsx
               → accepting 4 replaces CLAUDE.md:12 with the new rule

Not recorded: hero headline wording (one screen)
Could be linted: 3 — a rule banning `#fff` backgrounds

Record? [yes / item numbers / no] — confirm or replace each "(your guess)" in the same reply
```

Nothing found → say so in one line and stop; zero is a valid result (Hard Rule 7).

| Reply | Action |
|-------|--------|
| `yes` | record every item |
| item numbers | record those; drop the rest |
| `no` | record nothing |
| a guessed reason confirmed or replaced | use the user's version |
| an accepted item whose guess got no answer | record the rule without a reason line |
| anything else | ask once more; still unclear → treat as `no` |

### E4 — Write

`DESIGN.md` lives at the project root, with sections Typography · Color · Layout · Components · Motion · Interaction · Writing. Create the file or a section when missing; a `DESIGN.md` that already has its own structure keeps it — use its sections and entry style.

```md
## Components

- Buttons and inputs share `--radius-sm`; no pill-shaped buttons.
  - Reason: pills next to square inputs look like two products.
  - From: user, 2026-11-30 — "not a pill — square the corners like the inputs"
```

- `From:` = the date (`date +%F`) and the evidence.
- `[TIGHTEN]` and `[CLASH]` replace the old line where it stands (`CLAUDE.md`, `AGENTS.md` or `DESIGN.md`), in that file's own style; only `DESIGN.md` entries carry `Reason:` and `From:`.
- When neither `CLAUDE.md` nor `AGENTS.md` mentions `DESIGN.md`, offer one line for `CLAUDE.md` (for `AGENTS.md` when it is the only one) — `UI work starts from DESIGN.md: this project's recorded design decisions.` — and add it only if the user agrees.

Finish by showing what was written: `git diff -- <changed files>` for tracked files; for a new or untracked file, or outside a git repository, print the written entries. Do not commit unless the user asks.

Done when: only accepted items were written, each `DESIGN.md` entry with its `From:` line, and the result was shown.

## Done ONLY when

- [ ] All six checks (Steps 1–6) ran; command failures recorded as [UNKNOWN], not guessed.
- [ ] Every issue in the final table is FIXED (its check re-run and passing) or SKIPPED with a reason.
- [ ] Commit created if at least one fix was applied, and its sha is in the report.
- [ ] Final report emitted in the exact Output format.

## Recap

- All six checks run before any report; unparseable values become [UNKNOWN], never claimed drift.
- Interactive mode fixes nothing without confirmation; `--fix-all` fixes everything except [UNKNOWN].
- Docs and config only — never application source code.
- FIXED means the originating check was re-run and passes; then commit, sha in the report.
- Canonical doc names come from the Step 2 table (`api-reference.md`, `frontend-state.md`).
- `design` mode stands apart from the lines above: only the user's decisions from this conversation, no unconfirmed reason, nothing written before the user accepts it.

*Design mode: ideas adapted from `emilkowalski/skills` (MIT, Emil Kowalski).*
