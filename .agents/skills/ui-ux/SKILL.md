---
name: ui-ux
description: "Use when designing or improving user flows, forms, navigation, accessibility, responsive behavior, and interaction feedback."
---

# UI and UX

Start with the actual user goal, primary action, and validation/business constraints. Map the shortest safe flow.

- Use familiar labels in the product language, explicit buttons for actions, and a visible current location. Avoid redundant instructions.
- Make status and errors understandable; pair errors with a corrective action. Preserve entered values on validation failure.
- Use semantic HTML, explicit labels, keyboard navigation, visible focus, and accessible names. Never communicate status solely through color. Aim for WCAG AA contrast and sensible touch targets.
- Make destructive actions explicit; require confirmation when the consequence warrants it. Provide feedback after save and prevent duplicate submission when appropriate.
- Present dense data with useful grouping, aligned values, correct units, and consistent sorting. Keep primary actions reachable on small screens.
- Cover empty, loading, disabled, error, success, permissions, long content, and small-screen states as applicable.
- Walk through one successful path and one failure path using actual interactions if available. Check keyboard and responsive layout. Report anything not exercised.

Avoid adding features that do not advance the user's task.
