# Plan 009: The community session token is only sent to the compiled backend host

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendRelay.kt src/main/kotlin/me/mycellium/skymyce/community/CommunityClient.kt src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt`
> If any of these changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: security
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

Sky-Myce is a client-side Minecraft mod. Its optional community features use
a session token issued by the project's backend. The HTTP client states the
rule in a comment: "credentials are transmitted only to the compiled HTTPS
backend". The WebSocket relay client does not follow it: it reads the relay
URL from a local config file, accepts any `wss://` host, and puts the session
token into the first packet it sends there.

A player who is talked into pasting a "private relay" URL into that config
file hands the token to that host, which can then act as them in Global chat,
cosmetics and sharing until the token expires. After this plan the token is
attached only when the relay host is the backend host that was compiled into
the mod.

## Current state

File: `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendRelay.kt`.

URL helpers (lines 110–122):

```kotlin
/** Migrate only the retired default; preserve custom endpoints and an intentionally disabled relay. */
fun currentRelayUrl(saved: String?): String = saved?.trim()
    ?.takeUnless { it == "wss://skyblock-relay.skyblock-relay.workers.dev/websocket" }
    ?: "wss://sky-myce-backend.skyblock-relay.workers.dev/websocket"

fun relayUri(text: String): URI? = runCatching {
    require(text.length <= 512)
    URI(text.trim()).also {
        require(it.scheme == "wss" || (it.scheme == "ws" && it.host in setOf("localhost", "127.0.0.1", "[::1]")))
        require(!it.host.isNullOrBlank() && it.userInfo == null && it.fragment == null && it.path == "/websocket")
        require(it.rawQuery == null || it.rawQuery.matches(Regex("room=[a-z0-9_-]{1,32}")))
    }
}.getOrNull()
```

The authenticate packet (lines 341–346); the last line adds the token:

```kotlin
                                            mapOf("type" to "authenticate", "name" to user.name, "uuid" to uuid, "liveUpdates" to true, … "rngMetadataVersion" to 1,
                                                "expires" to certificate.expiresAt().toEpochMilli(),
                                                "publicKey" to base64.encodeToString(certificate.key().encoded),
                                                "keySignature" to base64.encodeToString(certificate.keySignature()),
                                                "proof" to base64.encodeToString(proof),
                                                "profile" to textures.value(), "profileSignature" to textures.signature()) + CommunityClient.relayAuthorization()
```

The configured URL is `DungeonFriendsSettings.relayUrl` (used in `tick()` at
line 236: `val url = DungeonFriendsSettings.relayUrl`).

File: `src/main/kotlin/me/mycellium/skymyce/community/CommunityClient.kt`.

```kotlin
    val configuration: Properties by lazy { … }                      // line 48; public
    …
    fun openBrowser(url: String) {                                    // lines 160-164: the existing same-host rule
        val parsed = URI(url); val backend = URI(configuration.getProperty("backend"))
        require(parsed.scheme == "https" && parsed.host == backend.host && parsed.userInfo == null)
        Util.getPlatform().openUri(parsed)
    }
    …
    fun relayAuthorization(): Map<String, String> = mapOf("communityToken" to requireNotNull(sessionToken), "modVersion" to version)   // line 248
```

`configuration.getProperty("backend")` is an `https://` URL; the default is
`https://sky-myce-backend.skyblock-relay.workers.dev`, the same host as the
default relay URL. Custom relay URLs are a supported feature (see the
`currentRelayUrl` comment) and must keep connecting; they just must not
receive the backend's token.

Existing checks for these helpers live in
`src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt`
(lines 123–128):

```kotlin
    check(currentRelayUrl(null) == "wss://sky-myce-backend.skyblock-relay.workers.dev/websocket")
    check(currentRelayUrl("wss://skyblock-relay.skyblock-relay.workers.dev/websocket") == currentRelayUrl(null))
    …
    check(relayUri("wss://example.workers.dev/websocket") != null)
    check(relayUri("ws://127.0.0.1:8787/websocket?room=testing") != null)
```

The project has no test framework: checks are `check(…)` lines in plain
functions, run by a Gradle task.

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Focused check | `./gradlew dungeonFriendsCheck` | `BUILD SUCCESSFUL` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**:
- `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendRelay.kt`
- `src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt`

**Out of scope**:
- `relayUri` and `currentRelayUrl`: custom relays stay allowed.
- `CommunityClient.kt`: read `configuration` from it, do not change it.
- The signed proof string (`"SkyMyce relay v2\n…"`): changing it needs a
  matching backend change.
- The `relay/` backend.

## Git workflow

- Branch `advisor/009-relay-token-backend-only` from `main`.
- One commit, e.g. `fix(community): the session token is sent to the relay only when it is the compiled backend host`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, bump the version, release or deploy.

## Steps

### Step 1: Add the pure rule

Below `relayUri` in `DungeonFriendRelay.kt`:

```kotlin
/** The community session token is a backend credential: it goes only to the compiled backend host, over TLS. */
fun relayTokenAllowed(relay: URI?, backend: URI?): Boolean = relay != null && backend != null && relay.scheme == "wss" &&
    !relay.host.isNullOrBlank() && relay.host.equals(backend.host, ignoreCase = true) &&
    (relay.port.takeIf { it != -1 } ?: 443) == (backend.port.takeIf { it != -1 } ?: 443)
```

**Verify**: `./gradlew dungeonFriendsCheck` → `BUILD SUCCESSFUL`.

### Step 2: Attach the token only when the rule holds

Replace `+ CommunityClient.relayAuthorization()` at the end of the
authenticate packet with:

```kotlin
 + if (relayTokenAllowed(relayUri(DungeonFriendsSettings.relayUrl),
        runCatching { URI(CommunityClient.configuration.getProperty("backend")) }.getOrNull())) CommunityClient.relayAuthorization() else emptyMap()
```

(Format it to fit the surrounding lines.) `URI` is already imported in this
file. When the rule does not hold the packet simply has no `communityToken`;
a custom relay then decides for itself whether to accept the connection.

**Verify**: `grep -n "relayAuthorization()" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendRelay.kt`
→ one match, on a line (or statement) that also contains `relayTokenAllowed`.
**Verify**: `grep -rn "relayAuthorization()" src/main --include=*.kt` → only
that call and the definition in `CommunityClient.kt`. Any other caller is a
STOP condition.

### Step 3: Add checks

In `DungeonFriendsCheck.kt`, directly after the existing `relayUri(…)` checks
(around line 128), add (add `import java.net.URI` if the file lacks it):

```kotlin
    val backend = URI("https://sky-myce-backend.skyblock-relay.workers.dev")
    check(relayTokenAllowed(relayUri(currentRelayUrl(null)), backend))
    check(relayTokenAllowed(relayUri("wss://SKY-MYCE-BACKEND.skyblock-relay.workers.dev/websocket?room=testing"), backend))
    check(!relayTokenAllowed(relayUri("wss://example.workers.dev/websocket"), backend))                 // another host
    check(!relayTokenAllowed(relayUri("wss://sky-myce-backend.skyblock-relay.workers.dev.evil.example/websocket"), backend)) // suffix trick
    check(!relayTokenAllowed(relayUri("wss://sky-myce-backend.skyblock-relay.workers.dev:8443/websocket"), backend))          // another port
    check(!relayTokenAllowed(relayUri("ws://127.0.0.1:8787/websocket"), URI("https://127.0.0.1:8787")))  // never without TLS
    check(!relayTokenAllowed(null, backend) && !relayTokenAllowed(relayUri(currentRelayUrl(null)), null))
```

**Verify**: `./gradlew dungeonFriendsCheck` → `BUILD SUCCESSFUL`.

### Step 4: Full check

**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

## Test plan

- New checks (step 3): default relay allowed; host compared case-insensitively;
  other host, look-alike suffix host, other port and plain `ws://` refused;
  null inputs refused.
- Pattern: the neighbouring `relayUri` checks in the same file.

## Done criteria

- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] `grep -c "relayTokenAllowed" src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt` prints at least `7`
- [ ] `grep -c "relayTokenAllowed" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendRelay.kt` prints `2`
- [ ] `git status --short` lists only the two in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- The authenticate packet no longer ends with
  `+ CommunityClient.relayAuthorization()`.
- `relayAuthorization()` has callers other than the one in
  `DungeonFriendRelay.kt`.
- `CommunityClient.configuration` is not accessible from
  `DungeonFriendRelay.kt` (it was a public `val` when this plan was written).

## Maintenance notes

- A developer who points a build at a staging backend with
  `-PskyMyceBackend=…` must use the same host for the relay URL; a local
  `ws://localhost` relay no longer receives a token (it never should have).
- The relay proof and the HTTP proof still sign the same string; giving each
  its own prefix needs a coordinated backend change and was deferred.
- Reviewer: confirm the comparison is on `host`, not on a string prefix of the
  URL.
