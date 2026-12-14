---
name: soulfire-knowledge
description: Code map, docs map and known issues for SoulFire. Use when investigating or answering any SoulFire support question.
---

# SoulFire knowledge

SoulFire is a Minecraft bot platform. Its bots run Minecraft's own client code, so they move and connect like real players. Users run it through the client app, a dedicated server, or the CLI.

## Known issues

Read `knowledge/known-issues.md` first. It has confirmed recurring problems and
their fixes.

## Code map (`/home/alex/Projects/SoulFire`)

- `mod/`: Fabric-based bot logic, mixins and resources.
- `shared/`: shared utilities.
- `proto/`: protocol definitions between server and client.
- `launcher/`, `client-launcher/`, `dedicated-launcher/`, `j8-launcher/`: how SoulFire starts in each mode.
- `sdk/`: scripting and automation SDK.
- `e2e/`: end-to-end tests against a vanilla server in Docker. Useful to confirm game behavior.

Verify this map against the code before you rely on it. Update it when it is wrong.

## Docs map

- `content/docs/(main)/start-here/`: installation and first steps.
- `content/docs/(main)/troubleshooting/`: accounts and authentication, cannot connect or times out, dedicated server and Docker, proxies, scripts and automation.
- `content/docs/(main)/how-to/`, `reference/`, `concepts/`, `server/`, `(automation)/`: guides and reference.
- Ignore translated files (`*.de.mdx`, `*.pl.mdx`). The English file is the source.

## Automatic checks

Jarvis already detects some problems from log text. Read its checks in
`steward/src/bots/jarvis.rs` to see which problems users get an automatic answer
for.

## Keep this skill current

When a session shows that something here is wrong or missing, propose a change
to this file.
