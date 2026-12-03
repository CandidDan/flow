---
id: "flow-0241"
title: "pick-task treats two file-name globs in one folder as separate when their names cannot match, so migration tasks stop blocking each other"
status: "in_review"
priority: 2
project: "flow"
owner: "claude-code-session_01NfrcU8ccicx61FNBt7f9RN"
created: "2026-12-03"
started: "2026-12-03T01:09:12Z"
branch: "flow/flow-0241-pick-task-file-name-globs"
pr: "https://github.com/CandidDan/flow/pull/326"
issue: ""
blocked_reason: ""
cancelled_reason: ""
accepted_by: "CandidDan"
accepted_at: "2026-12-03T00:37:00Z"
accepted_via: "chat"
blocked_by: []
serves: ["maintenance"]
intent: ""
touches:
  - "project-template/.flow/bin/pick-task.mjs"
  - "project-template/.flow/bin/pick-task.test.mjs"
  - "project-template/.flow/bin/flow-doctor.mjs"
  - "changes/flow-0241.md"
labels: [pick-task, concurrency, urgent]
model: "opus"
effort: "high"
model_reason: "Concurrency guard: a missed real overlap sends two workers into the same file, so the conservative cases need care"
asks: []
notes:
  - "2026-12-03 orchestrator: labelled urgent to pass the ready-queue cap (10 of 8), on Dan's choice at 01:08 UTC. Dan approved this in the TanPlan project (follow-up 1 of 3 to tanplan-0793, 'Yes, all three follow-ups', 00:37 UTC). In tanplan-platform every task with a migration lists `lib/db/migrations/*_<name>.sql`, and pick-task's prefix-only check reads all of those as overlapping, so migration tasks run one at a time."
---

## Why and where this came from

- **Asked by:** Dan, 3 Dec 2026.
- **Where it was agreed:** TanPlan project, thread "Split the API spec to unblock parallel work", follow-up 1 of 3 to tanplan-0793.
- **The problem:** `pick-task` decides whether a `ready` task clashes with an in-flight one using only the text before the first `*`. So `lib/db/migrations/*_service_kind.sql` and `lib/db/migrations/*_till_days_reopened.sql` both reduce to `lib/db/migrations/` and count as overlapping. Every task that adds a migration blocks every other one. flow-0180 already fixed the same rule in `flow-doctor`; `pick-task` kept its own older copy.
- **What this task does:** makes `pick-task` use `flow-doctor`'s precise `globsOverlap`, so a single `*` in the file name is compared on the text before and after it.

## Scope

- `pick-task.mjs` stops carrying its own overlap rule and uses `globsOverlap` exported by `flow-doctor.mjs` (which `pick-task` already imports from). One rule, one place.
- `touchesOverlap` in `pick-task` keeps its boolean return and its export.
- `staticPrefix` stays exported from `pick-task` with today's behaviour, since callers and tests import it.
- `**`, a wildcard in a folder segment, and any other glob character keep the conservative prefix rule.

- Fix in `flow-doctor.mjs`: a glob that starts with a wildcard (`**`, `*/x`) has an empty prefix, which today overlaps nothing. It must overlap every path.

**Does not:** change which statuses count as in flight, or the sort order.

## Acceptance criteria

- [ ] `lib/db/migrations/*_service_kind.sql` and `lib/db/migrations/*_till_days_reopened.sql` do **not** overlap in `pick-task`'s `globsOverlap`.
- [ ] `lib/db/migrations/*_service_kind.sql` **does** overlap `lib/db/migrations/0812_service_kind.sql`, and does **not** overlap `lib/db/migrations/0812_other.sql`.
- [ ] `lib/db/migrations/*.sql` **does** overlap `lib/db/migrations/*_service_kind.sql`.
- [ ] `lib/db/**` **does** overlap `lib/db/migrations/*_service_kind.sql`; `lib/*/migrations/x.sql` **does** overlap `lib/db/migrations/x.sql`; `lib/db` (a literal folder) **does** overlap `lib/db/migrations/*_x.sql`.
- [ ] A file-name glob does **not** overlap a file in a subfolder of its folder (`a/*_x.sql` vs `a/sub/1_x.sql`), matching touches-guard, where `*` stops at `/`.
- [ ] `**` and `*/x.sql` overlap `lib/db/migrations/*_x.sql` and `lib/db/x.sql` respectively.
- [ ] Existing pick-task overlap tests still pass unchanged.
- [ ] Given a `ready` task touching `lib/db/migrations/*_a.sql` and an `in_progress` task touching `lib/db/migrations/*_b.sql`, `pickTask` returns the ready task.
- [ ] `pick-task.mjs`'s `globsOverlap` is the same function as `flow-doctor.mjs`'s, so the two cannot drift again.

## Definition of done (inherited — do not edit)

Every criterion has a proving test (qa-verifier pass) · security-reviewer no high/critical ·
code-reviewer blocking items resolved · build + lint + test pass · coverage >= `coverage_min`
(a floor, not the gate) · PR open, task linked, criteria checklist ticked with the proving
test named.
