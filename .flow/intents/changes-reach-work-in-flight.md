---
id: "changes-reach-work-in-flight"
title: "A change I make in any chat reaches every piece of work it affects, and a new orchestrator session picks up exactly where the last one stopped"
status: "approved"
created: "2026-12-07"
source: "Dan, claude.ai chat, 2026-12-07"
serves: ["G6", "G10", "G12"]
workstream: ""
supersedes: ""
approved_by: "CandidDan"
approved_at: "2026-12-06T22:19:17Z"
evidence: []
---

## Problem

> "Since switching to working with Projects instead of direct claude code sessions I've noticed in
> drop in the accuracy and efficiency of what is being built."

> "I think it is because of all the different threads, I message a requirement, change etc in a
> thread which doesn't then span across all threads or back to the orchestrator. I feel like we
> need a better way of working. Like we have a workstream with a set of tasks to be completed, the
> orchestrator instigates a controller/manager and the manager looks after bringing the workers to
> completion and if I have a change then I let the manager know?"

> "even if we did this is in separate cc sessions the same problem exists doesn't it"

> "I'm assuming we will need multiple manager sessions per stream to ensure a clean accurate
> build, how do new manager sessions pick up exactly where things left off with context"

— Dan, claude.ai chat, 2026-12-07.

## Cost of inaction

In Dan's words, the "drop in the accuracy and efficiency of what is being built" continues.

Evidence (not Dan's words):

- [assumption] A worker builds against the task, intent and workstream it read at claim. Nothing
  tells it when one of them changes before it hands off, so it can open a PR that meets a spec
  that no longer stands, and the gate turns green on it.
- [assumption] The protocol says the orchestrator's handoff is the tasks it wrote. Nothing records
  what an orchestrator was in the middle of (a change not yet written down, a task it meant to
  re-scope), so that is lost when its session ends.

## Outcome

When Dan changes a requirement in any chat, every task it affects picks up the change before its PR
reaches him.

[assumption] Where a task cannot simply pick up the change, it stops and asks instead. Dan never
finds out at merge time that a PR was built to an old requirement.

A fresh orchestrator session on a workstream takes the same next action the previous session
would have taken, without Dan re-explaining anything.

## Constraints

[assumption] `serves` (G6, G10, G12) was chosen by the writer, not Dan.

- Flow stays agent-agnostic (VISION.md). Nothing here may depend on one vendor's chat product,
  including claude.ai Projects.
- The happy path stays at two touchpoints: approve the intent, approve the merge (G12). Catching a
  stale spec may add a `blocked` task, as any real decision does, but not a new routine step for
  Dan.
- Approved intents are never revised (ADR-0007). A changed requirement is a new intent that
  supersedes the old one, or a change to a workstream file.
- Task state is moving behind the storage contract (ADR-0012). Anything new that a session writes
  often must fit that contract, not add commits to `main`.
- [assumption] New checks follow ADR-0007's teeth budget: a warning unless it is a plain fact that
  cannot fail a repo that was passing.

## Open questions

- Where does an orchestrator's working state live between sessions: on the workstream, or as its
  own record in the task store?
  [assumption] In the task store, as one record per workstream that an orchestrator claims the way
  a worker claims a task, so the claim also stops two orchestrators running at once.
- Should a worker whose spec changed under it stop and ask, or re-plan and carry on?
  [assumption] Re-plan and carry on when the change only adds to or narrows its acceptance
  criteria; block with a `decision` ask when it contradicts work already done.
- How does a chat that is not an orchestrator session (a claude.ai Project thread, a ChatGPT
  thread) get the rule that a decision only counts once it is in the repo?
  [assumption] A short pointer in that product's own instructions, not a copy of the rule.
