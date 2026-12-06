---
id: "flow-0244"
title: "Move task state changes onto the task-store interface"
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
blocked_reason: "Waits on flow-0243, which this task builds on and shares files with."
cancelled_reason: ""
blocked_by: ["flow-0243"]
accepted_by: "CandidDan"
accepted_at: "2026-12-03T01:13:10Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/bin/task-store.mjs"
  - "project-template/.flow/bin/git-store.mjs"
  - "project-template/.flow/bin/task-store.contract.test.mjs"
  - "project-template/.flow/bin/apply-board-edits.mjs"
  - "project-template/.flow/bin/status-transition.mjs"
  - "project-template/.flow/bin/asks-comment.mjs"
  - "project-template/.flow/bin/flow-unblock.mjs"
  - "project-template/.flow/bin/flow-recover.mjs"
  - "project-template/.flow/bin/apply-board-edits.test.mjs"
  - "project-template/.flow/bin/status-transition.test.mjs"
  - "project-template/.flow/bin/flow-unblock.test.mjs"
  - "project-template/.flow/bin/flow-recover.test.mjs"
  - ".flow/bin/apply-board-edits.mjs"
  - ".flow/bin/status-transition.mjs"
  - ".flow/bin/flow-unblock.mjs"
  - ".flow/bin/flow-recover.mjs"
  - "changes/flow-0244.md"
labels: [task-store, phase-1]
notes:
  - "2026-12-03: Written from the Flow project thread 'Write Phase 1 tasks for task-state database'. Phase 1 of ADR-0012. Tasks 0242 to 0247 are a chain: each depends on the one before because they share the store files.",
  - "2026-12-03: Depends on flow-0243. On accept, if flow-0243 is not done, write this task blocked with blocked_by ["flow-0243"] instead of ready (task-writer step 9)."
  - "2026-12-06: Renumbered from 0241-0246 to 0242-0247 before landing, because flow-0241 was allocated on main in the meantime."
asks: []
---

## Why and where this came from

- **Asked by:** Dan, Flow project, 3 Dec 2026 ("ok let's start", after ADR-0012 merged on 29 Nov).
- **Where it was agreed:** thread "Plan moving Flow task state to a database", and `docs/adr/0012-task-state-in-a-database.md`, Rollout, Phase 1.
- **The problem:** Workflows change task state by patching frontmatter through `apply-board-edits.mjs`. To swap the store later, those changes have to be named operations on the interface. This task adds the write operations to the git store and makes the existing writers call them.

## Context

Phase 1 of ADR-0012 puts the existing git store behind a storage contract with no change in behaviour. The contract operations are `get`, `list`, `claim`, `transition`, `block`, `note`, `ask`, `create`, `ready`, `history`. A database store follows in Phase 2 and must pass the same contract tests. Nothing in this task may change what any repo observes: same files, same commits, same CLI output.

## Scope

- Add to the interface and the git store: `transition(id, to, by)`, `block(id, reason, blocked_by)`, `note(id, text)`, `ask(id, ask)`.
  - `transition` enforces who may call it: the protocol's current owners only (`flow-status` writes `in_review` and the return to `ready`; `flow-done` writes `done`; the orchestrator writes `cancelled`; the worker writes `blocked`). Callers pass `by`. An illegal move or wrong writer is refused with a message that names both.
  - The git store implements each as the same frontmatter patch `applyEdits` makes today, so the file bytes written are the same.
- `apply-board-edits.mjs` keeps its CLI and its edit-list input. Its engine now calls the store. The workflows that invoke it do not change.
- `status-transition.mjs`, `asks-comment.mjs`, `flow-unblock.mjs` and `flow-recover.mjs` build their edits through the store operations.
- A missing task stays a warning that no-ops, as `applyEdits` documents.
- The git store does not commit or push. The caller still does that, exactly as today.

Does not touch: claim, create (next tasks), workflow files, the protocol text.

## Acceptance criteria

- [ ] Given an edit list that the old `applyEdits` accepted, when run through the new code, then the task file bytes are identical to the old output.
- [ ] Given a `transition` to `done` called with `by` set to a worker, when run, then it is refused and the message names the `done` writer.
- [ ] Given a legal `block` with `blocked_by` entries, when run, then `blocked_reason`, `blocked_by` and status are all written.
- [ ] Given `note` and `ask` calls, when run, then the entry is appended and a malformed ask (a `decision` with no `Recommend:`) is refused.
- [ ] Given an id with no task file, when any write operation runs, then it no-ops with a warning and exits 0.
- [ ] Given the contract suite, when run against the git store, then the new write cases pass and mention no git concepts.
- [ ] Given the task's changelog fragment `changes/flow-0244.md`, when the changelog check runs, then it states whether a caller must act (proved by the store-wide test `.flow/bin/changelog-fragments.test.mjs :: every claimed task that declares a changelog fragment has an entry stating its caller action`).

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
