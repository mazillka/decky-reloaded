---
name: update-docs
description: Bring a project's Markdown files (README, AGENTS, CLAUDE, CHANGELOG, skills) back in line with the code, changing only what is wrong. Use after adding, renaming or removing a feature, file, command or rule, before a release, or when asked to update, check or refresh documentation.
---

# Update the docs

Change only what is out of date. If everything is right, say so and change nothing.

## 1. Find what moved

```bash
git log -1 --format=%h -- '*.md'       # when the docs last changed
git diff --stat <that commit>          # what changed since, saved or not
```

Run the project's docs check if it has one.

## 2. Read the files that speak about it

| File | For whom | Look for |
|---|---|---|
| `README.md` | users, then developers | features, install steps, commands, old screenshots |
| `AGENTS.md`, `CLAUDE.md` | AI agents | rules, paths, commands. Keep it short: every session reads it |
| `CHANGELOG.md` | users | what they notice. Correct a wrong line, don't add one that contradicts it |
| `SKILL.md` files | AI agents | commands that still work, names that still exist |

Search the code for every function, option, path and command a changed paragraph names. Run commands you aren't sure of, if they are safe. Check links.

## 3. Write

- Plain words, short sentences, no praise.
- Avoid numbers that will go stale: "several games", not "28 games".
- One home per fact: link to it instead of repeating it.
- Keep each file's language, and the wording of rules the owner asked for. Ask before removing one.

## 4. Report

Which files changed and why, and which were already right.
