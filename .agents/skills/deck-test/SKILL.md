---
name: deck-test
description: Test DeckyReloaded on a real Steam Deck over SSH (backend and installer tests, loader state). Use before a release or when a fix needs real SteamOS.
---

Connect with `ssh -o BatchMode=yes deck@steamdeck`. `sudo` needs the owner's password: give them root commands to run.
Ask before changing anything on the Deck. Read-only checks need no approval.

## State first

- `systemctl is-active decky-reloaded` and `systemctl --user is-active plugin_loader`: two loaders must never run together.
- `journalctl -b -u decky-reloaded` for this boot's errors.

## Tests

`python scripts/dev/deck-test.py` copies the tracked files to a temporary folder on the Deck, runs the backend tests and
the installer tests that stay in their sandbox, and deletes the folder. Commit or `git add` new files first.

Do not clean up with `pkill -f <temp folder>` inside one `ssh` command: it matches that command's own shell,
and nothing after it runs.
