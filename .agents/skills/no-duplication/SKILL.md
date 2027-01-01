---
name: no-duplication
description: Keep one home for every fact, with no hardcoded or magic values. Use when adding a number, string, color, URL, selector or block that may already exist in the repo, and when asked to remove duplication, extract constants or clean up magic values.
---

# No duplication, no magic values

A fact written in three places is three places to get wrong.

## Before you write: search

```bash
rg -n "the string, selector or URL"
rg -n "#[0-9a-fA-F]{6}"       # colors already named somewhere?
```

If a helper, constant or component already does it, use it. If two pieces of code differ only by a value, they are one function with a parameter.

## Where facts live

Follow the project's existing home for each kind; otherwise:

- **Limits, timeouts, sizes:** a named constant in the module that owns the rule, with its units (`30 * 60 * 1000`).
- **URLs, routes, event names, storage keys:** one exported constant each.
- **Colors and shared styles:** the theme or style module.
- **User-facing text:** the translation files, if the project has them.
- **Formatting of one thing** (a status, version or count): one function every screen uses.

## What is a magic value

A number, a string other code must match, a color or a regex whose meaning isn't obvious from the line. Fine inline: `0`, `1`, an array index, a one-off layout value, and data that belongs to one test.

## Don't over-abstract

- **Same fact:** extract at the second copy. **Same shape:** wait for the third.
- Name the result for the concept (`latestVersionText`), not the shape (`helper`, `common`).
- Blocks that look alike but change for different reasons stay separate.
- Delete the copies in the same change, and run the tests covering each place that held one.
