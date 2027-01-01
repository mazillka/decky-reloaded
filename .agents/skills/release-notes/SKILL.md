---
name: release-notes
description: Write or fix release notes people want to read - what to cover, how to group it, and what to leave out. Use when cutting a release or pre-release, writing a changelog entry or store "what's new" text, or rewriting auto-generated notes.
---

# Release notes

Write for the person deciding whether to update: what they will see or can now do.

## Rules

- **Plain words.** No file or function names, commit hashes, version-bump commits or raw pull request titles.
- **Cover everything since the previous release, as it ends up.** Something changed twice is one line in its final form. A stable release covers everything since the last *stable* one, because many readers skip pre-releases.
- **Group under New, Changed and Fixed.** Leave out empty groups. Internal work is at most a short "Under the hood".
- **Open with one or two sentences** on what this release is about. Lead each item with a short bold phrase.
- **For a fix people will recognise,** say what happened before and what happens now.
- **Say what users must do or may lose:** migrations, new permissions, changed defaults.
- **Be exact about testing.** Say what was tried on a real device, what only automated tests cover, and what needs testers.
- **Credit people** who reported bugs or wrote pull requests, by handle. Leave out the maintainer and bots.
- **No claims you can't show.** Keep any section the release workflow generates on purpose, such as checksums or scan results.

## How

1. Find the range: `git log --no-merges <previous tag>..<tag>`. Read what each change does for a user; don't copy titles.
2. For credits: `gh pr list --state merged --search "merged:>=<date>" --json number,title,author,closingIssuesReferences`.
3. Draft in a file outside the working tree. Check that every claim is true of this tag and every link works. For an app store, check its length limit.
4. Publish (`gh release edit <tag> --notes-file <file>`) only when the user asks. Never move a published tag to fix its notes.
5. Read it back with `gh release view <tag>`.
