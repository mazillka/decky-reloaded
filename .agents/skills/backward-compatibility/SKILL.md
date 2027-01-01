---
name: backward-compatibility
description: Keep existing users working across updates - saved settings and data, update paths from older releases, public names and formats. Use before changing settings keys or defaults, a database schema, stored or published data, an API, asset names, tags, an updater or an app identifier.
---

# Backward compatibility

People update from any older release, or never update. A change is done only when it works for them too, not just on a fresh install.

## What to look for

| Surface | Rule |
| --- | --- |
| Saved settings | A new key gets a default. Don't rename a key or change what a value means without a migration. |
| Databases | Bump the schema version and write an explicit migration. Never fall back to wiping data. |
| Updates | Old versions find new ones by asset name, tag pattern, URL and checksum. Changing any of them strands old installs. |
| Identity | Package name, app or extension ID, signing key, folder name: a changed one is a new product, and users lose their data. |
| Published data and APIs | Installed versions still read them. Add fields; don't rename, retype or drop them. |
| Platform versions | Check that an API exists in the oldest version the project supports. |

## Rules

1. **Old data in, no crash out.** Coerce, default or skip anything read from disk or the network.
2. **Defaults stay what users have today** unless the user agrees to change them.
3. **Add first, remove later.** Read the new and fall back to the old, release that, and remove the old only in a later release.

## Check

- Add a test that loads **old** data, taken from a real earlier version where possible.
- Install the current release, change some settings, update to the new build, and check they survived.
- State what an existing user sees after updating. Anything beyond "the same, plus the new feature" needs the user's OK first.
