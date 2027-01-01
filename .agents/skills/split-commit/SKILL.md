---
name: split-commit
description: Split changes into several small commits, one concern each, with messages people understand. Use for every commit, and when the user says "split commit", "split into commits", "commit in logical chunks" or "separate commits".
---

# Split commit

Being asked for this is the request to commit, never to push.

## 1. Look

```bash
git status --short
git diff
git diff --cached
git log --oneline -10      # the repo's message style
```

Stop and say so if there is nothing to commit or HEAD is detached. On the default branch, offer a new branch first, unless the project commits there. Leave out files you can't explain, and anything that looks like a secret, and tell the user.

## 2. Group and order

One reason to change per commit:

1. shared code others need, with its tests;
2. each feature, with its strings, settings and tests;
3. each unrelated fix, with its test;
4. docs;
5. generated output, last.

Each commit should build and pass on its own. If two changes share the same lines, keep them together and name both. One change is one commit: don't invent groups.

## 3. Propose

Show message → files (and which hunks for split files). Wait for the user's OK.

## 4. Commit

If something was already staged, note it, then `git reset -q` (keeps the working tree).

Whole files: `git add -- <paths>`, then commit.

Part of a file, without the interactive `git add -p`:

```bash
git diff -- path/file > <scratch>/part.patch     # delete the hunks that belong elsewhere
git apply --cached --recount <scratch>/part.patch
git diff --cached                                # only this group?
git commit -m "<message>"
```

Write messages a person understands at first read:

- Subject in the repo's style (`fix(installer): …`), up to 72 characters, saying what changes for the user.
- Plain words and short sentences. No internal names or jargon where an everyday word says the same.
- A body only when the why isn't obvious: what went wrong, then what happens now.

Good: `fix(installer): stop when another loader is already set up`
Bad: `fix(installer): add check_user_loader guard for wants symlinks`

## 5. Verify

Test commits as they are, not the working folder: `git worktree add <scratch>/step <commit>`, run the quick checks there, then `git worktree remove <scratch>/step`. Always check the last commit, and earlier ones when files were split.

`git status --short` should show only what was left out on purpose. Report each hash and subject, and which commits were tested.
