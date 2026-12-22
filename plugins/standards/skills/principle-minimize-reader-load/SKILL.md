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
- Name what a thing is of: `readEntitlements`, not `read`. A wrapper around a platform API keeps the platform's name.
- Use one term per concept, in the domain's words. Rename a name that hides intent or needs a comment.
- Separate queries from mutations, split boolean mode flags into separate operations, and keep parameters few.
- Comment only what code can't say: rationale, constraints, warnings, external contracts. A comment that explains control flow means the structure is wrong.
- If a line needs a defense for why it isn't redundant, change the shape until nobody asks.
- A file near 500 lines is a prompt to check cohesion, not a rule to split it.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.
