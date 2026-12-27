---
name: soulfire-knowledge
description: Code map, docs map and known issues for SoulFire. Use when investigating or answering any SoulFire support question.
---

# SoulFire knowledge

SoulFire is a Minecraft bot platform. Its bots run Minecraft's own client code, so they move and connect like real players. Users run it through the client app, a dedicated server, or the CLI.

## Known issues

Read `knowledge/known-issues.md` first. Match the user's versions to the
entry's "Use when" condition. Check the release tag for the affected component
before reusing a workaround. A server release cannot add a desktop control.

## Code map (`/home/alex/Projects/SoulFire`)

- `mod/`: Fabric-based bot logic, mixins and resources.
- `mod/src/main/java/com/soulfiremc/shared/`: shared utilities.
- `proto/`: protocol definitions between server and client.
- `launcher/`, `client-launcher/`, `dedicated-launcher/`, `j8-launcher/`: how SoulFire starts in each mode.
- `sdk/`: scripting and automation SDK.
- `e2e/`: end-to-end tests against a vanilla server in Docker. Useful to confirm game behavior.

Verify this map against the code before you rely on it. Update it when it is wrong.

## Desktop startup

In `SoulFireClient`, compare `locales/en-US/login.json` with the user's
desktop release. Check `src/components/launcher/integrated-startup.ts` for
the current startup sequence and `electron/native/integrated-server.ts` for
download and reset behavior. Inspect older tags separately if files moved.

## Docs map

- `content/docs/(main)/start-here/`: installation and first steps.
- `content/docs/(main)/troubleshooting/`: accounts and authentication, cannot connect or times out, dedicated server and Docker, proxies, scripts and automation.
- `content/docs/(main)/how-to/`, `reference/`, `concepts/`, `server/`, `(automation)/`: guides and reference.
- Start with the English file. When editing the docs, check the German,
  Polish and Russian versions too. Use the public guide URL in replies.

## Automatic checks

Jarvis already detects some problems from log text. Read its checks in
`steward/src/bots/jarvis.rs` to see which problems users get an automatic answer
for.

## Keep this skill current

When a session shows that something here is wrong or missing, propose a change
to this file.
