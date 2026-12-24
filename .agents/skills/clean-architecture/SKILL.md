---
name: clean-architecture
description: "Use when choosing architecture, designing a new module, or refactoring coupling; especially small apps at risk of overengineering."
---

# Pragmatic architecture

Choose the simplest architecture that serves the accepted requirements. Do not add layers merely to imitate a pattern.

- Start by locating the existing boundary and project conventions. Preserve the approved stack and public contracts.
- Separate business rules from I/O only when the separation helps testing, prevents duplication, or isolates meaningful change.
- Use existing framework features before adding repositories, abstractions, libraries, message brokers, or services.
- Add an abstraction after identifying concrete duplication or a real boundary; keep the interface small and name it for its purpose.
- Prefer one deployable application and modular code until a measured or explicit requirement justifies distributed infrastructure.
- Treat database integrity, authorization, and transaction boundaries as essential, not optional complexity.
- For a design choice with material cost, show the simple option, the reason it meets requirements, and the condition that would warrant a more complex option.

Deliver the smallest coherent module plus focused tests. Record significant trade-offs without introducing speculative work.
