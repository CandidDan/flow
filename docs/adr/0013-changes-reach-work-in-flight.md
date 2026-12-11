# ADR-0013: Changes reach work in flight, and orchestrators resume from the store

**Status:** Accepted (PR #329, 2026-12-07). Amended 2026-12-08: see *Amendments*.
**Date:** 2026-12-07
**Deciders:** Dan (sole maintainer)
**Intent:** `.flow/intents/changes-reach-work-in-flight.md` (PR #328)

## Context

Dan now plans in many chat threads (claude.ai Projects) instead of one Claude Code session, and
build accuracy has dropped. A requirement he changes in one thread does not reach the other
threads, the orchestrator, or workers already building. Separate Claude Code sessions have the same
problem: nothing joins them except the repo.

Two gaps in the protocol let this happen:

1. **A worker never re-checks its spec.** It reads its task, intent and workstream at claim and
   builds against that. If any of them changes before hand-off, nothing tells it. The gate checks
   the code against the task as the worker read it, so a PR built to an old requirement can go
   green.
2. **An orchestrator's working state has nowhere to live.** The protocol says "once the tasks are
   written, the session is over; the tasks are the handoff." That covers work already written
   down. It does not cover what an orchestrator was in the middle of: a change Dan gave it that is
   not yet in a file, a task it meant to re-scope, a question it is waiting on. When the session
   ends, that is lost, and a long workstream needs several orchestrator sessions.

Most of what is needed already exists. ADR-0009 gives workstreams a shared file with constraints,
and keeps progress derived. ADR-0007 makes a changed requirement a new intent that supersedes the
old one. ADR-0012 puts task state behind a storage contract with `notes` and `asks`. This ADR
joins them up.

## Decision

### 1. A decision only counts once it is in the repo

A requirement changed in a chat does not exist until it is written to one of these, depending
on what it affects:

| The change affects | It is written as | Approved by |
|---|---|---|
| One outcome | A new intent with `supersedes:` naming the old one | Merging its PR |
| Every intent in a workstream | A bullet under the workstream file's `## Constraints` | Merging its PR |
| One task's scope | An edit to the task body, through the store | The orchestrator, as today |
| Several intents that share no workstream | A new workstream holding them, with the change under its `## Constraints` | Merging its PR |
| The whole repo | VISION.md | Merging its PR |

Grouping ungrouped intents into a new workstream edits each intent's `workstream:` field, which
changes its blob sha. Every task in flight under those intents then reports a spec change. That
is the §3 row for a change that leaves the criteria as they were.

A chat (a Project thread, a ChatGPT thread, a Claude Code session) is never the record. A session
that hears a change writes it down before it does anything else with it.

### 2. A worker records its spec at claim

`claim` also records `spec`: a fingerprint of everything the worker is building against.

```yaml
spec:
  task: "<sha256 of the task body>"
  intent: "<git blob sha of the intent file>"             # empty if the task names none
  workstream: "<git blob sha of the workstream file>"     # empty if the intent names none
  vision: "<git blob sha of VISION.md>"                   # empty if the repo has none
```

Every blob sha is read from `origin/main` at the moment of the claim, and `spec-check` compares
against `origin/main` at the moment it runs. Blob shas come from git, so the fingerprint needs no
counter that someone has to remember to bump. The task body hash comes from the store, so it works with either store kind (ADR-0012 §1).

### 3. A worker re-checks its spec before it hands off

A new helper, `spec-check <task-id>`, compares the recorded `spec` with the current task body,
intent file, workstream file and VISION.md on `origin/main`, and also looks for any intent whose `supersedes:` names the
task's intent. The worker runs it at loop step 6 (rebase) and again just before step 8 (hand-off).

| Result | What the worker does |
|---|---|
| Nothing changed | Carry on. |
| A change that leaves this task's acceptance criteria as they were (an unrelated constraint, a typo) | Record the new `spec`, add a `notes` line naming what changed, carry on. |
| A change that adds to or narrows the acceptance criteria | Re-read, update the work, re-run the gate, record the new `spec`, and add a `notes` line naming what changed. |
| A change that contradicts work already done | `blocked`, with a `decision` ask carrying `Recommend:`. |
| The task's intent was superseded | `blocked`, with a `decision` ask: re-scope the task to the new intent, or cancel it. |

### 4. The PR shows a stale spec to the human

The review workflow runs the same comparison when a PR is marked ready. If the spec changed since
the worker last recorded it, the PR gets a **WARNING** comment listing what changed. It is a
warning, not a failure, under ADR-0007's teeth budget: it cannot fail a repo that was passing, and
it puts the fact in front of Dan at the merge, which is the touchpoint he already has.

### 5. One orchestrator per workstream at a time, resumed from the store

The store gains one record per workstream (and one per repo, for work with no workstream). An
orchestrator works a workstream the way a worker works a task:

```
1. claim the workstream record      owner = this session. Refused if another session holds it.
2. read the workstream file         purpose, constraints, dependencies
3. list the tasks for its intents   current state, derived as today
4. read the record's notes and asks what the last orchestrator was in the middle of
5. if a recorded spec differs from origin/main, re-check every task that is in flight
6. carry on
```

The record uses the same `notes` and `asks` shapes as a task, so `flow-doctor`, `flow-state` and
inflight read it with code that already exists. An orchestrator writes a `notes` entry after every
action, not only at the end, because the protocol already names it the most expensive session to
lose. The trip conditions in *Session hygiene* apply to it unchanged, and releasing the claim is
part of handing off.

An orchestrator reads code only to scope a task. It does not review a worker's code; the review
checks do that. This keeps its context small, so it needs replacing less often.

### 6. Chat products get a pointer, not a copy

`project-template/docs/chat-instructions.md` holds a short block to paste into any chat product's
own instructions (a claude.ai Project, a ChatGPT project). It states the rule from §1 and names
this repo. It does not restate the protocol: two copies drift.

### 7. Hooks tell an orchestrator when to hand off

A session cannot measure its own context, and the protocol tells it not to guess. A hook can,
from outside, because it is given the transcript's path. In Claude Code, on top of the
agent-agnostic rule in §5:

| Hook | Does |
|---|---|
| `SessionStart` | Adds the workstream record's latest `notes` to context, so a new orchestrator starts from the handoff without anyone pasting it. |
| `Stop` | At the end of each turn, if the transcript file is over a set size, or the store changed after the record's last `notes` entry, adds context saying so: write the handoff and end. |
| `PreCompact` (auto) | Blocks compaction, so the session cannot carry on past the point the protocol already treats as a hand-off. |

The `Stop` threshold sits well below the compaction point. Blocking an automatic compaction that
was started to recover from a context-limit error makes that request fail, so the `PreCompact`
block is a backstop, not the trigger. Other agents implement §5's rule their own way.

## Rejected alternatives

- **A manager agent that passes changes to workers by message.** Rejected: messages between
  sessions are the problem this ADR exists to fix. A relay is one more thread that can forget.
- **A `stream.md` per workstream with a hand-bumped `rev` counter.** Rejected: the workstream file
  already exists (ADR-0009), and git blob shas change on their own. A counter someone must remember
  to bump is wrong the first time they forget.
- **Progress or task lists in the workstream file.** Rejected by ADR-0009 §5 and still wrong: every
  status change would look like a spec change and make workers re-plan for nothing.
- **An orchestrator handoff file committed to `main`.** Rejected: it is written often, and ADR-0012
  is moving frequently-written state out of git commits for exactly that reason.
- **Fail the gate on a stale spec.** Rejected for now: it would fail repos that were passing, and a
  warning at the merge reaches the same person. Revisit if warnings get ignored (see below).
- **One long-running orchestrator per workstream.** Rejected: context degrades with length
  (*Session hygiene*). Many short sessions that resume from the store are cheaper and more
  accurate.

## Consequences

- A PR built to an old requirement is caught by the worker before hand-off, or shown to Dan at the
  merge, instead of merging quietly.
- Any orchestrator session can be ended at any time without losing state.
- The storage contract (ADR-0012 §1) gains a workstream record with `claim`, `note` and `ask`.
  That work waits on ADR-0012's database store, or is built for the git store first.
- Tasks to write once this is accepted (the orchestrator writes them; listed here so none is lost):
  1. `spec` at claim, and the `spec-check` helper, with tests.
  2. Protocol text: §1's rule, loop steps 6 and 8, and the orchestrator startup in §5.
  3. The PR warning in the review workflow. Intent and workstream text is written by whoever
     opened the PR, so it is untrusted input to the workflow: pass changed paths and shas through
     `env`, never `${{ }}` inside `run:`, and give the job `pull-requests: write` only.
  4. The workstream record in the storage contract.
  5. `project-template/docs/chat-instructions.md`.
  6. Claude Code hooks for orchestrator sessions (§7), in the Claude plugin layer.

## What would void this decision

- **The PR warning fires on most PRs.** Workstream files change too often to be a useful signal.
  Narrow the fingerprint to `## Constraints` only.
- **Dan still finds PRs built to an old requirement at merge, and the warning was there.** Warnings
  are being ignored. Make a stale spec block hand-off instead.
- **Orchestrator records go stale, with claims held by sessions that ended.** Add an expiry to the
  claim, as workers have recovery today.
- **A second operator joins.** ADR-0004's void condition for a second operator applies unchanged.

## Amendments

2026-12-08, after review of PR #329 and Dan's question on intents with no workstream:

- §1: a change that spans several ungrouped intents creates a workstream for them; a repo-wide
  change goes in VISION.md.
- §2: the fingerprint includes VISION.md, and every sha is read from `origin/main`.
- §3: a row for a change that leaves the task's criteria as they were.
- §7 and follow-up task 6: hooks that tell an orchestrator when to hand off.
- Follow-up task 3: the PR warning treats intent and workstream text as untrusted input.
