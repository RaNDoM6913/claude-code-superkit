# claude-code-superkit

Production-tested agents (57), commands (16), hooks (42), skills (22), and rules (19) for Claude Code; 83 skills and 2 native hook handlers for Codex. Claude agents written by Opus 5.5, reviewed and corrected by Fable 5.2 (xhigh); Codex agent refresh by GPT-6.2 Astra (xhigh).

## Contributor Working Agreement

For work on Superkit itself, read [docs/WORKING_AGREEMENT.md](docs/WORKING_AGREEMENT.md) once per session. It defines the owner-approved scope, parallel implementation, risk-based review, verification, and token-economy rules. Preserve mandatory project checks and current task authorization boundaries.

GPT backend/data/delivery/language reviews use project-specific schema, query, toolchain, Go lifecycle/performance/telemetry and rollout evidence; Core UI, six frontend-ui aliases and frontend-3d reviewers retain distinct scopes; UI source, rendered and interaction evidence remain distinct; Optional GAN sources live separately in packages/gan/skills and are not ordinary installer entries. Bot and nudge source acceptance does not authorize messaging or scheduling; source acceptance does not qualify live behavior. For current Codex-only delivery scope and remaining installation/compatibility work, use the [active delivery plan](docs/superpowers/plans/2026-10-09-gpt-agent-roadmap-1.5.3.md).

## Project Structure

The [G1 Codex comparison record](docs/superpowers/migrations/astra-native/evidence/GPT-claude-parity-G1-2026-11-10.md) tracks focused comment, silent-failure, and Go-modernizer refinements, local claim verification and native caller compatibility. Keep its source acceptance separate from live model qualification and preserve the historical migration ledger.

The [continued comparison record](docs/superpowers/migrations/astra-native/evidence/GPT-claude-parity-G2-G6-2026-11-10.md) covers all G2–G6 roles, including review, audit, readiness, planning, acceptance, testing and implementation support, including explicit KEEP decisions, local claim evidence and preserved caller contracts. It is the prior continuation checkpoint; earlier evidence remains historical and unchanged.

The [G7–G9 comparison record](docs/superpowers/migrations/astra-native/evidence/GPT-claude-parity-G7-G9-2026-11-15.md) covers G7–G9 UI, frontend/3D and optional GAN planning refinements and explicit KEEP decisions against the newer Claude snapshot. Preserve native caller formats, evidence levels and source ownership.

Codex architecture/output support distinguishes unconfigured references from observed project facts and measures completeness within the authorized change. Source review does not claim empirically measured model quality.

Codex authoring guides preserve role-specific verdicts and scoped review/workflow authority, require evidence-backed findings and truthful verification coverage, and use conditional project examples. Native workflow/support sources resolve installed tools and dependencies, preserve migration/commit authority and retain unavailable evidence. The native hook mapping rejects recognized static destructive Git and checks tracked/staged whitespace at Stop in filter-free repositories; configured clean/process filters, including unused/global Git LFS, skip both diffs with UNVERIFIED after a keys-only config check. It grants no permission/trust and does not prove tests/builds or native firing. Hook assets use pristine updates/backups; existing active hooks/config stay preserved. Review definition and script updates separately through the documented trust flow. POSIX wiring is not qualified for Windows/cloud.

```
packages/
  core/                     # Generic components (any project)
    agents/                 # 31 agents (all opus) · incl. v1.4.0: minimal-change-engineer, reality-checker, codebase-onboarding-engineer, behavioral-nudge-engine
    commands/               # 15 commands (+ 1 frontend-3d = 16 total)
    hooks/                  # 26 shipped + 2 superkit-internal = 28 files (27 *.sh + 1 *.py). Shipped incl. /dev trio, audit-settings-source (CVE-2025-59536), audit-trail, plan-completion-gate, user-intent-detect, subagent-stop-validate, compact-state-inject, edit-streak-check, intake-classifier.py, gateguard-pre-edit, gateguard-record-facts
    helpers/                # 1 helper (statusline.cjs)
    rules/                  # 8 rules (+1 superkit-internal)
    skills/                 # 11 skills · incl. v1.4.0: telegram-bot-builder, nextjs-supabase-auth, drizzle-orm-expert, ru-text, postgresql-optimization, redis-patterns
    INTERNAL-FILES          # repo-only skip manifest (feeds installer / counts gate / updater)
    settings.json           # Hook wiring + statusLine
    CLAUDE.md               # Template for users
    docs-templates/         # Architecture doc templates
  stack-agents/             # Language-specific reviewers
    go/                     # go-reviewer + 5 specialized (error, concurrency, performance, modernizer, observability)
      references/           # 34 Go knowledge documents (+5 in v1.4.0: di-frameworks, graphql-patterns, module-management, stay-updated, standard-stdlib-now; +5 in v1.5.1: refactoring-mechanics, cli-cobra-viper, gopls-driving, rest-openapi-patterns, troubleshooting)
    typescript/             # ts-reviewer
    python/                 # py-reviewer
    rust/                   # rs-reviewer
  stack-hooks/              # Language-specific hooks
    go/                     # format-on-edit, go-vet-on-edit + 4 new (error-check, context-check, safety-check, golangci-lint)
    typescript/             # typecheck-on-edit
    python/                 # ruff-on-edit
    rust/                   # cargo-check-on-edit
  stack-rules/              # Language-specific rules
    go/                     # go-conventions, go-safety
  frontend-3d/              # Self-contained Frontend/3D/Animation package
    agents/                 # 4 agents (presentation-reviewer, r3f-scene-reviewer, ui-design-reviewer, frontend-perf-reviewer)
    hooks/                  # 4 hooks (gsap-pattern-check, r3f-color-check, tailwind-version-guard, bundle-size-warn)
    skills/                 # 6 skills (threejs-color-management, r3f-scroll-driven-3d, gltf-debugging, html-to-3d-texture, product-3d-lighting, output-enforcement)
    rules/                  # 3 rules (gsap-conventions, threejs-conventions, frontend-aesthetics-3d)
    commands/               # 1 command (capture-screen)
    README.md               # Package documentation
  frontend-ui/              # Self-contained Frontend 2D UI package (typography, color, motion, interaction)
    agents/                 # 7 agents (ui-reviewer umbrella + typography / color / motion / interaction / edge-case / design-critic)
    hooks/                  # 3 hooks (ui-banned-fonts-check, ui-color-check, ui-animation-easing-check) + tests/
    skills/                 # 1 skill (impeccable-craft, opt-in shape-then-build flow)
    rules/                  # 7 rules (frontend-design-aesthetics, typography, color, spatial, motion, interaction, anti-patterns) — all `paths`-scoped
    NOTICE.md               # Apache-2.0 attribution for pbakaus/impeccable material
    README.md               # Package documentation
  gan/                      # NEW v1.4.0 — adversarial verification harness (optional, Playwright required)
    agents/                 # 3 agents (gan-planner, gan-generator, gan-evaluator)
    skills/                 # 3 Codex SKILL.md mirrors
    rubrics/                # 2 rubric files (ui-quality, functionality)
    README.md
  extras/                   # Optional components (require specific setup)
    bot-reviewer.md         # Telegram/Discord/Slack bot review
    design-system-reviewer.md
    red-blue-auditor.md
    skillsmp-search/        # SkillsMP API search (requires API key)
  codex/                    # Codex CLI support
    skills/                 # 83 skills; native roles and protected callers listed in native-skills.txt
    hooks/                  # superkit.mjs: 2 native handlers; review/trust required
    hooks.json              # Source for active wiring or superkit-hooks.json manual merge template
    rules/                  # NEW v1.4.0 — default.rules DSL (Codex approval policy)
    config.toml             # gpt-6.2-astra/high coordinator; gpt-6.1-sol/medium worker fallback
    AGENTS.md               # Template (incl. new "Approval Rules" section)
    INSTALL.md              # Standalone/update/artifact guide
    legacy-baseline.json    # Pinned v1.5.2 skill hashes for safe pre-manifest upgrades
  showcase/                 # Production example (28 agents, 17 commands, 13 hooks, 11 skills, 6 rules)
    .claude/                # Full .claude/ setup from real social app

setup.sh                    # POSIX wrapper → `node bin/cli.js`
bin/
  cli.js                    # CLI entry point (#!/usr/bin/env node)
lib/
  installer.js              # Main orchestrator
  prompts.js                # Interactive prompts (readline)
  settings-builder.js       # JSON assembly (replaces jq)
  superpowers.js            # Plugin installation
  docs-scaffold.js          # Doc templates + tree
  codex.js                  # Standalone/additive Codex installer, independent safe updates
  validator.js              # Post-install validation
  utils.js                  # Colors, file helpers, git
test/
  utils.test.js             # Unit tests
  settings-builder.test.js  # Unit tests
  smoke.test.js             # Full install smoke test
package.json                # npm package config
docs/
  guide/                    # 13 chapters
  examples/                 # 3 examples
  INSTALL-CLAUDE-CODE.md    # Detailed install guide
  assets/superkit-header.png # Approved Superkit README header
  assets/dev-flow.png       # Approved /dev diagram used in README; all 16 phases (0–15)
  dev-flow.svg              # Historical hand-authored /dev diagram; see gallery caveats
  dev-flow-variants/        # Historical SVG concepts (timeline, radial, waterfall, node graph)
README.md
CHANGELOG.md
TROUBLESHOOTING.md
VERSION                     # current release version (keep in sync with package.json)
```

## Current Counts

| Component | Core | Stack | Frontend-3D | Frontend-UI | GAN | Extras | Showcase | Codex |
|-----------|------|-------|-------------|-------------|-----|--------|----------|-------|
| Agents | 31 | 9 | 4 | 7 | 3 | 3 | 28 | — |
| Skills | 11 | — | 6 | 1 | 3 | 1 | 11 | 83 |
| Commands | 15 | — | 1 | — | — | — | 17 | 9 |
| Hooks shipped | 26 | 9 | 4 | 3 | — | — | 13 | 2 handlers / 1 script |
| Hooks internal | 2 | — | — | — | — | — | — | — |
| Helpers | 1 | — | — | — | — | — | — | — |
| Rules shipped | 7 | 2 | 3 | 7 | — | — | 6 | 1 file |
| Rules internal | 1 | — | — | — | — | — | — | — |

**Totals (shipped to users):** agents=57, commands=16, hooks=42, skills=22, rules=19. Plus 2 internal hooks + 1 internal rule that only run inside the superkit repo itself. Codex separately installs 83 skills and 2 native hook handlers in 1 script; these are not added to the Claude totals.

## Conventions

- **Model**: ALL agents use `model: opus`. No sonnet. No haiku. The `opus` alias routes to the latest Opus release (currently **Opus 5.5, 1M context**) — kit automatically picks up new Opus versions without code changes.
- **Effort**: Opus 5.5's API default is `medium` (thinking is always on; Claude Code sets its own session default); deep specialist agents (reality-checker, security-scanner, critic/architecture reviews, gan-evaluator) are run at `xhigh`/`max`. See the per-role guidance in the user CLAUDE.md template (`packages/core/CLAUDE.md`).
- **Codex model**: `gpt-6.2-astra` with `model_reasoning_effort = "high"`; subagent fallback `gpt-6.1-sol` / `medium`. Contributor routing and GPT prompt authorship follow `docs/WORKING_AGREEMENT.md`.
- **Agent format**: YAML frontmatter (name, description, model, tools) + markdown body
- **Phase 0**: Every agent starts with "Load Project Context" (reads CLAUDE.md + docs/architecture/)
- **Output format**: Severity (CRITICAL/WARNING/SUGGESTION) + Confidence (HIGH/MEDIUM/LOW)
- **Generic**: Core agents must NOT reference specific projects. Use auto-detection patterns.
- **Showcase**: May reference TGApp/SocialApp patterns (it's a real production example)
- **Token metadata**: All agents, skills, and rules declare `tokens: N` in YAML frontmatter as a transparency signal (approximate body size, ~4 chars/token). This is NOT a budget — specialist agents may run 2500+ tokens because depth is the point. Authors should update `tokens:` when editing a file so users see the real cost. Regenerate via `node bin/inject-tokens.js`.

## Mandatory Documentation Updates

After ANY change to agents, commands, hooks, rules, skills, plugins, or setup.sh:

### Tier 1 — ALWAYS update (every change):
1. **README.md** — counts in "What's Inside" table, Codex comparison table, showcase description, badges
2. **CHANGELOG.md** — add entry under `[Unreleased]` (or current version)
3. **CLAUDE.md** (this file) — counts table, structure section
4. **GitHub About** — `gh repo edit --description` if ANY count changed. Format: "Production-tested agents (57), commands (16), hooks (42), skills (22), and rules (19) for Claude Code; 83 skills and 2 native hook handlers for Codex. Claude agents written by Opus 5.5, reviewed and corrected by Fable 5.2 (xhigh); Codex agent refresh by GPT-6.2 Astra (xhigh)." Keep Claude component counts separate from Codex skills/handlers and keep the Claude-layer credit as written by Opus 5.5 and reviewed and corrected by Fable 5.2 (never "written by Fable"). — THIS IS MANDATORY AND MUST NOT BE SKIPPED
5. **GitHub Release** — `gh release edit` if release already exists for this version

### Tier 2 — Update when relevant:
6. **packages/codex/INSTALL.md** — skill counts, feature comparison table
7. **packages/codex/AGENTS.md** — Available Skills lists, Auto-Activation Rules
8. **docs/INSTALL-CLAUDE-CODE.md** — step counts, file counts, plugin list
9. **docs/guide/*.md** — any chapter referencing changed counts
10. **setup.sh** — summary output counts, step numbering, VERSION variable

### Tier 3 — On release:
11. **VERSION** — bump version number
12. **README "What's New"** — update version and bullet points
13. **CHANGELOG.md** — move `[Unreleased]` → `[X.Y.Z] — date`
14. **GitHub Release** — `gh release create vX.Y.Z`

### CRITICAL: Never forget Codex!
- Codex AGENTS.md and INSTALL.md MUST stay in sync with core changes
- New rules → map project guidance to AGENTS.md or applicable execution-policy rules; these have distinct scopes
- New commands → check if Codex skill exists, update INSTALL.md counts
- GitHub description (`gh repo edit`) → update on EVERY count change

### Release Rules (MANDATORY)

- **Releases are NOT per-commit** — accumulate changes, release when user says "выпусти релиз"
- **Claude may suggest a release** — if enough changes accumulated (3+ agents, major command rewrite, etc.), ask: "Накопилось N изменений, выпустить релиз?"
- **Releases are sequential** — never skip versions (1.0→1.1→1.2, not 1.0→1.2)
- **CHANGELOG.md** — update continuously as changes are made (under `## [Unreleased]` section)
- **On release**: move `[Unreleased]` → `[X.Y.Z] — date`, bump VERSION, update README What's New, commit, push, `gh release create`
- **Release notes** — comprehensive summary of ALL changes since last release, with emoji headers
- **Order**: CHANGELOG [Unreleased] → rename to version → bump VERSION → update README What's New → commit → push → `gh release create`

### Checklist before commit:
- [ ] Agent count in README badge matches `ls packages/core/agents/*.md | wc -l` + stack + extras
- [ ] Showcase count matches `ls packages/showcase/.claude/agents/*.md | wc -l`
- [ ] Codex skill count matches `find packages/codex/skills -name "SKILL.md" | wc -l`
- [ ] Hook count matches `ls packages/core/hooks/*.sh | wc -l` + stack hooks
- [ ] Rule count matches `ls packages/core/rules/*.md | wc -l`
- [ ] **VERSION matches package.json version** (critical — npm uses package.json)
- [ ] **Phase count consistent** across dev.md, README, CLAUDE.md, guides, Codex
- [ ] **GitHub About/description** counts match actual — run `gh repo view --json description` and verify ALL numbers. NEVER skip this step
- [ ] Codex AGENTS.md Available Skills lists are current
- [ ] Codex INSTALL.md counts match actual
- [ ] docs/INSTALL-CLAUDE-CODE.md counts match actual
- [ ] CHANGELOG has entry for the change
- [ ] `grep -rn "OLD_PHASE_COUNT-phase" docs/ README.md CLAUDE.md packages/codex/` returns 0 results (excluding plans/ and CHANGELOG)

### Self-Audit Rule (MANDATORY)
The `superkit-integrity.md` rule (alwaysApply) and `superkit-counts-verify.sh` hook enforce automated verification. The rule defines 4 verification steps that Claude MUST run before every commit. The hook blocks commits/pushes when VERSION != package.json or README counts != actual file counts.

- Canonical hook: `packages/core/hooks/superkit-counts-verify.sh` (wired into `.claude/settings.json`)
- Convenience wrapper: `bash bin/superkit-counts-verify.sh` — same checks, run manually from repo root
- Full rule details: `packages/core/rules/superkit-integrity.md`

## Key Files

| File | What |
|------|------|
| `setup.sh` | POSIX wrapper → `node bin/cli.js` |
| `package.json` | npm package config for `npx claude-code-superkit` |
| `bin/cli.js` | CLI entry point — arg parsing, error handling |
| `lib/installer.js` | Main install orchestrator — ports all setup.sh logic |
| `lib/settings-builder.js` | JSON assembly — replaces jq dependency |
| `packages/core/settings.json` | Hook wiring (PreToolUse, PostToolUse, Stop) + enabledPlugins |
| `packages/core/rules/documentation.md` | 4-layer doc enforcement rule (rule + auto-commands + BLOCKING hook + Stop) |
| `packages/core/commands/dev.md` | 16-phase always-on dev orchestrator with pseudocode + sprint contract + evaluator + plan-checker + goal-verifier + critic gates |
| `packages/core/commands/superkit-init.md` | Intelligent project setup — scan, generate docs, configure rules |
| `packages/core/commands/superkit-evolve.md` | Incremental documentation drift detection and fix; `design` mode records a session's design corrections in `DESIGN.md` |
| `packages/core/commands/workflow.md` | Workflow templates: bugfix, hotfix, spike, refactor, dep-upgrade, security-audit |
| `packages/core/commands/review.md` | Double-verification review with --comment flag |
| `packages/frontend-3d/README.md` | Frontend 3D package — agents, hooks, skills, rules, commands for GSAP/Three.js/R3F |
| `packages/core/helpers/statusline.cjs` | Claude Code status bar — monorepo-aware stack detector; ctx heat bar + real 5h/W rate-limit bars from the CLI payload; model+effort+⟁ULTRA; `CLAUDE_STATUSLINE_THEME=light` for light terminals |
| `packages/core/hooks/superkit-update.sh` | SessionStart auto-updater — pristine-check vs released tags, preserves+reports customized consumer files, self-bootstraps, skips INTERNAL-FILES |
| `docs/assets/dev-flow.png` | Approved `/dev` diagram embedded in main `README.md`, showing all 16 phases (0–15) |
| `docs/dev-flow.svg` | Historical diagram retained with the limitations documented in the gallery |
| `docs/dev-flow-variants/` | Historical layout concepts (timeline / radial / waterfall / node graph) with gallery notes |

<!-- code-review-graph MCP tools -->
## MCP Tools: code-review-graph

**IMPORTANT: This project has a knowledge graph. ALWAYS use the
code-review-graph MCP tools BEFORE using Grep/Glob/Read to explore
the codebase.** The graph is faster, cheaper (fewer tokens), and gives
you structural context (callers, dependents, test coverage) that file
scanning cannot.

### When to use graph tools FIRST

- **Exploring code**: `semantic_search_nodes` or `query_graph` instead of Grep
- **Understanding impact**: `get_impact_radius` instead of manually tracing imports
- **Code review**: `detect_changes` + `get_review_context` instead of reading entire files
- **Finding relationships**: `query_graph` with callers_of/callees_of/imports_of/tests_for
- **Architecture questions**: `get_architecture_overview` + `list_communities`

Fall back to Grep/Glob/Read **only** when the graph doesn't cover what you need.

### Key Tools

| Tool | Use when |
|------|----------|
| `detect_changes` | Reviewing code changes — gives risk-scored analysis |
| `get_review_context` | Need source snippets for review — token-efficient |
| `get_impact_radius` | Understanding blast radius of a change |
| `get_affected_flows` | Finding which execution paths are impacted |
| `query_graph` | Tracing callers, callees, imports, tests, dependencies |
| `semantic_search_nodes` | Finding functions/classes by name or keyword |
| `get_architecture_overview` | Understanding high-level codebase structure |
| `refactor_tool` | Planning renames, finding dead code |

### Workflow

1. The graph auto-updates on file changes (via hooks).
2. Use `detect_changes` for code review.
3. Use `get_affected_flows` to understand impact.
4. Use `query_graph` pattern="tests_for" to check coverage.
