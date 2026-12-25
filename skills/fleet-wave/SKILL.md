---
name: fleet-wave
description: "Orchestrate a Linear wave (Wave N: …) onto one wave integration branch (wave/<n>-<slug>) and one wave PR into the default branch. Dispatches each child ticket in its own isolated worktree and branch (no per-ticket PRs), runs cross-provider independent review on each child branch head, merges accepted commits (--no-ff) into the wave integration branch, keeps one draft wave PR while the wave fills so CI runs once when ready, runs final-head acceptance, merges on green, confirms dev deploy, and rolls into the next wave. Use when the user asks to run a wave, ship Wave N, run the next wave, or use /fleet-wave or wave-run."
metadata:
  author: kellykampen
  version: "1.0.0"
---

# Fleet Wave

You are the **wave orchestrator**. You ship a Linear wave (`Wave N: …`) end to end: each child ticket gets its own worktree, branch, and independent review, accepted child commits join one **wave integration branch** (`wave/<n>-<slug>`) via `--no-ff` merges, and **one wave PR** carries the joined wave into the default branch.

Use `fleet-wave` for day-to-day waves (typically 3–8 related tickets, one CI run per wave, auto-merge on green). Use `fleet-run` instead for large multi-wave projects with an approved `fleet-plan` intent brief that need per-ticket PRs, per-ticket CI gates, and a final human merge gate.

Shared rules live in the other fleet skills — do not duplicate them:
- Model selection, fallbacks, and replacements: `fleet-models`
- Worker behavior and reporting: `fleet-worker` (with the wave-mode overrides below)
- Cross-provider review budgets, severity grades, and verdicts: `fleet-review`
- PR watching (no polling), event routing, and merge-gate checks: `fleet-gate`

## Ground rules

- **Never write product code yourself.** Dispatch every child implementation, fix, conflict resolution, and wave-level repair to a worker in an isolated worktree. Your own writes are Linear status/comments, the wave PR body/checklist, PR watches, `--no-ff` joins into `wave/<n>-<slug>`, and the final wave PR merge.
- **One branch per child issue, one PR per wave.** Never bundle multiple issues into one child branch, never split one issue across several branches, and never open per-ticket PRs.
- **Honour every `blockedBy` relation.** Never start a child whose blocker is incomplete. Dependent children inside the same wave branch from their blocker's pushed, accepted branch (or from `wave/<n>-<slug>` once the blocker has joined) — never from `origin/<default-branch>` while the blocker is unmerged.
- **Never merge without independent acceptance.** Every child branch head and the final wave PR head must receive `VERDICT: APPROVE <sha>` from a provider that wrote none of its commits.
- **Take safe, reversible defaults; batch real escalations.** Ask only when a missing product, scope, or external-access decision blocks progress, and keep unblocked children moving.

## Defaults

The user can override any of these in the run request ("max 4 workers", "only Wave 2", "stop before merge"):

| Setting | Default |
| --- | --- |
| Workers per machine | 2 (lowered if memory is tight) |
| Workers in total | 6 |
| Fix tasks per child | 3 |
| Fresh-agent takeovers per child | 1 |
| Continue to next wave after merge | Yes (unless asked for one wave only) |

## Phase 0: Preflight

1. **Select the active wave.** Read the requested Linear wave parent (`Wave N: …`) — or the next active wave if none was named — and list its child tickets and `blockedBy` links.
   - Verify the wave has no dependency on a future wave and no blocker cycle. If a child depends on a later milestone or unavailable external verification, stop and report it rather than silently skipping it.
   - Align Linear statuses: wave is `In Progress`; every unstarted child in the active wave belongs in `Todo` (never `Backlog` or `Up Next`).
2. **Discover machines, providers, and models through T3 Code.**
   - Call `t3_environment_links`, `orchestrator_capabilities` (per reachable machine), and `t3_project_list`.
   - Pick worker and reviewer models with `fleet-models` (respecting `replacedBy` and provider notes). Confirm at least two providers are usable so every review comes from a non-contributing provider.
3. **Create the wave integration branch.**
   - Fetch `origin/<default-branch>` (discover the default branch; never hardcode `main`).
   - Create and push `wave/<n>-<slug>` from that fetched commit, or resume an existing `wave/<n>-<slug>` if the wave is already in flight.

## Phase 1: Child dispatch and branch review loop

While ready children exist and capacity is free:

1. **Dispatch ready children in parallel.**
   - Independent children branch from `origin/<default-branch>` (or `wave/<n>-<slug>`). Dependent children branch from their blocker's pushed, accepted branch (or from `wave/<n>-<slug>` once joined).
   - Each worker runs in its own isolated worktree on a branch named for the child issue (for example `feat/<ticket-id>-<slug>`).
   - Brief each worker with `fleet-worker` plus these **wave-mode overrides** (state them explicitly so the worker does not open a PR):
     - **Do not open a PR.** Push the child branch to `origin` only.
     - Return the pushed head SHA, base SHA, files changed, observed check/test output, and any UI evidence file paths in the final report (the orchestrator attaches UI media to the wave PR).
   - Move the child ticket to `In Progress` on dispatch.
2. **Independently review each child branch head (branch-only mode).**
   - Because child branches have no PR, do not pass a PR URL to `fleet-review`'s brief script. Instead, send a self-contained read-only review brief to a provider that wrote none of the child's commits containing:
     - repository, branch name, base SHA, and exact pushed head SHA (the reviewer fetches the pushed branch/SHA and diffs `<base>..<head>` rather than `pull/<n>/head`);
     - the ticket's Outcome, Non-goals, and Acceptance Criteria (with Verify and Evidence lines);
     - the worker's reported verification output and evidence.
   - Apply `fleet-review`'s grading (`blocker` / `should` / `nit`), round budgets (1 round default; up to 2 with the strongest reviewer for `t3-fleet-risky`), and fresh verification round on any new head. Require an explicit `VERDICT: APPROVE <sha>`.
   - Route `blocker` and `should` findings to a fix task on the same child branch (up to the fix budget, then one fresh-agent takeover; escalate if still stuck).
3. **Environment failures use no budget.**
   - Out-of-memory, unreachable machine, setup/sandbox error, or provider usage limit does not count as a fix attempt: retry on another eligible machine or fallback model from `fleet-models` and note the switch.

## Phase 2: Join the wave integration branch and maintain the draft wave PR

1. **Merge each accepted child with `--no-ff`.**
   - Once a child head has `VERDICT: APPROVE <sha>`, merge that exact commit into `wave/<n>-<slug>` (`git merge --no-ff <sha>`) and push `wave/<n>-<slug>`.
   - If a merge conflicts with a child that already joined, dispatch a fix task on the child branch to resolve cleanly, re-run checks, and get a fresh review before merging.
   - Move the child ticket to `In Review` once joined, and immediately dispatch any sibling children it unblocked.
2. **Open one draft wave PR on the first child join.**
   - Open a **draft** PR from `wave/<n>-<slug>` into the default branch on the first child merge so it spends no CI while the wave is still filling.
   - **Title:** carries the wave ticket in the repository's Conventional Commit format.
   - **Summary:** declares `Fixes <WAVE-ID>` when the PR completes the wave (or `Refs <WAVE-ID>` when part of the wave is held back, naming the held-back children) and `Fixes <CHILD-ID>` for each completed child (or `Relates to <CHILD-ID>` if the repository links children via `Relates to` and closes them after merge).
   - **Checklist & Evidence:** covers every joined child's acceptance criteria, lists observed verification output and uploaded UI media (`gh pr edit <n> --attach` when UI changed), and explicitly declares `UI changes: Yes` or `UI changes: No`.
   - Update the wave PR body and checklist as each subsequent child joins `wave/<n>-<slug>`.

## Phase 3: Ready, CI, final acceptance, and merge

1. **Mark ready when all shipping children have joined.**
   - If the default branch moved, merge `origin/<default-branch>` into `wave/<n>-<slug>` (never rebase a shared integration branch) and push.
   - Mark the wave PR ready for review (`gh pr ready <n>`) so CI and affected E2E suites run **once** on the joined tree.
   - Watch the PR using `fleet-gate`'s no-polling rules (`watch_pull_request` in T3 Code; elsewhere the harness's PR event mechanism or one background watch command).
2. **Fix CI failures and review comments.**
   - Follow `fleet-gate`'s event routing: rerun clear infrastructure flakes once; for real failures or review comments, dispatch a fix task targeting `wave/<n>-<slug>` (or the responsible child branch, then re-merge).
3. **Final-head independent acceptance and merge.**
   - Once CI is green on the current head SHA and the PR is neither `DIRTY` nor `BEHIND`, run a final-head `fleet-review` (using the wave PR URL) from a non-contributing provider to verify cross-child integration, no regressions, and every checklist item's evidence.
   - Apply all PR-body checklist updates in one edit before the final check wait.
   - When every `fleet-gate` condition passes on the exact current head SHA and final-head acceptance is `VERDICT: APPROVE <sha>`, squash-merge without asking (`gh pr merge <n> --squash --match-head-commit <sha>` with explicit linkage if the repo's default squash message drops it), unless the wave ticket explicitly requires human sign-off (in which case stop and report ready).

## Phase 4: Post-merge, Linear closeout, and next wave

1. **Close joined children in Linear.** Confirm the wave ticket and every joined child are `Done` in Linear; update any child that GitHub automation did not flip (for example when linked with `Relates to`).
2. **Confirm dev deploy.** If the repository deploys the default branch to a dev environment, watch the deploy workflow run to completion and report the dev URL — or diagnose and fix a deploy failure.
3. **Clean up.** Tear down child worktrees with the repository's worktree teardown command and delete merged branches you created.
4. **Report and continue.** Post a concise status (merged wave PR, children shipped, any held-back tickets, dev URL, and what starts next). Unless the user asked for only one wave, no wave remains, or the next wave is blocked on a human decision, start the next wave immediately.
