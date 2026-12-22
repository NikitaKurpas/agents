---
name: principle-type-system-discipline
description: "Designs types that make illegal states unrepresentable, brand primitives, and parse external data at boundaries."
disable-model-invocation: true
---

# Type System Discipline

Make the compiler reject impossible states, mismatched primitives, and unhandled variants.

- **Brand semantic primitives.** If two arguments share a primitive type but mean different things, give each its own type. Validate once at creation.
- **One value for alternatives.** Model exclusive states as one enum or union, not flags or nested optionals. Encode required order and valid inputs in the signature.
- **Make errors branchable.** Return errors callers can branch on. Use the language's optional or result type, not sentinel values.
- **External data is untyped until parsed.** JSON, RPC payloads, CLI args, config, environment variables, and database rows go through a parse function at the boundary that returns the typed model.
- **Derive types from authoritative schemas.** When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

For TypeScript syntax, see the **typescript-best-practices** skill.
