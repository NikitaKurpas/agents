---
name: principle-sequence-verifiable-units
description: "Splits multi-step work into small units that each end in a check, and orders commits and PRs so the sequence proves itself."
disable-model-invocation: true
---

# Sequence work into verifiable units

Order work as small units that each end in a state you can check, and do not advance until the current one is green.

In a sweep, migration, or run of similar edits, each unit is a bracket: known-good state, one change, run the check, proceed. Run the per-unit check even when a tool does the edits.

Deliver in the order that proves the work: the failing test first, then the fix. The subtraction before the reshape. The baseline before the treatment. Each commit lands on its own. A split by layer is not a sequence. Each commit is one behavior change that passes its own check.
