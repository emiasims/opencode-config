---
name: writing-tests
description: Use when writing tests for existing or new code -- test suites, test cases, test infrastructure, characterization tests
---

# Writing Tests

Writing tests for code. Covers adding tests to untested code, expanding test coverage, and bootstrapping test infrastructure.

## Before Writing

- Read the code under test. Understand what it does, its inputs/outputs, its edge cases.
- Check for existing test infrastructure: test files, config (`jest.config.*`, `pytest.ini`, `vitest.config.*`, etc.), CI config.
- If no test infrastructure exists and the project should have tests, bootstrap it first (runner config, directory structure, first test file).

## What to Test

- **Behavior, not implementation.** Tests describe what the code does from the outside. Tests that know internal structure break on refactors.
- **Contracts and boundaries.** Function signatures, API endpoints, module interfaces — the public surface.
- **Edge cases.** Empty inputs, boundary values, error paths, concurrent access if applicable.
- **Error handling.** What happens when things go wrong? Are errors caught, propagated, surfaced correctly?

## What NOT to Test

- **Glue code and configuration.** TDD overhead rarely pays off. Use judgment.
- **Implementation details.** Don't test private methods or internal state unless there's no other way to verify behavior.
- **Things the type system already verifies.** Don't write runtime assertions for compile-time guarantees.

## Structure

- One test file per module/component under test. Mirror the source directory structure.
- Group related assertions in a single test when they verify the same behavior.
- Test names should describe the behavior, not the method: "returns empty array when no items match" not "test filter method".

## Characterization Tests

When adding tests to untested existing code:
- Write tests that capture *current* behavior, even if that behavior has bugs.
- Mark known-buggy behavior with a comment so it's not mistaken for intended behavior.
- These tests protect against regressions during refactoring.

## Common Mistakes

- **Testing too much at once.** Each test should verify one behavior. If a test has multiple unrelated assertions, split it.
- **Brittle assertions.** Asserting on exact error messages, timestamps, or random values. Assert on structure and semantics.
- **No negative tests.** Only testing the happy path misses half the behavior.
- **Copying test boilerplate.** If setup is repeated across tests, extract it. But keep the assertion in the test body — hidden assertions in helpers obscure what's being tested.
