<p align="center">
  <a href="https://fantastic.dev"><img src="assets/fantastic-dev-logo.svg" width="80" height="80" alt="Fantastic.Dev" /></a>
</p>

<h1 align="center">T3 Linear Fleet</h1>

<p align="center"><strong>Plan a feature in Linear, then let a fleet of agents build it, get it green, and hand you the evidence.</strong></p>

<p align="center">A <a href="https://fantastic.dev">Fantastic.Dev</a> Project</p>

<p align="center">
  <a href="https://fantastic.dev"><img src="https://img.shields.io/badge/Fantastic.dev-94C173?style=for-the-badge&amp;logoColor=0c0e13" alt="Visit Fantastic.Dev" /></a>
  <a href="https://github.com/FantasticDevHQ"><img src="https://img.shields.io/badge/GitHub-0c0e13?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Fantastic.Dev on GitHub" /></a>
  <a href="https://www.youtube.com/@FantasticDevHQ"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Fantastic.Dev on YouTube" /></a>
  <a href="https://twitter.com/FantasticDevHQ"><img src="https://img.shields.io/badge/Twitter_%2F_X-0c0e13?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="Fantastic.Dev on Twitter / X" /></a>
</p>

<p align="center">
  <a href="https://github.com/FantasticDevHQ/t3-linear-fleet/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/FantasticDevHQ/t3-linear-fleet/check.yml?branch=main&amp;style=flat-square" alt="CI status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/FantasticDevHQ/t3-linear-fleet?style=flat-square" alt="License" /></a>
</p>

<p align="center"><a href="#requirements">Requirements</a> · <a href="#quick-start">Quick start</a> · <a href="#how-i-work">How I work</a> · <a href="#how-it-works">How it works</a> · <a href="#why-it-works-this-way">Why</a> · <a href="#linear-setup">Linear setup</a> · <a href="#usage">Usage</a> · <a href="#skills">Skills</a></p>

---

T3 Linear Fleet is a set of agent skills for solo developers who plan in [Linear](https://linear.app) and run coding agents through [T3 Code](https://github.com/pingdotgg/t3code). You plan a feature once. A fleet of agents builds it in parallel across your machines and model providers, gets everything green, and hands you evidence to review. You don't have to watch over them.

> **Unofficial.** Not affiliated with T3, T3 Code, or their authors.

## Requirements

| You need | Why | Needed for |
| --- | --- | --- |
| A coding agent that supports skills (Claude Code, Codex, OpenCode, Pi, Antigravity, …) | Runs the skills | Everything |
| Node.js 22 or newer with `npx` | Installs the skills with the `skills` CLI | Install |
| A [Linear](https://linear.app) workspace, reached through the [Linear MCP server](https://linear.app/docs/mcp) or [linear-cli](https://github.com/nesszer/linear-cli) | Projects and tickets live there | Every skill except `fleet-models` |
| Linear's GitHub integration, with magic-word commit linking on | Tickets follow commits and merges | `fleet-run` |
| [T3 Code](https://github.com/pingdotgg/t3code) | Machines, providers, models, and the tools that dispatch workers | `fleet-run`, `fleet-models` |
| At least **two** model providers in T3 Code (for example Claude and Codex) | Every review comes from a provider other than the writer's | `fleet-run` |
| A GitHub repository and the [GitHub CLI](https://cli.github.com) (`gh`), signed in | PRs and checks | `fleet-run`, `fleet-worker` |
| `gh` **2.99.0 or newer** (the first release with `--attach`) | Uploads screenshots and recordings as PR evidence (CI artifacts are the fallback) | Runs with UI tickets |
| CI that runs on pull requests into `feat/**` and on pushes to `feat/**` | Ticket PRs merge into the feature branch only when checks pass | `fleet-run` |

Optional: more linked machines in T3 Code (local or cloud) to run more workers at once, and a preview or remote end-to-end setup for UI evidence. `fleet-setup` checks most of this for you.

## Quick start

### Have my agent set this up

Copy this into your coding agent (Claude Code, Codex, or another agent that supports skills), in any directory:

```text
Install the T3 Linear Fleet skills from https://github.com/FantasticDevHQ/t3-linear-fleet
for my coding agents, using the public `skills` CLI (https://skills.sh).

1. Check that Node.js 22 or newer and npx are available. Stop and tell me if not.
2. Run `npx skills@latest add FantasticDevHQ/t3-linear-fleet --list` and show me
   the available skills.
3. Install them globally for the agents I use:
   `npx skills@latest add FantasticDevHQ/t3-linear-fleet --global --skill '*'`
   Ask me which agents to target if the CLI cannot detect them.
4. Verify with `npx skills@latest list --global` that `fleet-plan` is installed.
5. Check whether my agent can reach Linear, through either:
   - the Linear MCP server (https://linear.app/docs/mcp), at
     https://mcp.linear.app/mcp, or
   - linear-cli (https://github.com/nesszer/linear-cli): `linear-cli --version`.
   If neither works, tell me how to connect the MCP server for my agent, or how
   to install linear-cli (`cargo install linear-cli`) and authenticate it
   (`linear-cli setup`). Do not ask me for an API key in chat. Do not create,
   edit, or delete any Linear data. Only report whether access is available.
6. Check that T3 Code (https://github.com/pingdotgg/t3code) is how I run my
   agents if I want to use fleet-run; it needs T3 Code's orchestration tools.

Report the commands you ran, the installed skills, the agents they were linked
to, and whether Linear access is ready. Do not claim anything you did not verify.
```

### Manual setup

Requires Node.js 22 or newer with npx. Using the skills also needs a Linear workspace, connected through either:

- the [Linear MCP server](https://linear.app/docs/mcp) at `https://mcp.linear.app/mcp`, added to your agent; or
- [linear-cli](https://github.com/nesszer/linear-cli): `cargo install linear-cli`, then `linear-cli setup`.

`fleet-run` also needs [T3 Code](https://github.com/pingdotgg/t3code), which provides the orchestration tools.

List the skills, then install them globally:

```sh
npx skills@latest add FantasticDevHQ/t3-linear-fleet --list
npx skills@latest add FantasticDevHQ/t3-linear-fleet --global --skill '*'
```

Verify the install:

```sh
npx skills@latest list --global
```

Expected result: `fleet-plan` appears in the list for your agents. Then ask your agent to "set up the fleet" (`fleet-setup`), and "plan this feature with fleet-plan" to start a Linear plan.

## How I work

This is the setup the skills were built around. It is not required, but the skills assume its shape.

```mermaid
flowchart TB
  WS[Linear workspace<br/>t3-fleet labels live here]
  WS --> P1[Parent team:<br/>a product family or org]
  WS --> P2[Parent team:<br/>open source]
  WS --> P3[Parent team:<br/>client work]
  P1 --> T1[Team = one repository]
  P1 --> T2[Team = one repository]
  P2 --> T3[Team = one repository]
  T1 --> PR1[Project = one feature<br/>intent brief + Approved line]
  T1 --> PR2[Project = maintenance<br/>work the features don't need]
  PR1 --> I1[Ticket = one PR]
  PR1 --> I2[Ticket = one PR]
  PR1 --> I3[Ticket = one PR]
```

- **One team per repository.** Each repository gets its own Linear team, with its own ticket prefix (for example `ENG-123`). A ticket ID tells you which codebase it belongs to, branches and commits carry it, and the team's GitHub automation only has to know one repository.
- **Parent teams group related repositories.** Products from the same family, open-source tools, and client work each sit under their own parent team. Shared labels can live on a parent team so every repository team below inherits them.
- **Labels that every team needs live at the workspace.** The `t3-fleet` group is used by teams under every parent, so it lives at the workspace. Linear label names must be unique across the workspace and all teams, which is why each fleet label has the `t3-fleet-` prefix.
- **A project is one feature.** The project description is the intent brief: problem, users, definition of done, non-goals, constraints, decisions, release checks, and a dependency graph of every ticket. `fleet-plan` writes it; `fleet-refresh` brings older projects up to it.
- **A ticket is one PR.** It has an outcome, numbered requirements, acceptance criteria with `Verify` and `Evidence`, a design image for UI work, and a Fleet section that names its model and effort.
- **Work the feature doesn't need goes elsewhere.** Follow-ups found during a feature (tooling, flaky tests, lint) move to a separate maintenance project of the same team, so a feature's run stays focused on its definition of done.
- **Done means merged.** A ticket is Done when its work reaches the default branch. Before that, a merge into the feature branch moves it to an "Integrated" status, or leaves it as it was if you chose "no action".

## How it works

A feature goes through four stages. You talk to the agent in the first stage and review in the last. The middle runs unattended. It pauses only for what the orchestrator cannot settle itself, for example a costly or irreversible decision, a conflict with the intent brief, or a ticket that stays blocked after a takeover. It asks all of these in one batch. The full list is in `fleet-run`'s [Escalations](./skills/fleet-run/SKILL.md#escalations) section.

```mermaid
flowchart LR
  subgraph Plan["1. Plan (you + planner)"]
    A[Feature idea] --> B[fleet-plan:<br/>intent brief + tickets]
    B --> C{One batch of<br/>questions}
    C --> D[Approved: line<br/>in the brief]
  end
  subgraph Run["2. Run (unattended)"]
    D --> E[fleet-run preflight:<br/>machines, models, CI]
    E --> F[Integration branch<br/>feat/project-name]
    F --> G[Dispatch ready tickets<br/>to workers]
    G --> H[Worker: one ticket,<br/>one PR, proof]
    H --> I{fleet-gate:<br/>green + review?}
    I -- no --> J[Fix task or takeover]
    J --> H
    I -- yes --> K[Merge into<br/>integration branch]
    K --> G
  end
  subgraph Finish["3. Finish"]
    K --> L[Feature review by<br/>another provider]
    L --> M[Evidence packet<br/>on the feature PR]
  end
  M --> N[4. You review<br/>evidence and merge]
```

Workers spread across your machines and model providers. The orchestrator picks each ticket's model from the ticket's Fleet section. Every ticket PR must pass its checks and an independent review by a capable model from a different provider than the one that wrote it. Risky tickets and the finished feature get the strongest reviewer:

```mermaid
flowchart TB
  O[fleet-run<br/>orchestrator in T3 Code]
  O -->|dispatch| M1[Local machine]
  O -->|dispatch| M2[Cloud machine A]
  O -->|dispatch| M3[Laptop]
  M1 --> W1[Worker: Claude] & W2[Worker: Codex]
  M2 --> W3[Worker: Codex] & W4[Worker: Gemini]
  M3 --> W5[Worker: Claude]
  W1 & W2 & W3 & W4 & W5 -->|one PR each| GH[(GitHub:<br/>feat/project-name)]
  GH -->|checks + independent review| O
  O -->|status, Run log| L[(Linear project)]
```

### What a ticket contains

Every ticket follows one template, so any agent can build it without asking. A shortened example:

```markdown
## Outcome
Members can archive several rows at once from the members table.

## Requirements
- **REQ-001:** When a member selects rows and chooses Archive, the system shall archive every selected row.

## Scope
- Bulk archive from the table's selection bar.
- Decided: archived rows leave the default view; no undo (owner, 2026-11-21).

## Acceptance criteria
- [ ] **AC-1 (REQ-001):** Given 3 selected rows, When the member chooses Archive, Then all 3 show as archived.
  - Verify: E2E test "bulk archive" passes on the PR.
  - Evidence: run output and a screenshot attached to the PR.

## Design
<screenshot of the target>

## Fleet
- Model: claude-opus-5-5
- Effort: medium
- Why: ordinary UI work with a clear spec
```

- **Outcome, Requirements, Scope:** what to build and the decisions already made. Requirements use the EARS pattern ("When …, the system shall …") and are numbered so each one can be traced to a test.
- **Acceptance criteria:** each one has a `Verify` line (a test or check that runs on the PR) and an `Evidence` line (what the PR shows). Nothing can only be proven after merge.
- **Fleet:** which model builds the ticket and how hard it thinks. Edit these two lines to change them.
- **Labels:** the `t3-fleet` labels below, plus the team's own area and type labels.

### Model and effort

Each ticket names its model and effort in its Fleet section.

- **Where the choice comes from.** `fleet-setup` and `fleet-models` read your favorite models from T3 Code and ask you once to rate each one for **intelligence**, **taste** (design and API judgment) and **cost**, from 1 to 9 (higher is better, so cost 9 means nearly free). The ratings live in `~/.config/t3-linear-fleet/models.json`. When you add a favorite later, you are asked about that one only.
- **How a ticket gets its model.** Planning weighs intelligence first, then taste, then cost:

  | Ticket | Model | Effort |
  | --- | --- | --- |
  | Mechanical, fully specified (config, triggers, small copy changes) | cheapest model with intelligence 6+ | `low` or `medium` |
  | Ordinary implementation | intelligence 7+, then cheapest | `medium` |
  | User-facing UI, copy, or API design | taste 7+, then smartest | `medium` or `high` |
  | `t3-fleet-foundation`, `t3-fleet-risky`, or novel work | smartest, then best taste | `high` or `xhigh` |
  | Money, security, or permanent data | smartest | `xhigh` or `max` |

- **Effort levels.** `low`, `medium`, `high`, `xhigh`, `max`. Each provider names its setting differently (`effort`, `reasoningEffort`, `thought_level`, `thinking`); `fleet-run` maps the level to it, or to the nearest lower level the model offers (the lowest one if none is lower). A model with no effort setting runs without one. Special modes such as "ultra" or "ultrathink" are used only if you ask for them in the run request.
- **Reviewers.** Every ticket is reviewed by a model from a provider that wrote none of its code: a capable, inexpensive one (intelligence 7+, then cheapest) for ordinary tickets, and the strongest one for risky tickets. The whole feature is reviewed by the strongest model from a provider other than the one that wrote most of it.
- **Keeping a favorite out of the fleet.** To keep a model as a T3 Code favorite but never use it in the fleet, give its entry in `models.json` a replacement, for example `"replacedBy": {"model": "claude-opus-5-5", "effort": "high"}`. Planning writes the replacement instead, and `fleet-run` swaps it in wherever a ticket or reviewer would have used the replaced model.
- **When a model is missing.** If no machine offers a ticket's model, `fleet-run` uses the closest rated favorite and notes the swap in the Run log.
- **Overrides.** Edit a ticket's Fleet lines, or say it in the run request: "everything on Codex", "max effort for ENG-42". The run request wins.

### The t3-fleet labels

| Label | Effect on the run |
| --- | --- |
| `t3-fleet-foundation` | Shared groundwork (schema, contracts, registries). Runs first; everything else waits for it. |
| `t3-fleet-local-only` | Needs something only your local machine has (a device, simulator, local credential). Runs only there. |
| `t3-fleet-schema-change` | Changes the database schema after the foundation. These run one at a time. |
| `t3-fleet-risky` | Security, auth, data, money, migrations, or concurrency. Gets the strongest reviewer and up to two review rounds. |

### Terms used here

- **Intent brief:** the Linear project's description. It states the problem, users, definition of done, non-goals, constraints, decisions, release checks, and a graph of every ticket, and ends with an `Approved:` line.
- **Definition of done:** what a user can see or do when the feature ships. Every ticket serves part of it; nothing else is built.
- **Integration branch:** `feat/<project>` (for `fleet-run`, receiving ticket PRs) or `wave/<n>-<slug>` (a **wave integration branch** for `fleet-wave`, receiving accepted child branch merges with no per-ticket PRs). One PR takes it to the default branch.
- **Run log:** the record of every attempt (worker, machine, model, PR, decisions, open questions). It lives in Linear for the whole run, so a restarted or compacted orchestrator, or a different model, can resume from it.
- **Evidence packet:** what you review at the end: a recording or transcripts of the feature working, each acceptance criterion linked to its proof, and the decisions made for you.
- **Escalation batch:** the few questions only you can answer (product rules, missing secrets, scope gaps, blocked tickets), asked together as soon as everything that does not need an answer is moving.
- **Release checks:** things that can only be checked after release (live services, production metrics). They never block a merge.
- **Possible follow-ups:** ideas found during a run that the plan doesn't need. They are listed for you, never built or filed on their own.

## Why it works this way

Each choice answers a problem that shows up when agents build features unattended.

- **Almost all talking happens up front.** An agent that has to ask a question halfway through either stops or guesses. So `fleet-plan` settles every product decision before a ticket exists. It asks one short question first if the goal is unclear, then the rest in one batch with recommended defaults, and records the answers in the brief. During the run, workers never ask you. The orchestrator takes safe, reversible defaults itself, escalates only what it cannot settle (see `fleet-run`'s Escalations section), and asks in one batch once everything else is moving.
- **Acceptance happens inside the PR.** A criterion that can only be checked after merge or in production blocks the merge forever, so an unattended agent loops, skips it, or asks. Every criterion has a `Verify` line that runs on the PR (a test, CI, a remote end-to-end run) and an `Evidence` line it produces. Things that can only be checked after release go in a separate, non-blocking list.
- **The least change.** Each ticket is the least change that meets its outcome, and the plan is the fewest tickets that meet the definition of done. Once the plan is approved, the run does not add or widen tickets on its own: ideas found during the run come back to you as a list of possible follow-ups, and a real gap in the plan is put to you as a question (add one ticket, change the definition of done, or stop).
- **Few, meaningful tickets.** One ticket is one reviewable PR with one outcome. There is no point cap: splitting work to fit an estimate makes slivers that share context and multiply review overhead.
- **One integration branch per feature.** Ticket PRs merge into `feat/<project>`, not `main`. The feature lands as one PR you review once, with the evidence for the whole feature. `main` stays releasable the whole time.
- **Commits carry the ticket, not PR titles.** Every commit says `Fixes ENG-123` or `Refs ENG-123`, which Linear's GitHub integration reads. Branch rules move a ticket to an "Integrated" status (or take no action) when it merges into the feature branch, and to Done when the feature reaches `main`. If those rules are missing, `fleet-run` corrects the statuses by hand.
- **The right model for each ticket.** You rate your favorite models once for intelligence, taste, and cost (`fleet-models`). Each ticket then gets the candidate that fits its risk and kind of work, weighing intelligence first, then taste, then cost: mechanical work can go to a cheaper model, and money, security, or permanent-data work needs a high intelligence rating. The choice reflects your own experience, not a hardcoded table.
- **Review by a different provider.** A model reviewing its own provider's code shares its blind spots. Every ticket is verified and reviewed by a model from another provider: a capable, inexpensive one for ordinary tickets, and the strongest one for risky tickets and the whole feature.
- **The orchestrator never codes.** Every change, however small, goes to a worker and through review, so nothing reaches the feature branch that an independent reviewer has not approved.
- **No config file for machines.** Machines and models change often, so `fleet-run` discovers them through T3 Code every time it runs.
- **Read changes back.** APIs sometimes report success for a write they did not apply. When `fleet-refresh` and `fleet-setup` change Linear, they read each change back before they report it.

## Linear setup

Run `fleet-setup` once (ask your agent to "set up the fleet"). It checks Linear access, T3 Code, and the GitHub CLI, creates the `t3-fleet` label group (`t3-fleet-foundation`, `t3-fleet-local-only`, `t3-fleet-schema-change`, `t3-fleet-risky`) at the right level of your workspace, rates your favorite models, and ends with a ready checklist. Run it again any time; it only fixes what is missing.

Two Linear settings cannot be changed through the API, so `fleet-setup` walks you through them, once per team (Settings > Team > Workflows & automations):

1. Turn on **Link commits to issues with magic words** and add the GitHub push webhook that Linear shows. The fleet links work through commits (`Fixes ENG-123`, `Refs ENG-123`), not PR titles, and the feature PR lists every ticket again, because Linear does not re-detect tickets merged into a feature branch.
2. Add branch-specific rules: a merge into `^feat/.*` moves the ticket to an "Integrated" status (or "no action"), and a merge into `main` moves it to Done.

Your repository's CI must also run on pull requests into `feat/**` and on pushes to `feat/**`, not only on the default branch. `fleet-refresh` plans this as a prerequisite, and `fleet-run` checks it before it starts.

See [Linear's GitHub integration docs](https://linear.app/docs/github) for details.

## Usage

Each skill runs from a prompt in your agent (in T3 Code for `fleet-run`). Slash forms work in agents that support them; plain sentences work everywhere.

**First time: set up and rate your models**

```text
/fleet-setup
```

Checks Linear, T3 Code, and GitHub access, creates the `t3-fleet` labels, and asks you once to confirm ratings for your favorite models. Run it again any time something seems off. To change a rating later: "reclassify my models" (`fleet-models`).

**Plan a new feature**

```text
/fleet-plan Members can bulk-archive from the members table
```

The planner reads the code, writes the intent brief and tickets, has a fresh agent cold-read them, and asks you every question in one batch. It creates the Linear project only after you approve.

**Bring an existing Linear project up to the standard**

```text
/fleet-refresh https://linear.app/acme/project/billing-export-1a2b3c4d5e6f
```

Audits the project, shows a change plan (what it keeps, rewrites, merges, moves out, or adds), asks you once, and patches the tickets in place. Run it again later to catch drift since approval.

**Build it**

```text
/fleet-run https://linear.app/acme/project/billing-export-1a2b3c4d5e6f
```

If the plan needs secrets or external accounts (API keys, a payment sandbox, an email provider), add them to the project's secrets manager before you start: planning and preflight check them by name, and a missing one stops the tickets that need it. Many projects need none.

Start the run on the provider with the most usage headroom: the orchestrator works for hours. Messaging the run thread from a client with a different default model (for example the mobile or web app) can switch the orchestrator's model; it notices and says so, but switch it back if you did not mean to. Machines that run workers must stay awake for the whole run, so disable sleep on a laptop or use always-on machines.

The orchestrator checks your machines and the plan, creates `feat/billing-export`, dispatches tickets as their blockers merge, gets each one reviewed and green, and ends with a feature PR and an evidence packet for you to review. Limits and overrides go in the same request:

```text
/fleet-run <project URL> — max 4 workers, fix budget 2
/fleet-run <project URL> — everything on Codex
/fleet-run <project URL> — max effort for ENG-42
/fleet-run <project URL> — stack dependent tickets
```

With "stack dependent tickets", a ticket whose only blocker has an open, green PR starts on top of it as a two-layer [stacked PR](https://github.com/github/gh-stack) instead of waiting for it to merge. This needs the `gh-stack` extension (`gh extension install github/gh-stack`) and stacked PRs on the repository; without them, the run waits as usual.

**Reviews on demand**

```text
/fleet-review https://github.com/acme/app/pull/123
/fleet-panel-review the plan in https://linear.app/acme/project/billing-export-1a2b3c4d5e6f
```

`fleet-review` gets an independent review from a different provider than the one that wrote the code. `fleet-panel-review` asks three flagship models from three providers for scored verdicts on a plan or a large feature.

**Ship a single wave without per-ticket PRs**

```text
/fleet-wave Wave 2
```

Dispatches each child ticket in its own worktree and branch, runs cross-provider review on each child branch head, merges accepted commits (`--no-ff`) into `wave/<n>-<slug>`, keeps one draft wave PR while the wave fills so CI runs once when ready, merges on green, and rolls into the next wave.

**Build one ticket yourself**

```text
/fleet-worker ENG-123
```

Builds a single ticket to the worker contract: the smallest change, proof for every criterion, one PR, and a report line. Useful outside a run.

## Skills

| Skill | Status | What it does |
| --- | --- | --- |
| [fleet-setup](./skills/fleet-setup/SKILL.md) | Ready (1.3.0) | One-time setup and health check: Linear access (MCP or linear-cli), T3 Code providers, the GitHub CLI, the t3-fleet labels, Linear's GitHub automation, and your model ratings. Safe to rerun. |
| [fleet-plan](./skills/fleet-plan/SKILL.md) | Ready (3.3.0) | Plans a feature as a Linear project: intent brief, one batch of questions with defaults, a cold read, the fewest tickets, EARS requirements traced to acceptance criteria provable inside the PR, and a readiness gate. |
| [fleet-models](./skills/fleet-models/SKILL.md) | Ready (1.3.0) | Classifies your favorite models in T3 Code once (intelligence, taste, cost, best use) from suggested defaults you confirm, asks again only about new favorites, keeps optional per-provider notes (ticket kinds to avoid, budget caps), and holds the rule for picking each ticket's model. |
| [fleet-run](./skills/fleet-run/SKILL.md) | Ready (2.2.0) | The orchestrator, which never writes code: preflight, integration branch, foundation first, dispatch on blockers across T3 Code machines and providers, merge and freeze rules, takeovers, wake-ups and a watchdog, batched escalation, feature review, and the evidence packet. |
| [fleet-wave](./skills/fleet-wave/SKILL.md) | Ready (1.0.0) | Orchestrates a Linear wave (`Wave N: …`) onto one wave integration branch (`wave/<n>-<slug>`) with no per-ticket PRs: parallel child worktrees, cross-provider review per child head, `--no-ff` joins, one draft-to-ready wave PR so CI runs once, merge on green, dev deploy check, and next-wave rollover. |
| [fleet-refresh](./skills/fleet-refresh/SKILL.md) | Ready (2.1.0) | `/fleet-refresh <Linear project URL>`: audits a project written to an older standard and rewrites it in place to the fleet spec, keeping IDs and history, so `fleet-run` can execute it. |
| [fleet-worker](./skills/fleet-worker/SKILL.md) | Ready (2.2.0) | The worker brief: intent, smallest change, proof, ownership through green, escalation to the orchestrator, fixed report line. |
| [fleet-gate](./skills/fleet-gate/SKILL.md) | Ready (2.2.0) | Ticket and final merge gates, PR watching without polling, event routing, and the freeze on a red integration branch. |
| [fleet-review](./skills/fleet-review/SKILL.md) | Ready (2.2.0) | Independent review of every ticket and the feature by a different provider, with acceptance verification, with blocker / should / nit severity, a ledger, and checks for over-engineering and weakened tests. |
| [fleet-panel-review](./skills/fleet-panel-review/SKILL.md) | Ready (2.0.0) | Optional review by a panel of three flagship models from three providers, with scores per round, synthesis, and firm scope control. For plans, contracts, and large features. |

The skills require Linear, through the [Linear MCP server](https://linear.app/docs/mcp) or [linear-cli](https://github.com/nesszer/linear-cli), and [T3 Code](https://github.com/pingdotgg/t3code) for orchestration. No config file lists your machines or models: `fleet-run` discovers your linked machines, their providers and models, and the repository's project on each machine through T3 Code every time it runs, so machines can come and go. Set limits in the request itself, for example "run this project, max 8 workers". Each ticket names the model that builds it and an effort level (`low` to `max`) in a short Fleet section. Planning picks them from your favorite models in T3 Code, using the ratings you gave each one through `fleet-models`, which keeps them in one file, `~/.config/t3-linear-fleet/models.json`. Edit that section to change a ticket's model, or override it in the run request. The skills never assume a specific secrets manager; they use whatever your project declares.

### Upgrading from the old skill names

The skills were renamed to `fleet-*` in 2.0.0. Remove the old entries from every machine and harness that runs fleet agents: `project-run`, `project-refresh`, `ticket-worker`, `pr-gate`, `review-loop`, and `panel-review`. A harness that still has them may load them instead of the `fleet-*` skills and follow outdated rules. `npx skills@latest list --global` shows what is installed; remove them with the tool you installed them with.

## Contributing

Contributions are welcome. Read the
[contributing guide](https://github.com/FantasticDevHQ/.github/blob/main/CONTRIBUTING.md)
and [Code of Conduct](https://github.com/FantasticDevHQ/.github/blob/main/CODE_OF_CONDUCT.md),
and report vulnerabilities privately as described in the
[security policy](https://github.com/FantasticDevHQ/.github/blob/main/SECURITY.md).

Source development needs Node.js 22 or newer. There is no package manager step:
the checks use only Node.js built-ins, so no dependency install is needed.

```sh
node scripts/check.mjs   # skill frontmatter and listing validation, plus PR standard tests
```

Follow [AGENTS.md](AGENTS.md) for skill rules. Pull requests follow the
[PR standard](docs/pull-request-standard.md).

## Credits

The orchestration patterns are informed by Theo's [tstack](https://github.com/t3dotgg/tstack) skills (MIT). Everything here is written independently and has no dependency on tstack.

## License

[MIT](LICENSE), Copyright (c) 2026 Kelly Kampen.
