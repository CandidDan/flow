---
id: "flow-2-off-github-store"
title: "Flow 2.0 keeps its planning and task state somewhere other than GitHub, so the human reads and decides without opening GitHub"
status: "approved"
created: "2026-12-14"
source: "Dan, claude.ai chat, 14 Dec 2026 (NZDT), while reviewing the TanPlan working-process trial"
serves: ["G12"]
workstream: ""
supersedes: ""
approved_by: "CandidDan"
approved_at: "2026-12-14T01:05:54Z"
evidence: []
---

## Problem

> "I want flow to move away from GitHub as a store it causes more issues than it solves. Slows the
> process down, I don't read intents or tasks because of it"

> "I don't mind intents living in git for now I just don't want to go into GitHub to try and read
> it and merge the pr"

> "With the ultimate goal for F2 to move off GitHub as a store"

> "We should always be considering productisations and that second user so we go with database"

> "the artifacts for now are just for not test, nothing should be built around them, they are only
> to give visibiility at this early stage"

> "We don't have to use artifacts either, I just want quick throw away ways of testing different
> things whilst giving me the necessary visibility now"

— Dan, claude.ai chat, 14 Dec 2026.

## Cost of inaction

In Dan's words: it "slows the process down", and he doesn't read intents or tasks.

## Outcome

In Flow 2.0, Dan reads and approves intents and tasks without opening GitHub.

- [assumption] Workstreams move with them, and Dan ranks the work in the same place.
- [assumption] Code, branches, PRs and CI checks stay in GitHub.

## Constraints

- [assumption] Until Flow 2.0, intents stay in git, and the human approves them in conversation (flow-0249).
- [assumption] Only the human can approve: approval is an action taken under their identity, which
  the store accepts from no one else.
- [assumption] One store for planning at a time. No copy kept in git "as a record", because that
  copy is what drifts.
- [assumption] Every change is kept with who made it and when, so what was approved, and what
  changed after, can be audited.
- [assumption] Workers still detect a changed spec before hand-off (ADR-0013): the store gives each
  intent and task a version to compare.
- [assumption] The CI checks that read intents today (for example the staging-only flag check that
  finds a task's flag through its intent) read the new store before the git copy is removed, so no
  check passes by having nothing to read.
- Intents and tasks are no longer stored in GitHub.
- The store is a database, chosen with productisation and a second user in mind (Dan, 14 Dec 2026).
- Views made while testing (artifacts or anything else) are throwaway, for visibility only. Nothing
  is built on them, and none becomes the store (Dan, 14 Dec 2026).
- Flow 2.0 stays agent-agnostic, and is optimised for Claude on top (Dan, 14 Dec 2026: "F2 does
  remain agent agnostic maybe with the adendum of Claude optimised").
- [assumption] ADR-0012 already moves task state behind a storage contract; this extends the same move to
  intents and workstreams.

## Open questions

- Which database, and where is it hosted?
  [assumption] The one ADR-0012 chooses for task state, so there is one store.
- How does the store know an approval came from Dan and not an agent?
  [assumption] Approval is written only through a signed-in action under Dan's account; agents'
  credentials cannot write it.
- When is the git copy of intents removed?
  [assumption] Only after the CI checks that read intents read the database instead.
