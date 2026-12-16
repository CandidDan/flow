---
id: "flow-0248"
title: "Intent-only pull requests get no security model review"
status: "blocked"
priority: 2
project: "flow"
owner: ""
created: "2026-12-10"
started: ""
branch: ""
pr: ""
issue: ""
intent: ""
serves: ["G9"]
blocked_reason: "Waits on flow-0223 (PR #317), which edits the same files; touches overlap would stop a claim anyway."
cancelled_reason: ""
blocked_by: ["flow-0223"]
accepted_by: "CandidDan"
accepted_at: "2026-12-16T03:58:07Z"
accepted_via: "chat"
touches:
  - "project-template/.flow/bin/flow-review.mjs"
  - "project-template/.flow/bin/flow-review.test.mjs"
  - ".flow/bin/intent-pr-kind.test.mjs"
  - "docs/flow-reusable-workflows.md"
  - "changes/flow-0248.md"
labels: [ci, cost, review]
model: "opus"
effort: "high"
model_reason: "Changes the review gate every adopting repo runs; a wrong classification would let code skip the security review."
asks: []
notes:
  - "2026-12-16: Dan accepted in chat ('Yes please and then get it built', relayed by the coordinator). Blocked on flow-0223 per task-writer step 9; flow-unblock releases it when flow-0223 is done."
  - "2026-12-10: Written from the Flow project thread 'Stop security review on intent-only PRs'. Dan chose to skip security on intent-only PRs, as a new task after PR #317 (flow-0223) merges, because both edit flow-review.mjs and intent-pr-kind.test.mjs. Do not claim until flow-0223 is done: touches-guard overlap will also block it."
---

## Why

Dan's rule (2026-11-13): changes to tasks, intents and research get minimal CI. An intent-only PR
already skips install, build, lint, test and coverage, and qa and code-review pass with a fixed
line and no model call (flow-0178). The security review is the one model call that still runs.

It runs for two reasons, both in `project-template/.flow/bin/flow-review.mjs`:

1. `securityDecision` returns `run: true` for any diff under `.flow/**` (`SECURITY_FLOOR_PATHS`),
   and `.flow/intents/*.md` is under `.flow/`.
2. Canonical sets no `review.security_paths`, so `securityDecision` runs the review on every PR.

flow-0178 criterion 4 ("security is unchanged") pinned this on purpose, and flow-0223 left it
unchanged. This task reverses criterion 4.

## What to build

When the plan classifies a PR as an intent-only PR (`classifyIntentPr(...).classified` is true, not
under bootstrap), `securityDecision` returns `run: false`. The reason names the rule: an
intent-only PR changes Markdown under `.flow/intents/` only, so no code or workflow is in the diff.

- The classification is the existing one, run from the base branch's copy of the helper. Do not
  add a second list of paths.
- It stays fail-closed: an empty diff, a `_`-prefixed file such as `_TEMPLATE.md`, a subdirectory,
  or any other path mixed in is not an intent PR and gets the security review as before.
- Under bootstrap the security review stays forced on.
- The skip is recorded in the plan summary (the existing "Security review — SKIPPED" section) and
  `reviewersLine` no longer says "unchanged by PR kind" for an intent PR.
- The `security` job still starts (it hosts the guide); no model step runs in it.

## Acceptance criteria

1. Given a diff of one `.flow/intents/<name>.md` file, `securityDecision` returns `run: false`, with
   a reason that says it is an intent-only PR.
2. Given that diff and a narrow `security_paths`, the result is the same (the floor does not pull it in).
3. Given an intent file plus any other path (a workflow, a task file, `_TEMPLATE.md`), `run` is `true`.
4. Given an empty diff, `run` is `true`.
5. Given bootstrap, `run` is `true` even for an intent-only diff.
6. For an intent-only PR, the plan output `security_run` is `false` and the plan summary shows
   "Security review — SKIPPED" with the reason.
7. The old test "an intent-only PR still triggers the security review" in
   `.flow/bin/intent-pr-kind.test.mjs` is replaced by the opposite assertion, with the reason
   for the change in a comment.

## Not in scope

- Release PRs and sync PRs keep their current security handling.
- No change to `_flow-review.yml`. If a workflow edit turns out to be needed, block and say why.
- No change to which paths count as an intent PR.
