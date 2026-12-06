---
id: "flow-0247"
title: "Rewrite the protocol as a storage contract with the git store as its first implementation"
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
blocked_reason: "Waits on flow-0246, which this task builds on and shares files with."
cancelled_reason: ""
blocked_by: ["flow-0246"]
accepted_by: "CandidDan"
accepted_at: "2026-12-03T01:13:10Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/PROTOCOL.md"
  - "project-template/CLAUDE.md"
  - "project-template/.claude/skills/task-writer/SKILL.md"
  - "docs/adr/0012-task-state-in-a-database.md"
  - "README.md"
  - ".flow/bin/protocol-contract.test.mjs"
  - "changes/flow-0247.md"
labels: [task-store, phase-1]
model: "opus"
effort: "high"
model_reason: "Rewrites the text every worker and reviewer in every repo reads; unclear wording changes behaviour fleet-wide."
notes:
  - "2026-12-03: Written from the Flow project thread 'Write Phase 1 tasks for task-state database'. Phase 1 of ADR-0012. Tasks 0242 to 0247 are a chain: each depends on the one before because they share the store files.",
  - "2026-12-03: Depends on flow-0246. On accept, if flow-0246 is not done, write this task blocked with blocked_by ["flow-0246"] instead of ready (task-writer step 9)."
  - "2026-12-06: Renumbered from 0241-0246 to 0242-0247 before landing, because flow-0241 was allocated on main in the meantime."
asks: []
---

## Why and where this came from

- **Asked by:** Dan, Flow project, 3 Dec 2026 ("ok let's start", after ADR-0012 merged on 29 Nov).
- **Where it was agreed:** thread "Plan moving Flow task state to a database", and `docs/adr/0012-task-state-in-a-database.md`, Rollout, Phase 1.
- **The problem:** ADR-0012 says each protocol step that edits a task should name the operation, not the file. With the helpers behind the interface, the protocol can say that without lying about what runs. Git-only rules move under a git-store section so they stop reading as universal.

## Context

Phase 1 of ADR-0012 puts the existing git store behind a storage contract with no change in behaviour. The contract operations are `get`, `list`, `claim`, `transition`, `block`, `note`, `ask`, `create`, `ready`, `history`. A database store follows in Phase 2 and must pass the same contract tests. Nothing in this task may change what any repo observes: same files, same commits, same CLI output.

## Scope

- `PROTOCOL.md`: add a section that lists the eight contract operations from ADR-0012 and what each means. Rewrite the loop's pick and claim steps, the status lifecycle, and the hand-off writes to name operations (`ready`, `claim`, `block`, `note`, `ask`), each with its helper command for the git store.
- Move the rules that exist only because state is files on `main` into a clearly labelled **git store** section: the `main`-only store, the store-guard, "a branch never edits `.flow/tasks/`", first-push-wins wording, and the deploy-skip note. Their meaning and enforcement do not change.
- Keep everything else as written: the gate, the accept step, `touches` enforcement, the model rule, session hygiene, hard rules.
- State `store.kind` and that a repo on a store its tooling cannot reach must fail, not read an empty store.
- `CLAUDE.md` template and the task-writer skill: change only wording that names the file store as the only store.
- ADR-0012: set Status to Accepted with the merge date only if it is still Proposed.

Does not touch: any helper, any workflow, canonical's own `CLAUDE.md`.

## Acceptance criteria

- [ ] Given the rewritten protocol, when a test extracts every `node .flow/bin/<file>` command it names, then each file exists in `project-template/.flow/bin/`.
- [ ] Given the protocol, when searched for the eight ADR-0012 operation names, then each is defined once in the contract section.
- [ ] Given the protocol, when searched for the git-only rules (store-guard, branch never edits tasks), then each appears under the git store section and not in the universal sections.
- [ ] Given the protocol, when the loop's claim step is read, then it names `claim-task.mjs`, not a list of raw git commands.
- [ ] Given the adopter size ceiling, when `check-claude-md.mjs` runs on the template, then the resolved import set is still under the template's `claude_md_max`.
- [ ] Given the task's changelog fragment `changes/flow-0247.md`, when the changelog check runs, then it states whether a caller must act (proved by the store-wide test `.flow/bin/changelog-fragments.test.mjs :: every claimed task that declares a changelog fragment has an entry stating its caller action`).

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
