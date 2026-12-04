---
title: "Building Pigeon With a Team of Agents"
date: 2026-12-04
summary: "I built an open-source webhook delivery platform with a team of AI agents driving a kanban board. Here is the workflow, the guardrails that keep it honest, and everything that broke before it worked."
tags: ["ai", "agents", "automation", "case-study", "engineering"]
showTableOfContents: true
layout: "simple"
---

> **TL;DR:**
> Pigeon is an open-source webhook delivery platform written in Go. I built it with four AI agents - an implementer, a reviewer, an architect and a devops engineer - coordinated through a kanban board. A hundred cards went through the board; ninety-seven closed. The interesting part was not the code generation. It was making a pipeline where "done" means reviewed and merged, not "an agent said it finished."

## The premise

On a side project, very little of my time goes into typing code. Most of it goes into deciding what to build next, checking whether the last thing actually worked, and keeping the repository honest about its own state. That is a coordination problem wearing an engineering costume.

So I stopped writing Pigeon directly and started writing the process that writes Pigeon. The rule I set for myself: if I cannot describe a task precisely enough to be reviewed, I do not understand it well enough to build it either.

This post is about that process - the trigger, the roles, the review loop, and the places where it quietly went wrong. It is not a pitch for autonomous software development. A few of the guardrails exist precisely because the agents got things confidently wrong.

## What Pigeon is

Pigeon is a webhook delivery platform: the thing on the sending side of an integration that takes your events and gets them to a partner's endpoint reliably, once an endpoint is slow, failing, or briefly dead.

- **Go** for the services, **PostgreSQL** for state, **Redis Streams** for the delivery queues.
- A transactional outbox written in the same transaction as the event, drained by a relay using `SKIP LOCKED` plus `LISTEN/NOTIFY`.
- At-least-once delivery with a five-second per-attempt deadline, HMAC request signing, per-endpoint leased concurrency, bounded retries with backoff, and replay.
- Producer and consumer portals, JSON Schema event types, API keys with one-time reveal, row-level security for tenant isolation.
- Apache-2.0, at [github.com/m7jay/pigeon](https://github.com/m7jay/pigeon).

It is a real system with a real spec: `REQUIREMENTS.md` holds the contract, with numbered acceptance criteria - fifty-four of them - and `PLAN.md` turns that contract into fourteen ordered slices, `S0` through `S13`. Everything the agents do is measured against those two files.

## The unit of work is a card

There is no chat loop. The queue is a kanban board, and a card is the only way work enters the system.

A card carries a title, a body with the acceptance criteria it intends to turn green, and dependencies. A card with an unfinished parent sits in `todo`; when the parents reach `done` the card auto-promotes to `ready`. That dependency edge is the trigger - not a cron job, not me remembering something. The build order in `PLAN.md` is encoded once, in card relationships, and the board enforces it.

A dispatcher ticks roughly once a minute, picks up `ready` cards, and spawns the agent profile the card is assigned to. Each agent gets its own git worktree on a branch named `wt/<card-id>-<slug>`, cut from the default branch. That detail matters more than it sounds: a shared checkout is a shared failure mode, and two agents switching branches under each other lose work. One worktree per card made parallelism boring, which is what I wanted.

## Four roles, four constitutions

Each agent has its own profile and its own rules file. Hermes calls it `SOUL.md`; it plays the same role as a `CLAUDE.md` or `AGENTS.md` - identity, hard constraints, and work protocol.

| Role | Writes code | Reviews | Merges | Special job |
|---|---|---|---|---|
| `pigeon-dev` | yes | no | never | implement, test, open one PR, request review |
| `pigeon-rev` | no | yes | yes | defect pass, verdict, merge, then close the card |
| `pigeon-arch` | no | design | no | specs, contracts, trade-off analysis |
| `pigeon-ops` | pipelines | no | no | CI, load harness, rollout and rollback |

The constraints are written as prohibitions, because that is what actually steers behavior: do not mark a card complete without running the tests; do not commit code that does not run; do not silently change an agreed interface; do not store secrets in version control.

The review rule is the important one. `pigeon-dev` is explicitly forbidden from closing a card that touches the repository. It opens a PR, verifies CI, and hands the card to the reviewer by name. There is no "no reviewer on this team" shortcut.

## The review loop

Here is the whole loop, end to end:

1. The implementer works the slice test-first, commits in Conventional Commits citing the requirement IDs it serves (`feat(api): issue producer API keys (FR-201, AC-07)`), pushes, and opens exactly one PR.
2. It confirms CI is green **on the head commit it pushed** - not "the branch has a green run somewhere" - and calls `kanban_request_review`, naming `pigeon-rev` as reviewer. The card moves to `review` and the dispatcher spawns the reviewer.
3. The reviewer has no checkout, so every read is pinned to a SHA: the diff, the file tree, the individual file contents. It runs a defect pass over authorization, tenant isolation, SQL and tests, and reports findings as `file:line - problem - fix`. A review that restates the diff is not a review.
4. It confirms the CI run for that exact SHA is `completed / success`, records a verdict as a card comment naming that SHA and at least one file it actually read, re-reads the head as the last step, and merges with `--rebase --match-head-commit <reviewed-sha>`.
5. Only then does it complete the card. A rejection calls `kanban_request_changes`, which requeues the card back to the implementer - the same branch, a second round - with the findings as the reason.

That last point is where the numbers get interesting. Across the project the board recorded **135 review handoffs and 48 change-request rounds**. Roughly a third of submissions came back with something to fix. The loop was not decorative.

## Where it broke, and what I changed

Everything below is a real failure, in roughly the order I hit it.

**GitHub would not let the bot review its own PR.** The token belongs to the PR author, so `gh pr review` was refused and `reviewDecision` stayed empty forever. Any gate keyed on GitHub's review state was dead on arrival. The fix was to move the source of truth: the card's own state machine is the gate, and only a reviewer completion can close a card.

**The head commit moved between review and merge.** The reviewer would read a diff, get distracted by CI polling, and merge a SHA it had not reviewed. Two changes fixed this: the verdict names the exact SHA, and the merge passes `--match-head-commit`. If anything lands on the branch after the verdict, GitHub refuses the merge instead of quietly shipping unreviewed code.

**Parallel agents filed the same bug three times.** The same flaky test was carded at 07:55, 08:13 and 08:15 - three agents independently root-causing one window, with one commit's worth of fix reviewed three times. I added a mandatory board query before filing: search for the test's name, and if an existing card is *about* it, comment your measurement there instead of filing. One flake, one card. Reviewer attention is the scarce resource in this loop.

**A stale error string silently froze the board.** Cards sat in `review` for hours with no reviewer process. The dispatcher kept refusing the spawn because the card's `last_failure_error` still held a rate-limit message from an earlier run, and the guard matched on that string long after the condition cleared. The fix was a state cleanup; the lesson was that a guard which refuses silently needs to print its reason.

**Authentication did not survive the execution model.** Routed agent runs did not load the profile environment, so `git push` failed on a missing token. I moved credentials into a `gh` hosts file plus a git credential helper, both of which work in a scrubbed shell - and kept them out of the repository entirely, so a leak is never a git history rewrite.

**Some tools simply refused.** `gh` was not on `PATH` and could not be added to it; the credential helper had to use an absolute path. The unattended command guard blocks `git push --force`, so replacing a branch means delete-and-re-push. And a red CI run could not be re-run with the available token - the only honest retry lever is a new commit, which means a flaky test gets carded, never silently called green.

**"Pause" was a lie the first time I tried it.** Blocking the cards did not stop the workers already in flight; they kept working and merging. The runbook now parks every card, kills live workers, and verifies with a dry-run command that reports exactly what the dispatcher would spawn. I paused and resumed the entire board mid-project to prove it.

## Agents that write their own runbooks

The part I did not expect to matter as much as it did: every agent is required to review its own work for reusable knowledge before completing a card, and to write a skill if it finds any.

A skill is a small markdown file with a trigger-first description, numbered steps with exact commands, a pitfalls section, and a verification step. Over the project the agents wrote dozens of them - how to stand up a disposable Postgres for the test suite, how to tell a flaky test from a real failure, how to detect that a worktree landed behind the base branch because a remote-tracking ref was stale, how to prove a routing change did not alter fan-out.

That is a self-improving loop with a narrow, honest mechanism behind it: the context window is the bottleneck, and a skill is a page you load only when it is relevant. A pitfall costs one agent one debugging session, gets written down, and stops costing anyone anything.

## What this is not

I want to be precise about the limits, because the interesting question is not whether agents can write code.

Most of the discipline here is **protocol, not enforcement**. The tool does not physically prevent an implementer from closing its own card; the profiles and the runbook agree not to, and the event log makes violations auditable after the fact. That is a weaker guarantee than a database constraint, and I would rather say so than imply the pipeline is safe by construction.

The hard gates are narrower and real: CI must be green on the exact reviewed SHA, the merge is pinned to that SHA, and nothing reaches the default branch except through a reviewed pull request.

There is also a human lever, deliberately. I can block, reassign or pause any card, and when a decision is genuinely mine - a contract change, a scope cut, a security trade-off - the card stops and waits for me.

## The numbers

| Metric | Value |
|---|---|
| Cards created | 103 |
| Cards completed | 97 |
| Review handoffs | 135 |
| Change-request rounds | 48 |
| Agent runs | 430+ |
| Card comments | 433 |
| Roles | 4 |
| Human merges | 0 |

The last row is the one I would put on a slide. Not because autonomy is the goal, but because it means the review loop, not my attention, was the thing keeping quality up.

## What I would tell someone building this

- **Make the state transition mean something.** "Done" has to mean reviewed and merged, or the board becomes a wish list with columns.
- **Pick one source of truth and let everything else be derived.** Mine is the card. GitHub's review pane lies here, so it does not get a vote.
- **Verify the artifact, not the claim.** The agent saying CI is green is not evidence. A run ID, a status and a head SHA are.
- **Design for the failure that looks like success.** A skipped test, a stale verdict, a merge of the wrong SHA - these all report green.
- **Let agents write down what they learn.** A pipeline that does not accumulate knowledge pays the same debugging cost forever.
- **Keep a lever you can pull.** Pause, reassign, block. The point of automation is not to remove the human from the loop; it is to make the human's time go where judgment is required.

Pigeon is still being built this way. The cards are less interesting than the process now, which I think is the right outcome - the process is the thing I would take to another project.
