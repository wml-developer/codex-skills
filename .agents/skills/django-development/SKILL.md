---
name: django-development
description: "Use when implementing or changing Django models, views, forms, templates, querysets, permissions, migrations, or tests."
---

# Django development

1. Inspect installed Django version, existing app boundaries, settings, URL patterns, templates, tests and project instructions. Use existing conventions and dependencies.
2. Put data invariants in database constraints/models where practical; use forms or serializers for input validation, and views for request orchestration. Place genuinely reusable business rules in a focused function/service.
3. Use ORM queries with intentional filtering and ownership scope; mitigate N+1 only where relevant using select_related or prefetch_related. Do not silently change business rules.
4. Protect write operations with authorization, CSRF as applicable, explicit allowed fields, and atomic transactions for multi-step writes. Keep secrets out of logs/templates. Never assume hiding a button enforces permission.
5. For schema changes, generate and inspect migrations; consider existing records, reversibility, defaults and locking. Do not run migrations against production without authorization.
6. Reuse existing Bootstrap/Django templates if present. Prefer server-rendered flows and progressive enhancement before adding a frontend framework.
7. Test positive, invalid, and unauthorized requests plus domain invariants. Run the project's targeted test command and Django checks when available; inspect migration drift when models changed.
