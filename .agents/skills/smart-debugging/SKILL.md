---
name: smart-debugging
description: "Use when diagnosing a reproducible defect, exception, regression, failing test, or unexpected behavior."
---

# Smart debugging

1. Capture the exact failure, expected behavior, environment, and smallest reproduction. Read the actual exception/stack and relevant recent diff before guessing.
2. Use targeted observations to identify the failing boundary: inputs, data state, function result, request, render, or external dependency. Do not dump credentials or private data.
3. Form one testable hypothesis. Test it with the cheapest discriminating check. Record the result; abandon disproven hypotheses instead of stacking changes.
4. Reproduce the failure with a regression test when feasible. Fix the cause at its owning boundary with the smallest change; avoid swallowing exceptions, retries without evidence, broad refactors, and disabling tests.
5. Re-run reproduction and relevant tests. If the fix failed, revert only your ineffective change and return to evidence. Do not repeatedly run an unchanged failing command.
6. Report root cause, fix, verification, and residual uncertainty. If access or reproduction is missing, request the exact information needed rather than inventing a cause.
