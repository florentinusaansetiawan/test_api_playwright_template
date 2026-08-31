---
name: minimize-code
description: 'Safely minimize code by removing duplication, unnecessary abstractions, and avoidable complexity while preserving behavior, readability, public APIs, and test coverage. Use when asked to shorten, simplify, clean up, refactor, or reduce code in Python, Playwright tests, or related project files.'
argument-hint: 'Describe the file, symbol, or behavior to simplify'
user-invocable: true
disable-model-invocation: false
---

# Minimize Code

## Goal

Reduce code volume and cognitive complexity without changing the observable behavior. Prefer a smaller, clearer implementation over clever compression or formatting-only changes.

## Procedure

1. Identify the narrowest concrete anchor: the named file, symbol, failing behavior, test, or repeated block.
2. Read the local implementation, its nearest call sites, and one relevant test. Do not map unrelated parts of the repository.
3. State a falsifiable hypothesis about what can be removed or consolidated, and name the cheapest check that could disprove it.
4. Establish the current behavior with the narrowest available check before editing. Prefer a focused `pytest` test, then a targeted type, syntax, or lint check if no test exists.
5. Look for high-value reductions in this order:
   - duplicated setup, assertions, literals, or helper logic;
   - branches that can use existing project helpers or data structures;
   - temporary variables whose names do not add meaning;
   - wrappers that only forward arguments or return values;
   - repeated test cases that can use the repository's data-driven pattern.
6. Make the smallest coherent edit. Preserve public names, fixtures, configuration behavior, error handling, logging, and test intent unless the request explicitly permits a breaking change.
7. Validate immediately with the same focused check used as the baseline. If it fails, repair only the touched slice and rerun it.
8. Run a broader relevant test command when the change affects shared helpers, fixtures, API contracts, or multiple test modules.
9. Review the diff for accidental formatting churn, reduced readability, hidden behavior changes, and unused imports. Keep the change only if it is genuinely simpler to maintain.

## Decision Rules

- If shortening code makes control flow or intent harder to understand, keep the clearer version.
- If a helper is used once and adds no domain meaning, inline it; retain it when it isolates setup, policy, or a meaningful concept.
- If two implementations are equivalent but one changes a public API, choose the compatible one.
- If no focused validation exists, add the smallest targeted test before refactoring when practical; otherwise run syntax/import validation and clearly report the residual risk.
- Do not minify source, remove meaningful whitespace, suppress warnings, delete tests, or hide failures merely to reduce line count.
- Do not change unrelated files or fix unrelated defects discovered during the work.

## Completion Criteria

The task is complete only when:

- the requested slice is smaller or materially less complex;
- behavior and public interfaces are preserved, or intentional changes are explicitly stated;
- the focused validation passes;
- relevant broader validation passes when needed; and
- the final diff contains no unrelated churn.

## Example Prompts

- `Minimize the duplicated setup in test_case/booking/test_create_booking.py.`
- `Simplify this helper without changing its public API.`
- `Reduce repetition in the Playwright tests and run the focused tests.`
