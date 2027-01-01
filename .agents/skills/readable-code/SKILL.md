---
name: readable-code
description: Write code a reviewer understands in one read and the next person can change safely. Use when writing, changing or reviewing code, when a function has grown hard to follow, or when asked to make code clearer, simpler or easier to maintain.
---

# Readable, maintainable code

- **Readable:** a reviewer reading the diff once, on a phone, can say what it does and why.
- **Maintainable:** someone who didn't write it can change it in a year, and a test tells them if they broke it.

The project's own conventions win over anything here.

## Shape

- One job per function. If describing it needs "and", consider splitting it.
- Return early on the cases that end the work, so the main path isn't nested. Past three levels, name the inner one.
- Keep one level of detail per function.
- Data, then logic, then output: compute named values first, then render or return.

## Names

- Say what the thing is or does in the words of the feature, not `data2`, `handle`, `util`.
- Booleans read as questions (`isUpdate`), functions as verbs (`showNotes`).
- If a comment explains what a name means, change the name.

## Expressions

- No nested ternaries or chains mixing `&&` and `||`. Put the condition in a named constant.
- A non-obvious regex or format string gets a name and one line on what it matches.
- Prefer the standard library and the project's own helpers to a clever new line.

## Comments

Say **why**, briefly, where the code can't: a platform quirk, a rate limit, a known shortcut. Never what the next line says, never commented-out code. Update a comment in the same edit as its code.

## Easy to maintain

- Solve a problem the way the codebase already solves it.
- Make wrong states hard: a type or a validated argument beats a convention people must remember.
- No dead code and nothing "for later".
- Tidy only what you touch, in its own commit, with no behaviour change.

## Before you finish

Read your diff as the reviewer would. Can each hunk be understood without opening another file? Is anything there for a need nobody has? Fix that, then stop.
