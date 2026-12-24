---
name: focused-verification
description: "Use when choosing test scope after an incremental code change or investigating a noisy or expensive verification run."
---

# Focused verification

Use evidence-based test selection, not indiscriminate reruns.

1. Read the project's required checks. Inspect changed files and their direct consumers. Identify affected behavior, interfaces, data contracts, permissions and failure modes.
2. Run the narrowest existing test that would fail for the defect or verify the new acceptance criterion. Add a regression test when needed.
3. Run the affected module or feature checks next. Expand to integration or full-suite checks when shared interfaces, authorization, migrations, dependencies or release criteria require them, or the impact is uncertain.
4. Limit verbose output to failures and concise summaries; retain exit status and enough context to diagnose problems. Do not silence failing tests.
5. If a check fails, inspect actionable evidence and fix the underlying cause before repeating. Do not repeatedly run unchanged failing commands.
6. Complete mandatory checks regardless of cost. In the final report list commands, results and checks not run; never claim a passed full suite from a targeted run.

For a docs-only change, validate links, format or relevant documentation checks rather than running unrelated application suites unless project instructions require them.
