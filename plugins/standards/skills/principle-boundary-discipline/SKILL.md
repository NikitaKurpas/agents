---
name: principle-boundary-discipline
description: "Concentrates validation and error handling at system boundaries, trusts internal types, and keeps business logic pure."
disable-model-invocation: true
---

# Boundary Discipline

Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network). Inside, trust the types: no re-validation and no redundant nil checks. Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies. The shell that calls them is thin.

- **Read the platform's contract.** Before changing the order or timing of calls into a framework, such as lifecycle steps, delivery, or acknowledgment, read its documented contract and cite it when you offer options. Your memory of an API is a proxy for it.
- When translating an error, keep the original cause.
- Keep construction, dependency wiring, persistence, and vendor APIs out of business logic. Wrap a vendor API only where it would leak; an adapter that only forwards calls is a one-caller wrapper.
- Isolate security mechanisms; keep permission rules with the behavior they protect.

Two tests. Is this data crossing a boundary right now? If not, the validation is redundant. Can this be a pure function the shell just calls? If yes, extract it.
