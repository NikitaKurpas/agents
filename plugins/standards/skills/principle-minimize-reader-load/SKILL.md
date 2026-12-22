---
name: principle-minimize-reader-load
description: "Cuts the layers and hidden state a reader must trace, collapsing one-caller wrappers and shrinking mutable scope."
disable-model-invocation: true
---

# Minimize Reader Load

Reader load is the work a reader must do to understand code. It has two independent axes: layers to trace between the question and the answer, and hidden or mutable state to hold in their head. Guard both.

- Collapse layers that only forward: wrappers with one caller, adapters with no second implementation, pass-through methods. Inline them.
- Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals. Derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.
- **Name what a thing is of.** A name answers "of what?" without a trip to the definition: `readEntitlements`, not `read`; `hasResolvedPlan`, not `hasResolved`. A wrapper around a platform API reuses the platform's name for the same concept.
- **Let names carry meaning.** One term per concept, domain words for domain concepts. Rename when a name hides intent or needs a comment to explain it.
- **Make mutation visible.** Separate queries from mutations, split boolean mode switches into separate operations, and keep parameters few.
- **Comment what code can't say:** rationale, constraints, warnings, external contracts. If a comment explains control flow, fix the structure instead.
- **Restructure code you have to defend.** If a line needs an argument for why it is not redundant, the next reader will doubt it too. Change the shape until the question does not come up.
- Treat a file near 500 lines as a prompt to check cohesion, not a required split.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.
