---
name: principle-boundary-discipline
description: "Concentrates validation and error handling at system boundaries, trusts internal types, and keeps business logic pure."
disable-model-invocation: true
---

# Boundary Discipline

Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network). Inside, trust the types: no re-validation and no redundant nil checks. Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies. The shell that calls them is thin.

Keep construction, wiring, persistence, and vendor APIs out of business logic too. Wrap a vendor API only where it would leak. An adapter that only forwards calls is a one-caller wrapper. Isolate security mechanisms, and keep permission rules with the behavior they protect. When you translate an error, keep its cause.

Before you change the order or timing of calls into a framework (lifecycle steps, delivery, acknowledgment), read its documented contract and cite it. Your memory of an API is a proxy.

Two tests. Is this data crossing a boundary right now? If not, the validation is redundant. Can this be a pure function the shell just calls? If yes, extract it.
