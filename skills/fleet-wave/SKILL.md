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

Model selection and fallbacks live in `fleet-models`. Independent cross-provider review lives in `fleet-review`. This skill covers the wave loop itself.

## Ground rules

- **Never write product code yourself.** Every child implementation, fix, conflict resolution, and wave-level repair is dispatched to a worker in an isolated worktree. Your own writes are Linear status/comments, the wave PR body/checklist, PR watches, and merges (`--no-ff` into `wave/<n>-<slug>` and final wave PR merge).
- **One branch per child issue, one PR per wave.** Never bundle multiple issues into one child branch, never split one issue across several branches, and never open per-ticket PRs.
- **Honour every `blockedBy` relation.** Never start a child whose blocker is incomplete. Dependent children inside the same wave branch from their blocker's pushed, accepted branch (or from `wave/<n>-<slug>` once the blocker has joined) — never from `main` while the blocker is unmerged.
- **Never merge without independent acceptance.** Every child branch head is approved (`VERDICT: APPROVE <sha>`) by a reviewer from a different provider before joining `wave/<n>-<slug>`, and the final wave PR head is independently accepted before merging to the default branch.
- **Never poll GitHub.** Use `watch_pull_request` in T3 Code (and end your turn), or `gh-wait` (`checks`, `merged`, `run`) in the shell. Never use `sleep` loops.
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
   - Call `t3_environment_links`, `orchestrator_capabilities` (per reachable machine), and `t3_project_list` to find eligible machines, providers, and `projectId`s.
   - Read `~/.config/t3-linear-fleet/models.json` (`fleet-models`) to pick worker and reviewer models, respecting `replacedBy` and provider notes. Confirm at least two providers are usable so every review comes from a non-contributing provider.
3. **Create the wave integration branch.**
   - Fetch the repository's default branch (`origin/<default-branch>`). Never hardcode `main` if the repo uses another default branch.
   - Create and push `wave/<n>-<slug>` from the fetched default branch commit (or resume an existing `wave/<n>-<slug>` if the wave is already in flight).

## Phase 1: Child dispatch and review loop

While ready children exist and capacity is free:

1. **Dispatch ready children in parallel.**
   - Independent children branch from `origin/<default-branch>` (or `wave/<n>-<slug>`).
   - Dependent children branch from their blocker's pushed, accepted branch — or from `wave/<n>-<slug>` once the blocker has joined.
   - Each worker runs in its own isolated worktree (`isolation: "worktree"` or the repo's worktree setup script) on a branch named for the child issue (for example `feat/<ticket-id>-<slug>`).
   - Give each worker a self-contained brief: ticket outcome, acceptance criteria, base branch/SHA, repo setup/check commands, and an explicit instruction **not** to open a PR. The worker makes the smallest change that meets the acceptance criteria, runs local checks/tests, commits with Linear magic words (`Refs <CHILD-ID>` or `Fixes <CHILD-ID>`), pushes its branch, and returns the head SHA, files changed, and observed verification output (plus UI screenshots/recordings if applicable).
   - Move the child ticket to `In Progress` on dispatch.
2. **Independently review each child branch head.**
   - When a worker finishes, dispatch a read-only `fleet-review` task using a provider that wrote none of the child branch's commits.
   - The reviewer checks the exact pushed head SHA against its base for bugs, acceptance criteria, over-engineering, weakened tests, and non-goal leakage, and returns `VERDICT: APPROVE <sha>` or graded findings (`blocker` / `should` / `nit`).
   - Route `blocker` and `should` findings back to a fix task on the same child branch (up to the fix budget, then one fresh-agent takeover; escalate if still stuck). Every new head gets a fresh review verification.
3. **Handle environment failures without spending budget.**
   - Out-of-memory, unreachable machine, setup/sandbox error, or provider usage limit does not count as a fix attempt: retry on another eligible machine or fallback model from `fleet-models` and note the switch.

## Phase 2: Join the wave integration branch and maintain the draft wave PR

1. **Merge each accepted child with `--no-ff`.**
   - Once a child branch head has `VERDICT: APPROVE <sha>`, merge that exact commit into `wave/<n>-<slug>` with a real merge commit (`git merge --no-ff <sha>`) and push `wave/<n>-<slug>`.
   - If a merge conflicts with another child that already joined, dispatch a fix task on the child branch to merge/rebase cleanly, re-run checks, and get a fresh review before merging.
   - Move the child ticket to `In Review` once joined, and immediately dispatch any sibling children it unblocked.
2. **Open one draft wave PR on the first child join.**
   - Open a **draft** PR from `wave/<n>-<slug>` into the default branch as soon as the first child merges into it. Keeping it draft avoids spending CI while the wave is still filling.
   - **Title:** carries the wave ticket in the repository's Conventional Commit format (for example `feat(scope): ENG-100 Wave 2: ...`).
   - **Summary:** declares `Fixes <WAVE-ID>` when the PR completes the wave (or `Refs <WAVE-ID>` when part of the wave is held back, naming the held-back children) and `Relates to <CHILD-ID>` for each joined child (plus any additional linkage the repo's PR standard requires).
   - **Checklist & Evidence:** covers every joined child's acceptance criteria, lists observed verification output and uploaded UI media (`gh pr edit <n> --attach` when UI changed), and explicitly declares `UI changes: Yes` or `UI changes: No`.
   - As each subsequent child joins `wave/<n>-<slug>`, update the wave PR body and checklist to include it.

## Phase 3: Ready, CI, final acceptance, and merge

1. **Mark ready when all shipping children have joined.**
   - If the default branch moved, merge `origin/<default-branch>` into `wave/<n>-<slug>` (never rebase a shared integration branch) and push.
   - Flip the wave PR from draft to ready for review (`gh pr ready <n>`). CI and affected E2E suites now run **once** on the joined tree.
   - Watch the PR without polling (`watch_pull_request` in T3 Code, or `gh-wait checks <n>`).
2. **Fix CI failures and review comments.**
   - If CI fails: rerun once for clear infrastructure flakes; for real failures, diagnose from logs and dispatch a fix task targeting `wave/<n>-<slug>` (or the responsible child branch, then re-merge).
   - Address every human or bot review comment (fix or reply with a reason) and re-check after each push.
3. **Final-head independent acceptance.**
   - Once CI is green on the current head SHA and `mergeStateStatus` is `CLEAN`, run a final-head `fleet-review` from a non-contributing provider on the joined wave PR head to confirm cross-child integration, no regressions, and proof for every acceptance criterion.
   - Tick verified checklist boxes in one PR-body edit before the final check wait (so any metadata rerun completes before merge).
4. **Merge on green.**
   - When every check is green on the exact current head SHA, `mergeStateStatus` is `CLEAN`, all review threads are resolved, and final-head acceptance is `VERDICT: APPROVE <sha>`, squash-merge without asking:
     ```sh
     gh pr merge <n> --squash --match-head-commit <sha>
     ```
   - Never merge with red, pending, or skipped required checks, a stale review, or when the wave ticket explicitly requires human sign-off (in that case, stop and report ready).

## Phase 4: Confirm dev deploy and roll to the next wave

1. **Confirm dev deploy.** If the repository deploys the default branch to a dev environment, watch the deploy run (`gh-wait run --sha <merge-sha>`) and report the dev URL — or diagnose and fix a deploy failure.
2. **Clean up.** Tear down child worktrees using the repository's worktree teardown command and delete merged branches you created.
3. **Report and continue.** Post a concise status (merged wave PR, children shipped, any held-back tickets, dev URL, and what starts next). Unless the user asked for only one wave, no wave remains, or the next wave is blocked on a human decision, start the next wave immediately.
