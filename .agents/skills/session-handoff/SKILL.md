---
name: session-handoff
description: "Use when ending or resuming a multi-session coding task, compacting project context, or continuing an interrupted sprint."
---

# Session handoff

Preserve useful project state without replaying the full conversation.

## Pause

Update the project's existing task-control or handoff document if authorized. Otherwise return a compact handoff in the response. Do not create parallel plans or a new document for every session.

Record only:
- Task ID, objective, accepted scope and relevant decision constraints.
- Branch and last verified commit (or uncommitted state).
- Completed work and changed paths.
- Executed checks and actual results, including failures.
- Remaining acceptance criteria, blocker, and exact next step.
- Pointers to authoritative specs and tests rather than copying their contents.

Do not record credentials, private data, raw tool logs, or speculative claims.

## Resume

Read the latest handoff, relevant AGENTS.md and task specification. Check git status and relevant diff against the recorded state. Resolve stale or conflicting information from current code and approved requirements. Inspect only files needed for the remaining work. Resume from the next unfinished criterion; do not reimplement completed work or rerun unchanged successful checks without a reason. Reverify affected checks before claiming completion.
