---
id: "flow-0245"
title: "Make creating a task an operation of the task-store interface"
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
blocked_reason: "Waits on flow-0244, which this task builds on and shares files with."
cancelled_reason: ""
blocked_by: ["flow-0244"]
accepted_by: "CandidDan"
accepted_at: "2026-12-03T01:13:10Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/bin/task-store.mjs"
  - "project-template/.flow/bin/git-store.mjs"
  - "project-template/.flow/bin/task-store.contract.test.mjs"
  - "project-template/.flow/bin/allocate-task-id.mjs"
  - "project-template/.flow/bin/allocate-task-id.test.mjs"
  - ".flow/bin/allocate-task-id.mjs"
  - "changes/flow-0245.md"
labels: [task-store, phase-1]
notes:
  - "2026-12-03: Written from the Flow project thread 'Write Phase 1 tasks for task-state database'. Phase 1 of ADR-0012. Tasks 0242 to 0247 are a chain: each depends on the one before because they share the store files.",
  - "2026-12-03: Depends on flow-0244. On accept, if flow-0244 is not done, write this task blocked with blocked_by ["flow-0244"] instead of ready (task-writer step 9)."
  - "2026-12-06: Renumbered from 0241-0246 to 0242-0247 before landing, because flow-0241 was allocated on main in the meantime."
asks: []
---

## Why and where this came from

- **Asked by:** Dan, Flow project, 3 Dec 2026 ("ok let's start", after ADR-0012 merged on 29 Nov).
- **Where it was agreed:** thread "Plan moving Flow task state to a database", and `docs/adr/0012-task-state-in-a-database.md`, Rollout, Phase 1.
- **The problem:** Creating a task today allocates the next id and pushes the new file to `main`, retrying on a refused push. A database allocates ids itself. This task makes creation a store operation so the id and queue-cap logic live behind the interface.

## Context

Phase 1 of ADR-0012 puts the existing git store behind a storage contract with no change in behaviour. The contract operations are `get`, `list`, `claim`, `transition`, `block`, `note`, `ask`, `create`, `ready`, `history`. A database store follows in Phase 2 and must pass the same contract tests. Nothing in this task may change what any repo observes: same files, same commits, same CLI output.

## Scope

- Add `create(task)` to the interface. The id is chosen by the store, and the task always lands as `proposed` (or `ready` only when the existing `acceptance.mjs auto` rules say it qualifies, as today).
- The git store's `create` is the current `allocateTaskId` logic: read `origin/main`, allocate, enforce `queue_cap`, write, commit, push, and on a refused push re-fetch and re-allocate. The `--dry-run`, `--write` flags and exit codes of `allocate-task-id.mjs` do not change.
- `allocate-task-id.mjs` becomes the CLI shell over `create`.
- Pure helpers (`nextId`, `queueCapRefusal`, the filename guards) stay where they are and keep their tests.

Does not touch: the id format (`flow-0242` style stays), claim, workflows.

## Acceptance criteria

- [ ] Given the existing `allocate-task-id` tests, when run, then they pass unchanged.
- [ ] Given a draft with status `ready` and the queue at its cap, when `create` runs, then it refuses before writing, committing or pushing.
- [ ] Given two concurrent creates against one fixture remote, when both run, then the two tasks get different ids.
- [ ] Given any call to `create` with a status other than `proposed` that does not qualify for auto-accept, when run, then it is refused.
- [ ] Given the contract suite, when run against the git store, then the create cases pass.
- [ ] Given the task's changelog fragment `changes/flow-0245.md`, when the changelog check runs, then it states whether a caller must act (proved by the store-wide test `.flow/bin/changelog-fragments.test.mjs :: every claimed task that declares a changelog fragment has an entry stating its caller action`).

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
