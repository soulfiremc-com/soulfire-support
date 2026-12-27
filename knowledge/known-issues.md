# Known issues

Check the desktop version and the SoulFire server version separately. Match
the reported setup to **Use when** before suggesting a fix. A release can
resolve one cause while other causes still produce the same message. If the
problem persists on a version with the fix, collect a fresh reproduction and
keep the case open.

## Format

### <Short symptom as users describe it>

- **Log text**: `<exact line, if any>`
- **Affected**: <versions, platforms, setups>
- **Cause**: <one or two sentences>
- **Use when**: <app or server, affected range or scope, one guide or release>
- **Fix**: <action, first fixed release if known, and how to verify it>
- **Source**: <thread link, issue, release, or `file:line`>

## Desktop startup

Reviewed on 2026-12-27 against desktop 2.10.9, server 2.11.0 and the
unreleased desktop changes on `main`. Ask for the OS, both versions, the
last visible step and the first error under **Show server output**. Keep
the support code if one is visible. Remove private details from every excerpt.

Ask which screen the person sees. Desktop 2.10.9 has two paths.

- On [first launch](https://soulfiremc.com/docs/start-here/gui-mode#1-start-soulfire),
  **Automate gameplay** selects a goal. **Use a server on this computer**
  fills in the address of a Minecraft server the user already runs.
- At the [launcher](https://soulfiremc.com/docs/start-here/gui-mode#2-create-a-project),
  **Run on this computer** selects a local SoulFire server. **Start local server**
  starts that process. If the person sees **Projects**, open the existing project.

After **Start 1 bot**, [check the Minecraft player list](https://soulfiremc.com/docs/start-here/gui-mode#6-start-the-bot).
If the bot is missing, ask for the disconnect reason in **Overview** before
suggesting a restart or another project.

Desktop 2.10.9 can show `Fetching JVM data...`. Use **Try again** after a
connection problem. Newer builds can show a step and **Resume download**.
Use the words on the user's screen. Do not promise that a newer server
adds controls to an older desktop app.

On Windows, check which installer the person used. The ARM64 build of
desktop 2.10.9 requests a Java 25 runtime that is missing from its provider.
A new local server can stop at `Fetching JVM data...` with
`JVM metadata was incomplete`. See the [Windows ARM64 options](https://soulfiremc.com/docs/start-here/windows#windows-arm64).
A person with access to a running SoulFire server can choose **Use another
SoulFire server**. A new Windows 11 installation can try the x64 build
under emulation. Keep existing project data in place.

See `electron/native/integrated-server.ts:701-715` in 2.10.9. The
[native runtime fix on `main`](https://github.com/soulfiremc-com/SoulFireClient/commit/59ee9c2dd53f3e5860f61f60cd6d2588f9c82db1)
uses a different provider for that build. Check the installed version before
recommending an update. A Windows error without the architecture or the
failed step does not identify this problem.

| Last step or symptom | What to check first |
| --- | --- |
| Stop the previous server | Close the other app window. Use [port in use](https://soulfiremc.com/docs/troubleshooting/launcher#port-in-use) only when the error names a busy port. |
| Check startup settings | Review [software rendering](https://soulfiremc.com/docs/troubleshooting/launcher#settings) and the selected server version. |
| Prepare Java | Check the [runtime download](https://soulfiremc.com/docs/troubleshooting/launcher#download). Importing a server JAR cannot supply Java. |
| Prepare the server files | Confirm the matching server version. Use **Resume download** if offered or **Try again**. Follow [custom JAR](https://soulfiremc.com/docs/troubleshooting/launcher#custom-jar) for an imported file. |
| Prepare files | Check [free space and folder access](https://soulfiremc.com/docs/troubleshooting/launcher#storage). Leave projects in place. |
| Start the server | Match the first error to [JVM arguments](https://soulfiremc.com/docs/troubleshooting/launcher#java), [memory](https://soulfiremc.com/docs/troubleshooting/launcher#out-of-memory) or a busy port. **Change startup settings** opens the options on builds that show it. |
| Sign in | Check [local sign-in](https://soulfiremc.com/docs/troubleshooting/launcher#sign-in). The server has started. Leave Minecraft accounts alone. |
| Older desktop version after an update | Check the installed package and [pending update](https://soulfiremc.com/docs/troubleshooting/launcher#update). |
| No matching cause | Collect the [first error and support code](https://soulfiremc.com/docs/troubleshooting/launcher#unknown). Keep the cause unresolved. |

**Reset local data** in desktop 2.10.9 has a misleading warning. Its
[implementation](https://github.com/soulfiremc-com/SoulFireClient/blob/2.10.9/electron/native/integrated-server.ts#L246-L259)
stops the local server and removes the managed Java and JAR downloads. The
new label is **Clear downloaded files**. Confirm the exact build and save
work before considering it for damaged downloads. Never start diagnosis by
clearing data, deleting directories or creating a replacement project.

## Entries

Seeded on 2026-12-14 from 155 archived support threads (July 2025 to November 2026).
Few threads ended with a confirmed fix, so each entry says whether the fix was
confirmed by a user, stated by the maintainer, or only found in code.

### Bots cannot join with offline or Bedrock accounts: "auth type" error

- **Log text**: depends on the version. Before 2.8.4: `Server does not support auth type: Offline` (or `Microsoft Bedrock Credentials`, `Microsoft Bedrock Device Code`). 2.8.4 to 2.9.x: `Invalid auth type: Offline`. 2.10.2 and later: `Server requested Java online authentication for '<name>', but this account uses OFFLINE authentication.`
- **Affected**: all versions. Offline accounts, and Bedrock accounts used against a Java server. Users often say the server is in offline mode.
- **Cause**: SoulFire throws this error only when the server asks for Java online-mode authentication during login, and the account has no Java session for it. Something in front of the server can ask for it even when `online-mode=false`: a proxy such as Velocity in online mode, a singleplayer world opened to LAN, or a plugin that asks premium usernames to authenticate.
- **Use when**: The operator requires a supported account for the selected edition. See [account requirements](https://soulfiremc.com/docs/troubleshooting/accounts-and-authentication).
- **Fix**: Confirm the server's supported edition and access requirements with
  its operator. Keep authentication enabled. Ask for a sanitized error if a
  supported account is still rejected.
- **Jarvis check**: yes, since Steward `efb3d9b`, for all three message versions.
- **Source**: seen in 7 threads, for example [https://discord.com/channels/739784741124833301/1499907489028902942](https://discord.com/channels/739784741124833301/1499907489028902942), [https://discord.com/channels/739784741124833301/1493993167664451724](https://discord.com/channels/739784741124833301/1493993167664451724), [https://discord.com/channels/739784741124833301/1498074319342010388](https://discord.com/channels/739784741124833301/1498074319342010388). Code: `SoulFire/mod/src/main/java/com/soulfiremc/mod/mixin/soulfire/botfixes/MixinMinecraftServicesSessionService.java:48`. Message changes in commits `b419932b7` (2.8.4), `e818701a5` (2.10.0) and `a2272c709` (2.10.2).

### Integrated server fails to start or hangs on "Fetching JVM data"

- **Log text**: `Fetching JVM data...` with no progress, `Could not create the Java Virtual Machine`, or a failed download of the Minecraft client jar.
- **Affected**: desktop client with the integrated server, mostly on Windows.
- **Cause**: The app prepares Java and the server files before it starts a
  local server. A stopped transfer and a Java process that rejects an option
  need different actions.
- **Use when**: The desktop app has not reached a project yet. See [desktop startup](https://soulfiremc.com/docs/troubleshooting/launcher).
- **Fix**: Use the desktop startup table above. Retry the failed step once the
  cause is addressed. Confirm that the same project opens. A fresh download
  cannot resolve a rejected JVM argument or a local sign-in failure.
- **Jarvis check**: no.
- **Source**: seen in 6 threads, for example [https://discord.com/channels/739784741124833301/1477411519057756331](https://discord.com/channels/739784741124833301/1477411519057756331) (confirmed fix), [https://discord.com/channels/739784741124833301/1513072063793991680](https://discord.com/channels/739784741124833301/1513072063793991680), [https://discord.com/channels/739784741124833301/1493662097253601382](https://discord.com/channels/739784741124833301/1493662097253601382). Code: `SoulFireClient/electron/native/integrated-server.ts:246` (reset), `:697` (JVM download).

### Working proxies fail the proxy check

- **Log text**: none in most threads. Some show `Timed out`.
- **Affected**: 2.8.4 to 2.10.7. Release 2.8.4 made proxy checks stricter (`3126bb199`).
- **Cause**: the check reported working proxies as failed. Release 2.10.5 stopped the check from failing on delayed server replies (`c272cbbf0`). Release 2.10.8 made it wait for the proxy handshake (`8e92a1ac4`). The check also uses **Proxy check address** (default `mc.hypixel.net`), so a proxy can pass or fail there and behave differently on the target server.
- **Use when**: Server 2.8.4 through 2.10.7 shows a false negative. See [2.10.8 server release](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.10.8).
- **Fix**: Check the server version against the 2.10.8 release. This correction
  has no user confirmation in these reports. Collect a new report if the same
  symptom appears on a newer release.
- **Jarvis check**: no.
- **Source**: seen in 5 threads, for example [https://discord.com/channels/739784741124833301/1520190652909092946](https://discord.com/channels/739784741124833301/1520190652909092946), [https://discord.com/channels/739784741124833301/1555387242548174879](https://discord.com/channels/739784741124833301/1555387242548174879), [https://discord.com/channels/739784741124833301/1505146985060237352](https://discord.com/channels/739784741124833301/1505146985060237352). Docs: https://soulfiremc.com/docs/troubleshooting/proxies. Releases 2.10.5 and 2.10.8.

### Bots disconnect with "Received unknown packet id 84" when using proxies

- **Log text**: `DecoderException: Received unknown packet id 84` and `Pipeline has no inbound protocol configured`
- **Affected**: bots that connect through proxies, usually free or shared SOCKS4/HTTP lists. The bots connect without proxies.
- **Cause**: confirmed in code. The proxy accepts the tunnel and then sends an HTTP response, such as a block or error page. Minecraft's decoder (`IdDispatchCodec`, Minecraft's own code) reads `H` as the frame length and `T` (84) as the packet id. If the text arrives together with the proxy's success reply, the error is `Pipeline has no inbound protocol configured` instead. A wrong proxy type fails earlier, in the proxy handshake. An anti-VPN only causes this if the server side sends the HTTP response.
- **Use when**: A confirmed HTTP response reached the protocol decoder. See [connection diagnosis](https://soulfiremc.com/docs/troubleshooting/cannot-connect-or-times-out).
- **Fix**: One user confirmed an intermediary returned the wrong protocol.
  Check the destination and network policy with the operator. Do not treat
  every unknown packet ID as this case.
- **Jarvis check**: yes, since Steward `efb3d9b`, for both log lines.
- **Source**: seen in 5 threads, for example [https://discord.com/channels/739784741124833301/1448301173617594504](https://discord.com/channels/739784741124833301/1448301173617594504) (confirmed), [https://discord.com/channels/739784741124833301/1436338594762592359](https://discord.com/channels/739784741124833301/1436338594762592359), [https://discord.com/channels/739784741124833301/1433849189787504712](https://discord.com/channels/739784741124833301/1433849189787504712).

### Microsoft accounts fail with `Holder.isExpired()` NoSuchMethodError

- **Log text**: `java.lang.NoSuchMethodError: 'boolean net.raphimc.minecraftauth.util.holder.Holder.isExpired()'`
- **Affected**: 2.2.0 and 2.2.1, Microsoft Java and Bedrock accounts (credentials and device code).
- **Cause**: a dependency mismatch with the MinecraftAuth library.
- **Use when**: Servers 2.2.0 and 2.2.1 report this exact missing method. See [first corrected in 2.2.2](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.2.2).
- **Fix**: update. The maintainer said it works in 2.2.2, which updated ViaFabricPlus (`4c01b55`). No user confirmed.
- **Jarvis check**: no. Not needed for current versions.
- **Source**: seen in 4 threads, for example [https://discord.com/channels/739784741124833301/1456121522875007119](https://discord.com/channels/739784741124833301/1456121522875007119), [https://discord.com/channels/739784741124833301/1456300307435753473](https://discord.com/channels/739784741124833301/1456300307435753473). Release 2.2.2.

### macOS client window is broken, freezes or uses high CPU

- **Log text**: none.
- **Affected**: macOS desktop client before 2.8.2, when it was built on Tauri.
- **Cause**: the maintainer blamed Tauri. The client moved to Electron in 2.8.2 (`8f102219`).
- **Use when**: The affected macOS client still uses Tauri. See [first Electron desktop release](https://github.com/soulfiremc-com/SoulFireClient/releases/tag/2.8.2).
- **Fix**: Desktop 2.8.2 moved to Electron. One user confirmed recovery without
  naming a version. If the current app still freezes, record the desktop and
  macOS versions and investigate separately.
- **Jarvis check**: no.
- **Source**: seen in 3 threads, for example [https://discord.com/channels/739784741124833301/1494431438341279975](https://discord.com/channels/739784741124833301/1494431438341279975), [https://discord.com/channels/739784741124833301/1494866561557598279](https://discord.com/channels/739784741124833301/1494866561557598279), [https://discord.com/channels/739784741124833301/1486863498410721391](https://discord.com/channels/739784741124833301/1486863498410721391). SoulFireClient release 2.8.2.

### Crash when a second bot connects: "Close the existing render pass"

- **Log text**: `IllegalStateException: Close the existing render pass before creating a new one!` at `TextureAtlas.uploadAnimationFrames`, then `Tick loop ended`
- **Affected**: 2.8.2. One bot works, and the crash starts when more bots connect.
- **Cause**: render pass conflict in headless mode.
- **Use when**: Server 2.8.2 reports this render pass error. See [first fixed in 2.8.3](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.8.3).
- **Fix**: Server 2.8.3 includes the render pass correction. Two users
  confirmed recovery. Collect the first error on later releases.
- **Jarvis check**: no.
- **Source**: seen in 2 threads: [https://discord.com/channels/739784741124833301/1503775072681463859](https://discord.com/channels/739784741124833301/1503775072681463859), [https://discord.com/channels/739784741124833301/1501549960909295666](https://discord.com/channels/739784741124833301/1501549960909295666). Release 2.8.3.

### Bots only show "disconnected" after updating to 2.6.0

- **Log text**: `NullPointerException: No bot connection in current thread`
- **Affected**: 2.6.0.
- **Cause**: some threads ran without the bot context set.
- **Use when**: Server 2.6.0 shows only a disconnect. See [initial thread fix](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.6.1).
- **Fix**: Server 2.6.1 addressed thread context. Server 2.6.2 extended
  coverage to Netty handlers. The maintainer reported the fixes. No user
  confirmed recovery in these cases.
- **Jarvis check**: no. Not needed for current versions.
- **Source**: seen in 2 threads: [https://discord.com/channels/739784741124833301/1476362583035478199](https://discord.com/channels/739784741124833301/1476362583035478199), [https://discord.com/channels/739784741124833301/1477141225718157393](https://discord.com/channels/739784741124833301/1477141225718157393). Releases 2.6.1 and 2.6.2.

### Bots keep disconnecting with "Network Protocol Error" after packet errors

- **Log text**: `Network Protocol Error`, often after a client-side error in a packet handler (for example an NPE while handling a packet).
- **Affected**: servers that send packets the bot's client code fails on, such as some Paper forks.
- **Cause**: an exception while a packet is handled disconnects the bot.
- **Use when**: A packet exception precedes a disconnect. See [connection diagnosis](https://soulfiremc.com/docs/troubleshooting/cannot-connect-or-times-out).
- **Fix**: Collect the first packet error, version pair and smallest
  reproduction. Keep the case open until the underlying error is known.
- **Jarvis check**: no.
- **Source**: seen in 2 threads: [https://discord.com/channels/739784741124833301/1432392672617959474](https://discord.com/channels/739784741124833301/1432392672617959474) (confirmed), [https://discord.com/channels/739784741124833301/1427050766962790453](https://discord.com/channels/739784741124833301/1427050766962790453). Code: `SoulFire/mod/src/main/java/com/soulfiremc/server/settings/instance/BotSettings.java:147`. Release 2.1.1 (`3a20a0e`).

### Dedicated server on Pterodactyl has the wrong Java version

- **Log text**: none in the threads. With an old Java, the start fails with `UnsupportedClassVersionError`.
- **Affected**: dedicated server on Pterodactyl or Pelican with a generic Java 21 egg.
- **Cause**: SoulFire needs Java 25.
- **Use when**: A dedicated installation still runs Java 21. See [server setup](https://soulfiremc.com/docs/troubleshooting/dedicated-server-and-docker).
- **Fix**: use the official SoulFire egg. It runs the `ghcr.io/soulfiremc-com/soulfire` image, which includes Java.
- **Jarvis check**: yes, if the log shows `UnsupportedClassVersionError`.
- **Source**: seen in 2 threads: [https://discord.com/channels/739784741124833301/1432313314993770606](https://discord.com/channels/739784741124833301/1432313314993770606), [https://discord.com/channels/739784741124833301/1464961869243613246](https://discord.com/channels/739784741124833301/1464961869243613246). Docs: https://soulfiremc.com/docs/server/docker and https://soulfiremc.com/docs/server/java. Egg: `SoulFire/soulfire_egg.json:14`.

### AI chat bot never replies

- **Log text**: `Failed to chat with AI ... NotFoundException: 404: The model '<name>' does not exist`, or nothing.
- **Affected**: the AI chat bot plugin with an OpenAI-compatible provider.
- **Cause**: the chat message did not contain the **Keyword**, or the model ID did not match the provider's exact ID (IDs are case-sensitive).
- **Use when**: The configured plugin is running but silent. See [report checklist](https://soulfiremc.com/docs/troubleshooting#collect-a-useful-report).
- **Fix**: set **Keyword** and send it in chat. Use the provider's exact model ID. One user confirmed.
- **Jarvis check**: no.
- **Source**: seen in 2 threads: [https://discord.com/channels/739784741124833301/1398250398912876604](https://discord.com/channels/739784741124833301/1398250398912876604) (confirmed), [https://discord.com/channels/739784741124833301/1445216607558303886](https://discord.com/channels/739784741124833301/1445216607558303886). Docs: https://soulfiremc.com/docs/how-to/ai-support.

### Login fails with "Connection throttled"

- **Log text**: `Connection throttled! Please wait before reconnecting.`
- **Affected**: Bukkit/Paper servers with the default `connection-throttle`.
- **Cause**: the server limits how fast one address can join.
- **Use when**: The target explicitly reports a connection limit. See [connection diagnosis](https://soulfiremc.com/docs/troubleshooting/cannot-connect-or-times-out).
- **Fix**: Respect the server's connection limit. Stop repeated retries and
  ask the operator about the applicable policy. Keep server protections in place.
- **Jarvis check**: yes.
- **Source**: seen in 1 thread: [https://discord.com/channels/739784741124833301/1396831335242534983](https://discord.com/channels/739784741124833301/1396831335242534983). Docs: https://soulfiremc.com/docs/troubleshooting/cannot-connect-or-times-out.

### Chat commands fail: "Chat disabled due to missing profile public key"

- **Log text**: `Chat disabled due to missing profile public key. Please try reconnecting.`
- **Affected**: up to 2.8.4, Microsoft accounts on servers with `enforce-secure-profile=true`.
- **Cause**: SoulFire did not pass the profile keys to the chat session.
- **Use when**: Servers through 2.8.4 report a missing profile key. See [first fixed in 2.9.0](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.9.0).
- **Fix**: update to 2.9.0 or later (`f2d3264`). Issue #980 was closed as fixed.
- **Jarvis check**: no.
- **Source**: seen in 1 thread: [https://discord.com/channels/739784741124833301/1507920354918797474](https://discord.com/channels/739784741124833301/1507920354918797474). Release 2.9.0, https://github.com/soulfiremc-com/SoulFire/issues/980.

### Docker container restart-loops with AccessDeniedException

- **Log text**: `java.nio.file.AccessDeniedException: /soulfire/data/libraries`
- **Affected**: Docker images before 2.6.2.
- **Cause**: `/soulfire/data` was not writable by the `soulfire` user in the image.
- **Use when**: The image predates the data-directory permission change. See [first fixed in 2.6.2](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.6.2).
- **Fix**: update to 2.6.2 or later (`50d84de`). No user confirmed.
- **Jarvis check**: no.
- **Source**: seen in 1 thread: [https://discord.com/channels/739784741124833301/1477518908066893939](https://discord.com/channels/739784741124833301/1477518908066893939). Release 2.6.2.

### Cookie import fails with "Missing authorization code in redirect"

- **Log text**: `Missing authorization code in redirect`
- **Affected**: SoulFire 2.6.0 to 2.8.4. The message no longer exists.
- **Cause**: Microsoft redirected without an authorization code, either with an error or to an interactive sign-in page because the cookies were expired or incomplete. Old versions could not tell these apart.
- **Use when**: A historical report on 2.6.0 through 2.8.4 uses this exact message. See [message changed in 2.9.0](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.9.0).
- **Fix**: This exact message was retired in server 2.9.0. Use the supported
  sign-in screen. Never request cookies, redirect URLs or account data.
- **Jarvis check**: yes, since Steward `efb3d9b`.
- **Source**: seen in 4 threads, none with a confirmed fix. `server/account/CookieMsaAuthService.java:47-90`.

### Only one bot (or only some bots) moves or ticks

- **Log text**: none. Older versions may log `Accessing LegacyRandomSource from multiple threads`.
- **Affected**: Older releases through 2.10.8 had several causes, usually
  after the bots had already joined. The last listed race was fixed in 2.11.0.
- **Cause**: depends on the version: busy-spinning bot loops (2.9.0), a shared frame limiter (2.9.1 to 2.10.4), a global render lock (2.10.2 to 2.10.7), and races on shared client state that stop one bot.
- **Use when**: The first error matches the item particle race. See [first fixed in 2.11.0](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.11.0).
- **Fix**: PR #1074 merged. Server 2.11.0 is the first release with the item
  particle fix. Earlier fixes through 2.10.8 covered different cases. A
  failure to join is a separate symptom. There is no confirmed resolution
  for the reports below.
- **Jarvis check**: partly, since Steward `efb3d9b`, for the `LegacyRandomSource` line.
- **Source**: seen in 4 or more threads, none with a confirmed fix. PRs #994 and #1074, issue #1043, `server/bot/BotConnection.java:602-629`.

### Bedrock bots fail through proxies with "RakMagic does not match"

- **Log text**: `RakMagic does not match`; since 2.10.7 possibly `Expected RakClientChannel for Bedrock connection`.
- **Affected**: Bedrock bots behind proxies.
- **Cause**: before 2.10.5, the SOCKS5 UDP relay cut packet headers without checking them, which damaged Bedrock replies (fixed by `62dd3c29e`). HTTP and SOCKS4 proxies cannot carry Bedrock's UDP traffic at all, and SoulFire does not say so. Since 2.10.7, plain Bedrock addresses use NetherNet, which likely breaks SOCKS5 too (read from bytecode, not tested).
- **Use when**: The report predates the header correction. See [server 2.10.5](https://github.com/soulfiremc-com/SoulFire/releases/tag/2.10.5).
- **Fix**: The header correction shipped in server 2.10.5. No user confirmed
  recovery. If the error persists on a current build, collect a redacted
  report and verify support with the network operator.
- **Jarvis check**: yes for `RakMagic does not match`, since Steward `efb3d9b`.
- **Source**: seen in 2 to 3 threads. `server/util/netty/NettyHelper.java:58-65`, `server/proxy/ProxyType.java:26-30` (the `udpSupport` flag is never read).

### Proxy import fails with "Invalid inet address, expected format"

- **Log text**: `Invalid inet address, expected format 'inet://host:port' but got: ...`
- **Affected**: proxy lines written as `inet://host:port:user:pass`, on client versions before 2.10.5.
- **Cause**: user error. `inet://` is SoulFire's internal storage form, not an import format. The docs list only `host:port:username:password`, `username:password@host:port`, and `http`, `socks4` and `socks5` URIs.
- **Use when**: A desktop build before 2.10.5 accepted an internal address format. See [desktop 2.10.5](https://github.com/soulfiremc-com/SoulFireClient/releases/tag/2.10.5).
- **Fix**: Desktop 2.10.5 rejects internal storage strings during import.
  Keep reported lines private. Use only a redacted example when reporting
  a validation problem.
- **Jarvis check**: yes, since Steward `efb3d9b`.
- **Source**: seen in 1 thread. `server/util/SocketAddressHelper.java:75`, `SoulFireClient/src/lib/proxy-format.ts:18-24`.

### Microsoft credentials login fails for accounts with two-step verification

- **Log text**: a generic MinecraftAuth error such as `Failed to extract auth code from redirect url`. The exact message is not confirmed.
- **Affected**: Microsoft Java and Bedrock credentials (email and password) import for accounts with two-step verification or passwordless sign-in.
- **Cause**: MinecraftAuth's credentials flow has no step for a second factor, so it stops at that page. High confidence from the library's code; not captured from a real account.
- **Use when**: The account requires an interactive check. See [account support](https://soulfiremc.com/docs/troubleshooting/accounts-and-authentication).
- **Fix**: Keep two-step verification enabled. Use the official interactive
  sign-in screen. Do not ask for a password, code, cookies or recovery data.
- **Jarvis check**: no. The symptom alone is too broad for an automatic reply.
- **Source**: seen in 1 thread. `server/account/MSJavaCredentialsAuthService.java:41-44`.
