---
id: "flow-0242"
title: "Add a task-store interface with a git store for reads, chosen by store.kind"
status: "ready"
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
blocked_reason: ""
cancelled_reason: ""
blocked_by: []
accepted_by: "CandidDan"
accepted_at: "2026-12-03T01:13:10Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/bin/task-store.mjs"
  - "project-template/.flow/bin/git-store.mjs"
  - "project-template/.flow/bin/task-store.test.mjs"
  - "project-template/.flow/bin/task-store.contract.test.mjs"
  - ".flow/bin/task-store.mjs"
  - "project-template/.flow/config.yml"
  - "changes/flow-0242.md"
labels: [task-store, phase-1]
notes:
  - "2026-12-03: Written from the Flow project thread 'Write Phase 1 tasks for task-state database'. Phase 1 of ADR-0012. Tasks 0242 to 0247 are a chain: each depends on the one before because they share the store files."
  - "2026-12-06: Renumbered from 0241-0246 to 0242-0247 before landing, because flow-0241 was allocated on main in the meantime."
asks: []
---

## Why and where this came from

- **Asked by:** Dan, Flow project, 3 Dec 2026 ("ok let's start", after ADR-0012 merged on 29 Nov).
- **Where it was agreed:** thread "Plan moving Flow task state to a database", and `docs/adr/0012-task-state-in-a-database.md`, Rollout, Phase 1.
- **The problem:** ADR-0012 puts task state behind a storage contract so a database can replace git files. This is the first piece: the interface and the git side of its read operations. Nothing calls it yet, so nothing changes for any repo.

## Context

Phase 1 of ADR-0012 puts the existing git store behind a storage contract with no change in behaviour. The contract operations are `get`, `list`, `claim`, `transition`, `block`, `note`, `ask`, `create`, `ready`, `history`. A database store follows in Phase 2 and must pass the same contract tests. Nothing in this task may change what any repo observes: same files, same commits, same CLI output.

## Scope

- New `task-store.mjs` in `project-template/.flow/bin/`: exports `openStore(repoRoot, opts)`, which reads `store.kind` from `.flow/config.yml` (absent means `git`) and returns a store object. Any other value throws an error that names the value and says only `git` is available in this version. It never falls back to git.
- New `git-store.mjs`: the git implementation of the read operations from ADR-0012: `get(id)`, `list(filter)`, `ready()`, `history(id)`.
  - `source` option: `worktree` reads `.flow/tasks/` on disk (what `pick-task` does today); `origin` reads `origin/main` through git (what `readTasksFromOrigin` in `flow-state.mjs` does today).
  - `list(filter)` filters on `status`, `intent` and `owner`.
  - `ready()` applies the existing `pickTask` rules (accept checks, `touches` overlap against `in_progress` and `in_review`, priority order) and returns the ordered list, not just the first id. It does not look at `depends_on`: that field arrives in Phase 3.
  - `history(id)` returns the commits that touched the task file, newest first: `{ sha, author, date, subject }`. Richer event fields exist only in the database store.
  - A task is returned as the full parsed frontmatter plus `body`. Use the existing parsers in `flow-state.mjs` and `pick-task.mjs`; do not write a third. If they disagree on a field, `flow-state.mjs`'s `scalarValue` rules win, and the disagreement goes in a note.
- Canonical adapter `.flow/bin/task-store.mjs`: imports the template module and supplies canonical's store location only. It is not a copy and not a symlink (see CLAUDE.md, "`.flow/bin/` holds adapters").
- `project-template/.flow/config.yml`: document `store.kind: git | database` as a comment with the default. Do not set it.
- A contract test suite, `task-store.contract.test.mjs`, that takes a store factory and runs against it. In this task the factory builds a git store over a temp fixture repo. Phase 2 will run the same suite against the database store, so the suite must not mention git, files or commits.

Does not touch: any existing helper, any workflow, the protocol, the claim or any write operation, `flow-doctor`.

## Acceptance criteria

- [ ] Given a repo with no `store` key in `.flow/config.yml`, when `openStore` is called, then it returns a git store.
- [ ] Given `store.kind: database`, when `openStore` is called, then it throws an error naming `database` and does not return a store.
- [ ] Given a fixture store with tasks in several statuses, when `list({ status: "ready" })` runs, then only the `ready` tasks come back, each with its body.
- [ ] Given tasks where one is `in_progress` with `touches` overlapping a `ready` task, when `ready()` runs, then the overlapping task is absent and the rest are in priority order.
- [ ] Given a task file with two commits, when `history(id)` runs, then it returns two entries, newest first, each with sha, author, date and subject.
- [ ] Given the same fixture, when the contract suite runs with `source: worktree` and again with `source: origin`, then both pass.
- [ ] Given a `.flow/bin/` adapter run in canonical, when it lists tasks, then it reads canonical's own `.flow/tasks/`, not the template's fixture store.
- [ ] Given the task's changelog fragment `changes/flow-0242.md`, when the changelog check runs, then it states whether a caller must act (proved by the store-wide test `.flow/bin/changelog-fragments.test.mjs :: every claimed task that declares a changelog fragment has an entry stating its caller action`).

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
