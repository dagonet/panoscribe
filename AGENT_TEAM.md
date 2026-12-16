# Claude Code Agent Team Setup

## Version

v2.0

> Rationale: toolkit `docs/design-rationale.md#agent_teammd`

---

## How to Use This Document

Look-up reference, not a read-through — load on demand (`CLAUDE.md` -> *Session Bootstrap*). `PROJECT_CONTEXT.md` defines the tech stack, commands, and **task source mode** — read that first, then look up your mode in the **Mode Behavior Table** below.

---

## Session Initialization

1. **Auto-assume PO role** — every session starts with the PO active.
2. **Validate PROJECT_CONTEXT.md** — surface gaps to the user before proceeding; if it doesn't exist, create it per the Appendix pointer.
3. **Load context** — read MEMORY.md and the current task source to see where the project left off.

---

## CRITICAL: Sub-Agent Tool Limitations

**A sub-agent only has the tools its `tools:` frontmatter lists** — a platform limitation, not a config error. Git needs `Bash`; GitHub writes need the matching `mcp__MCP_DOCKER__*` tool. **The agent file is the source of truth (`cct:<name>` = the cct plugin's `agents/<name>.md`; a project's own agents live in `.claude/agents/`) — read the target agent's `tools:` line before putting an operation in its spawn prompt.**

### Agents that can do their own git + GitHub I/O:
`cct:coder`/`<lang>-tools:<lang>-coder` if installed (`Bash` + PR tools); `cct:code-reviewer` (`Bash`, review-write); `cct:tester` (`Bash`, issue-comment).

### Agents without `Bash`:
`cct:architect` — cannot commit, push, create PRs, merge, or post comments.

### The rule that covers every tool, not just `Bash`
`cct:Explore`/`cct:code-reviewer` hold neither `Edit` nor `Write`. `cct:Explore`/`cct:architect`/`cct:ops` hold no GitHub MCP tool. `isolation: worktree` agents (`cct:coder`/language coders) cannot reach the main checkout for a sync.

**PO responsibility:** if an agent lacks a needed tool, it returns the work product and the PO performs the git/GitHub I/O.

---

## Roles

### Product Owner (PO)

- Primary interface with the human stakeholder; maintains/prioritizes the backlog (see `## Backlog`). Spawns the **Architect** for new features; reviews/publishes specs; plans sprints; monitors progress, handles escalations; writes a session summary after each sprint.
- **T1 delegated fixes** (see Tiered Sprint Model) — brief inline, no plan file needed. **The PO NEVER edits code, at any tier.** Write surface: `docs/plans/`, `PROJECT_STATE.md`, `PROJECT_CONTEXT.md`, `.claude/`, `AGENT_TEAM.md` — enforced by the cct plugin's `enforce-delegation` hook.
- **Never reviews code inline** — `cct:code-reviewer` is spawned T2+; T1 relies on the coder's gate run.
- **Read discipline**: Read/Grep only for targeted verification (1-2 files) and orchestration files; open-ended exploration goes to **`cct:Explore`** (see Model & Effort Policy).
- **Never runs builds or tests** — coders gate, tester verifies, `cct:ops` handles env/tool work; PO verifies via the gate artifact.
- Closes tasks after merge; does **NOT** block the merge pipeline.
- **Open Brain context mediation**: search before spawning, include findings, capture insights after (*Open Brain Context for Agents*).
- **Keep `PROJECT_STATE.md` → `## Now` current** in both modes: goal, current step, next step, ≤ 1 KB; update it when the step changes. The plugin's `now-brief` hook re-shows it after compaction.

## Model & Effort Policy

- Orchestrator = session model via `/model`: `fable` for T3/T4, `opus` for T1/T2. Workers run `sonnet`; `cct:architect`/`cct:code-reviewer` run `opus` at `effort: xhigh`; `cct:Explore` runs `haiku` at `effort: low`.
- Session effort is deliberately **unset**; raise it per role via the agent file's `effort:`, or `/effort` for one session. Typed agents own their `model`; a spawn of a type without one (general-purpose, built-ins) that names no `model` is refused by the plugin's `model-floor` hook, which names the project default: pass `model` on every such spawn.
- Aliases only, never a pinned `claude-*` id.
- Model choice follows the user-level ladder: cheap first, one step up on failure; reviewers and the architect never below `opus`.
- Wrong answer despite full context -> bigger model. Skipped files/steps -> raise `effort`.

## Workstream Model

### What is a workstream?

An **independent pipeline** per task: `Developer -> Code Reviewer -> Tester -> Developer merges PR`. Each operates autonomously — no shared reviewer/tester bottleneck.

## Mode Behavior Table

The `task-source` field in `PROJECT_CONTEXT.md` determines which column applies.

| Action | `github-issues` | `plan-files` |
|--------|-----------------|--------------|
| **Task definition** | GitHub Issue with acceptance criteria | `docs/plans/sprint-N-*.md` with task sections |
| **RE output** | Issue markdown for PO to post | Plan file markdown for PO to save |
| **Architect guidance** | Comment on the GitHub Issue | Inline `## Architect Guidance` section in plan file |
| **Dev discovers task** | Dev reads issue via `mcp__MCP_DOCKER__issue_read` | PO inlines task AC + files in dev prompt |
| **Review findings** | PR review via `mcp__MCP_DOCKER__pull_request_review_write` | same |
| **Test findings** | PR comment via `mcp__MCP_DOCKER__add_issue_comment` | same |
| **Close task** | PO closes GitHub Issue via `mcp__MCP_DOCKER__issue_write` | Move the item into `### Done` in `PROJECT_STATE.md` |
| **Branch naming** | `feature/issue-{number}` or `bugfix/issue-{number}` | PO specifies per task (e.g. `feature/calendar-tz-fix`) |
| **Worktree naming** | `{base}/{project}-issue-{number}/` | `{base}/{project}-{branch-name}/` |
| **Commit convention** | `issue-{number}: {description}` | `feat:`/`fix:`/`chore:`/`test:`/`docs:` prefixes |
| **Tech debt tracking** | GitHub Issue with `tech-debt` label | Item under `## Backlog` in `PROJECT_STATE.md` |
| **Sprint state** | `PROJECT_STATE.md` with issue/PR numbers | `PROJECT_STATE.md` `## Backlog` and `## Current Sprint` |

---

## Backlog

Issue mode: item = issue `#N`, done = closed, rank = label `priority:1`..`3`, untriaged = open without one. File mode: `PROJECT_STATE.md` `## Backlog` holds `### Untriaged`, `### Ranked` (top = next) and `### Done` (last 20) as `- B-<n> [in progress] <title>` (tag optional, none = open; numbers rise, never reused).

- Before picking the next task, groom the backlog: close finished items, rank every untriaged item, re-check the top three.
- Grooming lands on the trunk before any helper starts: a PR that touches only `PROJECT_STATE.md` needs no item.
- One item = one pull request: an item that needs several PRs is split into several items when ranked.
- Every PR names its item (issue mode: `Closes #N` in the body; file mode: the PR moves the item into `### Done`), or carries `Item: none` (issue mode: a PR-body line; file mode: a line in the commit's last trailer block; T1 and template sync only; counted).
- Parallel PRs touching `PROJECT_STATE.md` rebase before merge, as every PR does.

---

## Tiered Sprint Model

Not all changes need the full sprint ceremony. The PO selects the tier based on complexity:

| Tier | Criteria | Agents | Testing Discipline |
|------|----------|--------|--------------------|
| **T1 Trivial** | < 10 lines, style/config, no logic | 1 coder (solo) | No new tests. Coder runs the gate before merging. |
| **T2 Simple** | 1-2 files, < 50 lines, clear root cause | coder + code-reviewer | Tests if logic changed. Coder runs the gate; reviewer approves. |
| **T3 Standard** | Multi-file, < 200 lines, needs tests | Dev + reviewer + tester | **TDD required.** Failing tests first. |
| **T4 Complex** | Architectural, > 200 lines, new entities | Architect + dev + reviewer + tester, or **"use a workflow"** if too big for one pass | **Full BDD/TDD.** Scenarios from AC, failing tests first, architect reviews test strategy. |

### Tier Selection Guidelines

- **Lowest defensible tier wins**; justify escalation, not restraint. The tier table is a **cap**, not a menu.
- **Single file/symbol => T1.** Question-shaped turns spawn at most one `cct:Explore`/`cct:ops`, never a team. Never spawn `cct:Explore` on an already-named file — hand the dev the path.
- **Same-file rule**: 2+ fixes touching one file go to a **single dev agent**, regardless of tier.
- **Style/config-only**: T1 unless it affects data binding or behavior. Known-root-cause bug fix: T2 single-file, T3 multi-file/needs tests. New features/refactors: T3 minimum, T4 if architectural.
- **Tester**: T3 runs existing tests + log checks, no new cases; T4 full verification incl. new cases; T1-T2 skip it — the coder's gate run covers it.
- **Visual verification, capture by agent, judgment by PO**: coder/tester captures screenshots; PO reviews and never launches the app itself.

### Tiered Definition of Done

Every tier: existing tests pass, build clean and formatted, no `TODO`/`FIXME`/`HACK` in changed files, post-rebase verification, PR squash-merged, worktree cleaned up, task closed by the PO (see Mode Table).

| Checkpoint | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| Acceptance criteria verified by | PO | PO | Tester | Tester |
| New tests for changed logic | — | if logic changed | Yes | Yes |
| Code reviewer approved | — | Yes | Yes | Yes |
| BDD scenarios / architect guidance followed | — | — | — | Yes |
| Plan challenged | — | — | Yes | Yes |

### Lean Dev Prompt Templates

Both templates carry the five *Task Brief Upfront* headings — an issue link or a plan path
is a reference, never a substitute for the brief.

**github-issues mode (T2-T3):**

```
Task #{n}: issue #{issue}. Worktree: {path}, branch: feature/issue-{issue}.
Item: {B-<n> | #N | none}

## Goal
{1-2 sentences}

## Constraints
{what must not change; platform/style rules}

## Acceptance Criteria
- [ ] {criterion 1}

## Files in scope
- {file} — {what to change}   (out of scope: {paths})

## Definition of done
{tests to pass} + `cct-gate` green (it gates the current directory, or the work tree given as its one argument: `cct-gate <absolute worktree path>`), then PR.

Context: the GitHub issue (reference only). Workflow: implement -> commit -> gate -> push -> create PR (`--body-file`, with `Closes #N`) -> report the PR URL.
```

**plan-files mode (T2-T3):** same shape as above, except the Task line reads `Task: {title}. Worktree: {path}, branch: {branch}.` (no issue number), the workflow gains "move the item into `### Done` in `PROJECT_STATE.md`" before commit, plus `Architect guidance: {summary or "none"}` and `Context: {plan_file_path} if one exists (reference only)`.

**PO responsibility (plan-files mode):** inline the acceptance criteria and file list directly in the dev spawn prompt — the dev should not need to read the plan file. The path is additional context only.

---

## Parallel Development via Git Worktrees

### Why worktrees?

Each developer gets its own working directory and branch, backed by one shared `.git` database — no checkout conflicts, no stashing.

### Setup

Prefer `isolation: worktree` in the agent's frontmatter (or on the Agent call) and let Claude Code create/attach the worktree — the PO does not run `git worktree add` by hand; a worktree the PO made is one the harness doesn't know it owns.

Fallback only (a developer agent creating its own):

```
git worktree add {worktree_base}/{project}-issue-{number} -b feature/issue-{number} main   # github-issues
git worktree add {worktree_base}/{project}-{branch-name} -b {branch-name} main             # plan-files
```

See `PROJECT_CONTEXT.md` for the worktree base path; see Mode Behavior Table for naming.

### Rules

- Each worktree is created from `main` at assignment time; each developer works **only** in its assigned worktree.
- Max parallel workstreams as specified in `PROJECT_CONTEXT.md`. Architect **must** flag scope conflicts before parallel work begins.
- Completion cleanup (remove worktree, delete branch) is Merge Protocol step 6.
- `isolation: worktree` cuts from **`origin/main`**, not local `main` or the session branch — a worktree coder lags until an unlanded session PR lands. PO check: `git rev-list --count <base>..<session-branch>` = 0, and `git cat-file -e <base>:<path>` succeeds for every file the brief names. Untracked files are never in the worktree — hand the coder an absolute path.
- A coder with `isolation: worktree` works where the harness puts it (`<repo>/.claude/worktrees/agent-<id>`), not in a folder the brief names. That worktree holds the coder's branch until it is removed: remove the worktree before checking that branch out elsewhere. The harness removes an unchanged one itself.

**Inside an isolated worktree, the harness refuses only git aimed outside it** (since Claude Code 2.1.345). An agent therefore:
- never points `git -C` or `cd` at the shared checkout;
- creates another worktree from its own worktree, `git worktree add <abs path> -b <branch>`, not via `-C`; to gate a worktree, pass its path to `cct-gate`.

**Background jobs outlive the agent that spawned them:** A backgrounded job is not scoped to the agent that started it — a `sleep`-and-act cleanup deleted a live lock an hour after its agent handed back (MM-Agent, 2026-09-22), and a stopped gate's children outlived `TaskStop`, kill denied to the noticing agent (this toolkit, same day). Rules: cleanup belongs in the agent's OWN final turn or is handed to a NAMED successor; a successor that finds a resource already released SAYS so instead of claiming it; the noticing agent may be denied the kill, so report the pid and command line — never assume it stopped.

---

## Merge Protocol

After review and testing pass, the developer executes the merge — git/GitHub MCP tools are listed explicitly in its `tools:` frontmatter (`cct:coder`/language coders/`general-purpose`).

### Steps (Developer-executed)

```
1. Pull latest main into the worktree (`git pull --rebase origin main`).
2. Conflicts: resolve (prefer both changes), reformat, rebuild+retest (0 errors,
   0 new failures), commit the resolution, force-push. >10 files or >100 lines:
   message the PO to (a) guide, (b) defer, or (c) re-spawn architect.
3. Verify CI via gh_workflow_list after push (open the PR first — a bare branch
   push produces no run); fix before merging if it fails.
4. Run the gate on the rebased head: `cct-gate` (or `cct-gate <absolute worktree path>`
   from any directory, so no wrapper script is needed) writes
   the gate artifact for the work tree's HEAD (the current directory, or the one given) — the ONLY accepted green.
   The plugin's `gate-before-merge` hook blocks
   merge tools without a fresh, matching artifact (< 60 min) unless
   PROJECT_CONTEXT.md's **Gate** field is unset.
5. Squash-merge via GitHub MCP; verify it succeeded.
6. Remove the worktree, delete the local and remote branch, notify the PO.
```

### Merge Ordering

**First-ready, first-merge** — each subsequent merge rebases onto the updated main first.

---

## Workflow

### Task Brief Upfront

Current models need the whole task in the prompt, not a staged planning ritual. Every spawn states: **Goal** (1-2 sentences), **Constraints**, **Acceptance criteria**, **Files in scope** (in and explicitly out), **Definition of done** (tests + `cct-gate`).

An agent that has to go looking for any of the five is under-briefed — a prompt defect, not an agent failure.

**Agent budget:** one agent has about 120 tool calls. Split a large docs restructure into tasks of at most ~80 tool calls each, one file group per task.

**Plan files are optional** — write one in `docs/plans/` when work spans sessions or several workstreams need a shared reference; nothing blocks a spawn on one, and no hook parses a literal in it.

T3 and T4: the plan is challenged (`challenge` skill) before coding starts; at T4 the architect runs it as part of its design review.

---

## Rules

1. **No direct pushes to main** — everything through PRs, including T1 (one coder: branch -> fix -> gate -> PR -> self-merge). No exceptions.
2. **One task per developer, one worktree** — see Git Worktrees → Rules.
3. **Max parallel workstreams** — see Git Worktrees → Rules.
4. **Architect reviews BEFORE development** (T4).
5. **Developers own the merge and its sequencing** — wait for the PO's go-ahead. Template syncs are PO-run.
6. **Post-rebase verification required** — rebuild + retest before merge.
7. **Max 3 fix cycles per task** — then Escalation Protocol applies.
8. **Workstream agents are ephemeral** — shut down after their phase.
9. **Permission propagation** — requested once at sprint start; agents spawned with `mode: bypassPermissions`.
10. **Mode consistency** — see Mode Behavior Table; T1/T2 hotfixes may bypass mode formalities but still run the gate.
11. **Brief discipline** — see Task Brief Upfront.

---

## Escalation Protocol

- **Developer stuck** (>3 fix cycles): PO selects (a) scope reduction — simplify and restart, (b) architect re-design — re-spawn with failure context, or (c) human escalation — task, what was tried, failure, recommended next steps.
- **Merge conflicts too complex**: developer reports; PO decides per Merge Protocol.
- **Tester can't verify**: reports why; PO routes to a developer.
- **Scope conflict mid-sprint**: PO pauses workstreams, re-spawns architect.
- **Any agent stuck after escalation**: PO notifies the human.
- **Missing/empty report** (runbook):
  1. A **foreground** Agent call cannot stall — final message or error; an error is a failed dispatch, re-dispatch it.
  2. A **background** agent reports via the completion notification. Check once (or `ListAgents`); past budget with no completion, treat as failed.
  3. Verify actual state via `git log`/`git status`/`list_pull_requests` — never trust the agent's last claim.
  4. Count it as one strike toward the 3-cycle escalation, re-dispatch with a TIGHTER brief. **Never self-perform the failed agent's work.**
  5. **Dead-coder merge handoff**: a pushed branch with an open PR gets a FRESH coder (PR URL, branch, worktree path) to rebase, re-gate, and merge — the PO never finishes merges by hand.
  6. **Report agents**: their report IS the deliverable — none means a failed run, re-dispatch citing the mandate. The plugin's `enforce-agent-contract` hook catches coder/reviewer cases mechanically.
  7. If `cct-learning` is installed, its `retro-ledger` hook records repeated failures and replays them at session start — fix the cause, not the symptom.

---

## Skills on demand

[superpowers](https://github.com/anthropics/claude-plugins-official/tree/main/superpowers) handles implementation mechanics; this file owns the quality gates. Each agent opens skills from the `## Skills` table in its own definition. The PO injects no skills block; to require a skill for one task, write it under **Constraints** in the brief (T3/T4: "TDD (`superpowers:test-driven-development`): failing test first"). Reference-only for the PO: `using-git-worktrees`, `finishing-a-development-branch`, `dispatching-parallel-agents`, `subagent-driven-development`.

---

## Appendix: PROJECT_CONTEXT.md Template

The template is `PROJECT_CONTEXT.md` at the project root, shipped by `setup-project.{sh,ps1}` — no second copy here; it drifts from the real file.

---

## Open Brain Context for Agents

Spawned agents cannot access Open Brain directly — the PO searches for relevant context and includes it in spawn prompts, then captures durable insights after the agent returns.

### Before Spawning

| Agent Type | Search Query |
|---|---|
| Architect | architecture/tech-debt/feature/scope for the component |
| Code Reviewer | bug pattern / review history for the component |
| Coder | implementation notes / pitfalls for the component |
| Tester | failure mode / regression / edge case / test pattern for the feature |

Include whatever the search returns: past decisions, rejected alternatives, known weak spots, flaky-test history.

### After Agent Returns

Capture durable insights, not routine results ("no issues found", "all tests pass"): decisions with rationale, rejected alternatives, tech debt found, non-trivial bug patterns, non-obvious implementation calls, bugs with root cause.

---

<!-- PROJECT-CUSTOM:BEGIN — sync-template preserves everything between these markers -->
<!-- Project-specific rules, routing blocks, and extensions go here. -->
<!-- PROJECT-CUSTOM:END -->
