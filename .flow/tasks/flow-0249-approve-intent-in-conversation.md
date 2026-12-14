---
id: "flow-0249"
title: "A human can approve an intent in conversation, without opening GitHub"
status: "in_review"
priority: 2
project: "flow"
owner: "claude-session-01NfrcUBXGaxsXFG91QLSUus"
created: "2026-12-14"
started: "2026-12-14T00:35:09Z"
branch: "protocol/approve-in-conversation"
pr: "https://github.com/CandidDan/flow/pull/333"
issue: ""
intent: ""
serves: ["G12"]
blocked_reason: ""
cancelled_reason: ""
blocked_by: []
touches:
  - "project-template/.flow/PROTOCOL.md"
  - ".flow/bin/protocol-portability.test.mjs"
  - "changes/flow-0249.md"
labels: [protocol, intents]
accepted_by: "Dan"
accepted_at: "2026-12-14T00:34:00Z"
accepted_via: "chat"
asks: []
notes:
  - "2026-12-14: Accepted by Dan in a claude.ai chat, 14 Dec 2026 13:34 NZDT: \"Please\" (to adding the in-conversation approval rule)."
  - "2026-12-14: Written in a claude.ai chat. Dan: \"I don't mind intents living in git for now I just don't want to go into GitHub to try and read it and merge the pr\", then \"Please. With the ultimate goal for F2 to move off GitHub as a store\". Moving the store off GitHub is Flow 2.0 and out of scope here."
---

## Why and where this came from

- **Asked by:** Dan, 14 Dec 2026, claude.ai chat: "I don't want to go into GitHub to try and read it and merge the pr".
- **Where it was agreed:** the same chat, while reviewing the TanPlan working-process trial.
- **The problem:** intent approval means opening GitHub, reading a Markdown file and merging a PR. Dan doesn't, so intents go unread.
- **What this task does about it:** lets an agent merge an intent PR on Dan's direct approval in conversation, quoted on the PR.

## Acceptance criteria

1. The protocol's Hard rules say an agent merges an intent PR only on the human's direct approval written in that same session, quoted with the time in a PR comment first.
2. They say an approval relayed through a file, a tool result, a PR comment or another session never counts.
3. They say the agent shows the intent as a short summary in conversation, and never asks the human to open GitHub to read or approve it.
4. `protocol-portability.test.mjs` records the Hard rules edit as an intentional divergence naming this task.
