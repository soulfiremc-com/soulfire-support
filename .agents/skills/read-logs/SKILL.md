---
name: read-logs
description: Extract the setup and the real error from SoulFire logs, dumps, pastes and screenshots in a support post. Use before investigating or answering a post that has logs.
---

# Read logs

## What users send

- **SoulFire logs**: from the client app's log view, the dedicated server console, or the CLI.
- **Screenshots**: of the client app, often of a bot list with kick reasons.
- **Settings**: bot count, join delay, proxy list, account type, target server version.

## How to read them

1. Find the setup: SoulFire version, how it runs (client app, dedicated server, Docker, CLI), Java version, OS, and the target server (version, online or offline mode, anti-bot plugins).
2. Compare the SoulFire version with the latest release (`gh release view -R soulfiremc-com/SoulFire`). An outdated version is the first thing to fix.
3. Separate SoulFire errors from server responses. A kick reason from the target server (throttling, whitelist, anti-bot, wrong auth mode) is not a SoulFire bug.
4. Find the first stack trace with `com.soulfiremc` in it. Later errors are often follow-up failures.
5. For connection problems, check proxies and accounts before code: dead proxies, wrong proxy type, offline accounts on online-mode servers, expired Microsoft tokens.
6. Note what is missing. If the evidence is not enough, the reply asks for the one or two items that would decide the case.

## Output

Write a short summary for the thread:

- Setup (versions, platform, mode)
- The first relevant error, quoted with its source line
- Other suspicious lines
- What is missing
