---
id: "flow-0246"
title: "Make claiming a task one atomic store operation, run by a helper"
status: "blocked"
priority: 2
project: "flow"
owner: ""
created: "2026-12-03"
started: ""
branch: ""
pr: ""
issue: ""
intent: "task-store-not-a-pain-point"
serves: ["G8", "G9"]
blocked_reason: "Waits on flow-0245, which this task builds on and shares files with."
cancelled_reason: ""
blocked_by: ["flow-0245"]
accepted_by: "CandidDan"
accepted_at: "2026-12-03T01:13:10Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/bin/task-store.mjs"
  - "project-template/.flow/bin/git-store.mjs"
  - "project-template/.flow/bin/task-store.contract.test.mjs"
  - "project-template/.flow/bin/claim-task.mjs"
  - "project-template/.flow/bin/claim-task.test.mjs"
  - ".flow/bin/claim-task.mjs"
  - "changes/flow-0246.md"
labels: [task-store, phase-1]
model: "opus"
effort: "high"
model_reason: "Concurrency on the shared store: a mistake lets two workers build one task, and the claim runs against `main` in every repo."
notes:
  - "2026-12-03: Written from the Flow project thread 'Write Phase 1 tasks for task-state database'. Phase 1 of ADR-0012. Tasks 0242 to 0247 are a chain: each depends on the one before because they share the store files.",
  - "2026-12-03: Depends on flow-0245. On accept, if flow-0245 is not done, write this task blocked with blocked_by ["flow-0245"] instead of ready (task-writer step 9)."
  - "2026-12-06: Renumbered from 0241-0246 to 0242-0247 before landing, because flow-0241 was allocated on main in the meantime."
asks: []
---

## Why and where this came from

- **Asked by:** Dan, Flow project, 3 Dec 2026 ("ok let's start", after ADR-0012 merged on 29 Nov).
- **Where it was agreed:** thread "Plan moving Flow task state to a database", and `docs/adr/0012-task-state-in-a-database.md`, Rollout, Phase 1.
- **The problem:** Today the claim is a list of git commands in the protocol that each worker types by hand. For a database store the claim must be one operation. This task writes the git version as a helper with the same guarantee: of two workers claiming at once, exactly one wins.

## Context

Phase 1 of ADR-0012 puts the existing git store behind a storage contract with no change in behaviour. The contract operations are `get`, `list`, `claim`, `transition`, `block`, `note`, `ask`, `create`, `ready`, `history`. A database store follows in Phase 2 and must pass the same contract tests. Nothing in this task may change what any repo observes: same files, same commits, same CLI output.

## Scope

- Add `claim(id, owner)` to the interface: move `ready` to `in_progress` only if no task with overlapping `touches` is `in_progress` or `in_review`. It sets `owner` and `started` (full UTC ISO datetime). Exactly one concurrent claimant succeeds; the rest get a refusal that says why (already claimed, overlap, not `ready`).
- The git store's `claim` runs the protocol's steps: fetch, re-read, check, edit the one task file, commit, push to `main`. A refused push means someone moved first: re-fetch and re-check, bounded retries, never `pull --rebase` over the refusal (the reason `allocate-task-id.mjs` documents).
- New CLI `claim-task.mjs <id> --owner <session>`, and with no id it claims the result of `ready()`. Exit 0 and prints the id on success; exit 1 with the reason when refused. Canonical adapter in `.flow/bin/`.
- Only the claim commit touches the store on `main`; the helper never runs from a feature branch and refuses if it detects one.

Does not touch: the protocol text (the last task), workflows, any other write.

## Acceptance criteria

- [ ] Given two claimers racing on one `ready` task against a shared fixture remote, when both run, then exactly one succeeds and the other is refused with 'already claimed'.
- [ ] Given a `ready` task whose `touches` overlap an `in_review` task, when `claim` runs, then it is refused naming the overlapping task.
- [ ] Given a successful claim, when the task file is read, then `status` is `in_progress`, `owner` is set and `started` is a full UTC datetime, not a date.
- [ ] Given a refused push, when `claim` retries, then it re-fetches and re-checks instead of rebasing, and gives up after the bound with a clear message.
- [ ] Given the helper run on a `flow/` feature branch, when it starts, then it refuses before writing anything.
- [ ] Given `claim-task.mjs` with no id and a ready queue, when run, then it claims the first id `ready()` returns.
- [ ] Given the task's changelog fragment `changes/flow-0246.md`, when the changelog check runs, then it states whether a caller must act (proved by the store-wide test `.flow/bin/changelog-fragments.test.mjs :: every claimed task that declares a changelog fragment has an entry stating its caller action`).

## Definition of done (inherited — do not edit)

Every criterion has a proving test (qa check passes) · security check no high/critical, or
visibly skipped as out of its trigger paths · code-review check blocking items resolved ·
build + lint + test pass · coverage ≥ `coverage_min` (a floor, not the gate) · PR open, task
linked, criteria checklist ticked with the proving test named.

The first three are **checks on the PR**, not subagents the worker runs — it does not certify
its own work. Build, lint, test and coverage are the worker's, and are owed before the PR opens.

## Notes / open questions

- Run all five gate commands locally before the first push. Open the PR as a draft and mark it ready only when the gate passes.
- If you need a path outside `touches`, block the task rather than widening it.
