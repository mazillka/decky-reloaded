---
name: regression-guard
description: Check that a change reaches every place it must and breaks nothing before calling it done. Use before finishing, committing or opening a pull request, when fixing a bug, and when a CI run fails.
---

# Regression guard

A change is done when it holds everywhere users meet it, not when one screen looks right.

## 1. List every place it must reach

Search for callers and for other places showing the same fact, then tick off those that apply:

- every caller of a changed function, and every screen or theme that renders the same thing;
- settings, defaults, saved data and public formats (the `backward-compatibility` skill);
- every language (`localization`);
- empty, error, loading, offline and first-run states;
- docs, screenshots, and sibling projects that repeat the fact.

## 2. A bug gets a test that fails without the fix

See it fail on the old code, then pass on the new. A test that was never red proves nothing.

## 3. Run what CI runs

Read the workflow files and the project's agent instructions for the exact commands: formatting, lint, types, tests, build. Install dependencies from the lockfile first.

## When a check is red

- Read the failing step's log first, and reproduce it with the same command.
- Before calling a failure pre-existing, prove it on a clean checkout of the base (`git worktree add <scratch path> <base>`).
- Never get to green by skipping a test, loosening an assertion or silencing a rule.

## 4. Say what you did not check

End with what was skipped or unverified (a device, a browser, a language) and any risk. A passing type check is not a working screen.
