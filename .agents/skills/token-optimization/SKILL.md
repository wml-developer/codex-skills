---
name: token-optimization
description: "Use when a coding task needs bounded context, targeted edits, or reduced unnecessary token use; not to bypass required checks."
---

# Token optimization

Goal: deliver the smallest verified change, not the shortest possible reasoning.

1. Read applicable AGENTS.md and the task's acceptance criteria. Identify the likely entry point with file names, rg, git status, or git diff. Open relevant definitions and their callers, not the entire repository.
2. State a short plan for multi-step tasks. For trivial tasks, inspect, edit, verify.
3. Prefer narrow queries and test selections; cap noisy output and expand only around failures. Reuse already observed facts instead of re-reading unchanged files.
4. Keep changes local to the task. Reuse existing patterns and dependencies; avoid boilerplate, speculative refactors, parallel agents, and exhaustive tool exploration by default.
5. If a relevant skill is needed, load only that skill and any directly necessary reference. Do not load a whole skills catalog.
6. Run targeted verification first; broaden it when interfaces, security, migrations, or shared behavior change. Use $focused-verification only for nontrivial test-scope decisions. A budget is never permission to skip required checks.
7. Finish with changed behavior, files, verification (including failures or skipped checks), and any blocker. Do not restate the full specification.

For multi-session work, use $session-handoff at pause/resume boundaries instead of repeatedly summarizing the entire project.

When the request is ambiguous and the choice is expensive or difficult to reverse, ask one focused question before implementing.
