# Removing tests

Use when you check a test for junk patterns or before you delete one.

## Junk patterns

- Runs code and checks no result.
- Compares a value with itself, or with a copy made the same way.
- Copies a file list, manifest, or export list into the expected result instead of checking an independent requirement.
- Matches exact source text, imports, or strings that can change without changing behavior.
- Checks private helpers or exact calls that a public-interface test already covers.
- Repeats a scenario without covering a different failure.
- Keeps unused production code, or exposes internals, only for the test.
- Computes the expected value with the function under test.
- Mocks the result that the real code should produce.
- Uses one mock for different APIs and hides how they differ.
- Feeds data that skips the decision, state change, or ordering the test claims to check.
- Checks a store the code under test never writes.
- Checks a setting or flag without exercising the behavior it promises.
- Passes a failure case because an unrelated check rejects the input first.
- Has a name that claims more than its inputs and assertions show.

Never add a test that matches a pattern unless it also protects a requirement under [Tests worth keeping](#tests-worth-keeping). A pattern alone doesn't prove an existing test is unnecessary. Investigate first.

## Tests worth keeping

Keep a test that protects a real requirement on its own: a public API, a protocol, stored data, a migration, security, platform behavior, packaging, or architecture.

- A call-order check, when the order changes what users observe.
- A regression test that catches a realistic bug.
- A source check, when the structure is itself a requirement and the check survives unrelated renames.
- An exact text or byte comparison, when that output is the contract.
- A test that failed before your change. Investigate it as a possible product bug. Don't delete it to make the suite pass.

A slow or static test can still be worth keeping. Sensitivity to refactoring is a reason to inspect a test, not to remove it.

## Before you remove a test

Read the repository's instructions, the whole test, the code it exercises, and the tests that overlap it. Trace enough callers and dependencies to understand the behavior. Check its history and how CI runs it. When it relies on a dependency's behavior, read that dependency's code or docs.

Before you remove it, record in the review or change description:

- The test's name and location.
- The failures it can detect.
- The production callers of the code it covers.
- The remaining test that covers the same risk, or why the risk is gone.
- Why the test and its support code were added.
- The support code that becomes unused.
- The removal risk and the checks that verify the change.

Keep a test when the evidence is uncertain, and report what is missing. Work in small groups of related changes. Remove unused test support only after you check its callers. Move a useful assertion into the test that owns that behavior. Judge success by confidence and maintainability, not by deleted tests or lines.
