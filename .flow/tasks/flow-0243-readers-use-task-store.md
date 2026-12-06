---
id: "flow-0243"
title: "Move every task reader onto the task-store interface"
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
blocked_reason: "Waits on flow-0242, which this task builds on and shares files with."
cancelled_reason: ""
blocked_by: ["flow-0242"]
accepted_by: "CandidDan"
accepted_at: "2026-12-03T01:13:10Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/bin/pick-task.mjs"
  - "project-template/.flow/bin/flow-dispatch.mjs"
  - "project-template/.flow/bin/flow-unblock.mjs"
  - "project-template/.flow/bin/flow-recover.mjs"
  - "project-template/.flow/bin/flow-state.mjs"
  - "project-template/.flow/bin/pick-task.test.mjs"
  - "project-template/.flow/bin/flow-dispatch.test.mjs"
  - "project-template/.flow/bin/flow-unblock.test.mjs"
  - "project-template/.flow/bin/flow-recover.test.mjs"
  - "project-template/.flow/bin/flow-state.test.mjs"
  - ".flow/bin/pick-task.mjs"
  - ".flow/bin/flow-unblock.mjs"
  - ".flow/bin/flow-recover.mjs"
  - ".flow/bin/flow-state.mjs"
  - ".flow/bin/flow-dispatch.mjs"
  - "changes/flow-0243.md"
labels: [task-store, phase-1]
notes:
  - "2026-12-03: Written from the Flow project thread 'Write Phase 1 tasks for task-state database'. Phase 1 of ADR-0012. Tasks 0242 to 0247 are a chain: each depends on the one before because they share the store files.",
  - "2026-12-03: Depends on flow-0242. On accept, if flow-0242 is not done, write this task blocked with blocked_by ["flow-0242"] instead of ready (task-writer step 9)."
  - "2026-12-06: Renumbered from 0241-0246 to 0242-0247 before landing, because flow-0241 was allocated on main in the meantime."
asks: []
---

## Why and where this came from

- **Asked by:** Dan, Flow project, 3 Dec 2026 ("ok let's start", after ADR-0012 merged on 29 Nov).
- **Where it was agreed:** thread "Plan moving Flow task state to a database", and `docs/adr/0012-task-state-in-a-database.md`, Rollout, Phase 1.
- **The problem:** Four helpers each carry their own copy of `readTasks` and read the task directory directly. Until they read through the store interface, a database store cannot replace git. This task moves them with no change in output.

## Context

Phase 1 of ADR-0012 puts the existing git store behind a storage contract with no change in behaviour. The contract operations are `get`, `list`, `claim`, `transition`, `block`, `note`, `ask`, `create`, `ready`, `history`. A database store follows in Phase 2 and must pass the same contract tests. Nothing in this task may change what any repo observes: same files, same commits, same CLI output.

## Scope

- `pick-task.mjs`, `flow-dispatch.mjs`, `flow-unblock.mjs`, `flow-recover.mjs` and `flow-state.mjs` read tasks through `openStore(...)` (`list`, `get`, `ready`) instead of calling their own `readTasks`, `readdirSync` or `readTasksFromOrigin`.
- Delete the duplicate `readTasks` functions. Keep the pure selectors (`pickTask`, `classifyBlocked`, `classifyStranded`, `planReleases`, `reconcile`) as they are; they take parsed tasks and have no store knowledge.
- Keep every CLI's arguments, output text and exit codes identical. Keep the `WORKING TREE` fallback wording in `flow-state`'s `source` string, because flightdeck-state refuses a project that carries it.
- Canonical's adapters in `.flow/bin/` pass canonical's store location through.

Does not touch: writes of any kind (the next task), `allocate-task-id.mjs`, `touches-guard.mjs`, `flow-doctor.mjs` (it validates the files themselves and stays git-specific), any workflow.

## Acceptance criteria

- [ ] Given the existing test suites for the five helpers, when they run unchanged except for fixtures, then they pass: output and exit codes did not change.
- [ ] Given a fixture store, when `pick-task` runs before and after this change, then it prints the same id.
- [ ] Given the source tree, when searched, then no helper other than the git store defines `readTasks` or reads `.flow/tasks/` directly for these five helpers.
- [ ] Given `flow-state --json` on a fixture, when run before and after, then the output is byte-identical.
- [ ] Given the canonical adapters, when run in canonical, then they read canonical's store.
- [ ] Given the task's changelog fragment `changes/flow-0243.md`, when the changelog check runs, then it states whether a caller must act (proved by the store-wide test `.flow/bin/changelog-fragments.test.mjs :: every claimed task that declares a changelog fragment has an entry stating its caller action`).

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
