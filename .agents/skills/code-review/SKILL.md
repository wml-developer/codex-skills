---
name: code-review
description: "Use when reviewing a diff or pull request for correctness, regressions, security, performance, and meaningful test coverage."
---

# Code review

Inspect the diff and relevant surrounding code; use project requirements and actual execution paths as evidence. Do not modify files in a review-only task.

Prioritize:
1. Incorrect behavior, broken invariants, data loss, security/authorization, secrets, unsafe migrations.
2. Regressions, error paths, transaction consistency, API contract and accessibility issues.
3. Performance with a plausible workload and meaningful test gaps.

Validate suspected defects against callers, tests, and framework behavior; separate verified findings from questions. Avoid preferences, invented edge cases, and nitpicks unrelated to risk.

For each actionable finding give severity, file:line, triggering scenario, impact, and a concise fix direction. Order by severity. If none, state that explicitly, then list test/verification limits. Do not claim tests passed unless executed or independently verified.
