---
name: test-driven-design
description: Use when the task involves new behavior and the project has tests (or should get them) -- designs implementation through tests using red-green-refactor
---

# Test-Driven Design

Tests drive the design, not just verify it. Writing the test first forces you to think about the interface before the implementation.

## When to Use

- New behavior being added to a project with test infrastructure
- Introducing tests to a project that should have them
- The interface isn't obvious — writing the test clarifies what the code should look like from the caller's perspective

## When NOT to Use

- Configuration, infrastructure, glue code — TDD overhead rarely pays off. Use the code-writing skill instead.
- The project doesn't have tests and shouldn't (e.g. dotfiles, scripts). Use the code-writing skill instead.
- Adding tests to existing code after the fact — use the test-writing skill, not TDD.

## Cycle

1. **Red** — write a test that describes the desired behavior. It must fail for the right reason before production code exists. The test is a design decision: it defines the interface.
2. **Green** — write the minimum production code to make the test pass. No more.
3. **Refactor** — clean up without changing behavior. Run tests after each change.

Repeat for each behavior unit.

## Design Through Tests

The test-first constraint is a design tool:
- **Naming.** The test forces you to name the function/method/module before it exists.
- **Interface shape.** The test defines inputs, outputs, and error cases from the caller's perspective.
- **Scope.** If a test is hard to write, the unit is too large. Split it.

## Pragmatics

- **Strict for new features.** Test first, always.
- **Relaxed for configuration, infrastructure, and glue code.** Use judgment.
- **Don't test implementation details.** Tests describe behavior from the outside. Internal-aware tests break on refactors.

## Common Mistakes

- **Writing tests after the code.** That's verification, not design. Tests written after confirm the code; tests written before shape it.
- **Green without red.** If the test passes before you write production code, it doesn't test anything.
- **Over-specifying.** Test the contract, not the implementation. Asserting on exact error messages adds noise.
- **Skipping refactor.** Green code isn't done code. Refactor while tests are green.
