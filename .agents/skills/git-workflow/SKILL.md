---
name: git-workflow
description: "Use when creating branches, staging changes, committing, or preparing a pull request in Git."
---

# Git workflow

- Inspect git status, current branch, applicable project instructions, and relevant diff. Preserve unrelated local changes and commits.
- Create or switch branches only as needed and authorized; use a descriptive branch name consistent with the project.
- Stage explicitly scoped files. Review staged diff, secrets, generated artifacts and migration changes. Never stage .env, tokens, credentials, private data or unrelated changes.
- Run relevant checks before committing; report failed or unavailable checks.
- Write a concise imperative commit message describing the behavior. Avoid combining unrelated tasks.
- Do not push, open a PR, rewrite history, force push, delete branches, or deploy without authorization for that operation.
- PR summaries: purpose, changes, test results, migration/rollback notes when relevant. Be clear about what was not tested.
