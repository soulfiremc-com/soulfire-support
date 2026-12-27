---
name: support-writeup
description: Turn a solved or confirmed SoulFire support case into a docs change, a GitHub issue, or a known-issues entry. Use after a post is solved or a bug is confirmed.
---

# Support writeup

Decide what the case needs. One case can need more than one.

## Known issue

Add an entry to `knowledge/known-issues.md` when the problem can come up again.
Use the format in that file. Include the symptom as users describe it, the exact
log text if any, the cause, the fix, and the source (thread, issue, release).
Match the desktop or server version to one current guide or the first release
that includes the fix. Record the last affected version if known. Treat a
merged change without a release as unreleased, and distinguish a code fix
from a user confirming recovery.

For startup failures, use the matching row in the desktop startup table.
Retire old instructions when the reported build includes the fix. If a
current build still fails, collect a fresh reproduction and the first
redacted error. Keep unresolved cases available for review.

## Docs change

When the docs are missing, wrong or hard to find for this problem:

1. Find the right page in the docs repository (see `soulfire-knowledge`).
2. Draft the change in `writeups/docs-<topic>.md`: target file, the new or
   changed text, and why.
3. After Alex approves, make the change in the docs repository following its
   `AGENTS.md`.

## GitHub issue

When SoulFire has a bug:

1. Search for an existing issue first. If one exists, draft a comment with the
   new evidence instead.
2. Draft `writeups/issue-<topic>.md` with: title, versions and platform, steps
   to reproduce, expected result, actual result, relevant log lines, and the
   code location you suspect.
3. Remove personal data and server addresses.
4. After Alex approves, create it with `gh issue create -R soulfiremc-com/SoulFire`.

## Steward check

When the problem has a clear, unique log line, suggest an automatic check for
Jarvis (`steward/src/bots/jarvis.rs`), so the bot answers it next time.
