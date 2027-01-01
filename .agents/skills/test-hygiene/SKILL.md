---
name: test-hygiene
description: Make sure tests can fail, and find and remove fake or duplicate ones without losing real coverage. Use when adding or reviewing tests, when asked to clean up, trim, audit or "cover everything with tests", when a suite is slow or noisy, or before trusting a green run.
---

# Test hygiene

A test is worth keeping only if it fails when the behaviour breaks.

## Fake tests: rewrite or remove

- **No real assertion:** `assertTrue(true)`, comparing a value with itself, or only calling the code.
- **Tests the mock:** asserts a stub's own return value, or mocks the thing under test.
- **Tests a copy:** a helper in the test file re-implements the production logic.
- **Copies the source:** reads a file and checks its text when the behaviour could be run. Fine only when the text is the product.
- **Restates a constant.**
- **Skipped or empty:** `skip` with no reason, a loop over an empty list.

Call the real code and fake only its boundary (network, clock, platform). If a class can't be constructed in a test, extract the pure logic and test that.

## Duplicates: merge

- Same setup and assertion under two names.
- A narrow test covered by a broader one, unless its failure is much clearer.
- One check repeated per locale, page or item where a table-driven test does it.
- An end-to-end test of logic a unit test already proves.

## Procedure

1. Record the baseline: how many tests pass, fail and are skipped.
2. For each suspect, **break the code on purpose** and run that test. Still green means fake. Restore the code.
3. Before deleting, check why it exists (`git log -S"<test name>" --oneline`). A test added with a bug fix guards that bug: improve it, don't drop it.
4. Replace first, then delete. Never leave real behaviour uncovered.
5. Run the full suite and compare with the baseline.

## New tests

Cover behaviour and edges (boundaries, empty input, errors, cancellation), not lines. Name each test as a sentence stating the behaviour.

## Report

What was removed and why, what still covers that behaviour, before and after counts, and what you could not cover.
