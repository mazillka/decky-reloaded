---
name: safe-edits
description: Avoid common editing and git accidents - CRLF line endings, JSON with silently duplicated keys, badly merged conflicts, work on the wrong branch, and pushes to someone else's fork. Use before bulk-editing files with a script, resolving a merge conflict, stashing or pushing.
---

# Safe edits

## Scripted edits

- On Windows a working copy is often CRLF while the search string in a script is LF, so a replace silently finds nothing. Note the file's line endings, edit as LF, write back in the original style. In Python, open with `newline=""`.
- Read and write with an explicit encoding (UTF-8), and don't add a BOM.
- Assert that each replacement matched the expected number of times.
- Afterwards, `git diff --stat` should show only the lines you meant. A whole-file diff means the line endings changed.

## JSON and data files

Most parsers accept a repeated key and keep the last one, so a mangled merge can parse and still be wrong. Check for duplicates (Python: `json.loads(text, object_pairs_hook=...)`) and that the entry count is what you expect.

## Merge conflicts

- Conflict hunks can split an entry in half. Don't concatenate both sides of a data file: take one side whole and re-add your entry.
- Regenerate lockfiles and build output with their tool instead of merging them by hand.
- Search for leftover `<<<<<<<` markers, then run the checks.

## Branches and pushes

- `git branch --show-current` before editing and before committing.
- `git stash pop` can conflict after a branch switch. Read `git status`, and drop the stash only once everything is back.
- Never push to a URL typed from memory. A contributor's fork is theirs: push there only with the user's OK.
- Never merge, tag, force-push or edit a release without the user's OK for that action.
