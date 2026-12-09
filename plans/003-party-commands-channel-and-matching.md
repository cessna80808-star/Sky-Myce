# Plan 003: Party command replies go to party chat and name matching is exact

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt`
> If either file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: bug
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

Sky-Myce is a client-side Minecraft mod for Hypixel SkyBlock. Its Party
Commands feature lets party members type `!coords`, `!kick name` and similar
in party chat, and the player's own client acts on them.

Two defects:

1. `!coords`, `!fps`, `!tps` and `!ping` answer with a plain chat message.
   A plain message goes to whichever chat channel the player currently has
   selected. If that is All chat or guild chat, a party member's `!coords`
   makes the player announce their coordinates there.
2. `!kick x`, `!transfer x`, `!promote x`, `!demote x` resolve `x` by
   *substring*: `!kick a` kicks the first member whose name contains "a".

## Current state

File: `src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt`.

Replies without a channel (lines 126–132):

```kotlin
                PartyCommandTypes.COORDS -> sendMessage("x: ${MC.player.blockX}, y: ${MC.player.blockY}, z: ${MC.player.blockZ}")

                PartyCommandTypes.FPS -> sendMessage("FPS: ${MC.fps}")

                PartyCommandTypes.TPS -> sendMessage("TPS: ${round(ServerUtils.tps * 100) / 100}")

                PartyCommandTypes.PING -> sendMessage("Ping: ${ServerUtils.currentPing}ms")
```

`sendMessage` is `PlayerUtils.sendMessage` in
`src/main/kotlin/me/mycellium/skymyce/utils/Utils.kt:89-97`:

```kotlin
    fun sendMessage(message: String, channel: ChatChannel? = null) {
        when (channel) {
            ChatChannel.PUBLIC -> sendCommand("ac $message")
            ChatChannel.PRIVATE -> sendCommand("r $message")
            ChatChannel.PARTY -> sendCommand("pc $message")
            ChatChannel.GUILD -> sendCommand("gc $message")
            else -> MC.connection?.sendChat(message)
        }
    }
```

Other branches in the same file already do it right, for example
`sendModMessage("New tracking • …", ChatChannel.PARTY)`. `ChatChannel` is
already imported in `PartyCommands.kt`.

Name matching (lines 162–164):

```kotlin
    fun targetArgument(arg: String, default: String) = if (arg.isBlank()) default else findPartyMember(arg)

    fun findPartyMember(name: String) = PartyAPI.members.firstOrNull { it.name?.contains(name, true) ?: false }?.name ?: name
```

`findPartyMember` and `targetArgument` are called only inside this file
(lines 82, 101, 106, 111).

Tests: the project has no test framework. Checks are plain Kotlin functions
called from a `main()`. General-feature checks are called from
`src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt`
(lines 23–26):

```kotlin
fun main() {
    me.mycellium.skymyce.community.checkCommunitySharing()
    checkFriendWork()
    me.mycellium.skymyce.features.general.checkPersonalBestCommand()
```

Exemplar check file to copy the shape from:
`src/test/kotlin/me/mycellium/skymyce/features/general/PersonalBestCommandCheck.kt`
(a top-level `fun checkPersonalBestCommand() { … check(…) … }`).

**Important constraint for the test**: `PartyCommands` is an `object`
extending `SkyMyceModule`, and the enum `PartyCommandTypes` references it.
Touching either from a check would initialize the mod (it needs a running
Fabric loader) and crash. The check may only call the new **top-level**
function added in step 2.

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Focused check | `./gradlew dungeonFriendsCheck` | `BUILD SUCCESSFUL` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**:
- `src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt`
- `src/test/kotlin/me/mycellium/skymyce/features/general/PartyCommandsCheck.kt` (create)
- `src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt` (one added line)

**Out of scope**:
- `utils/Utils.kt` — do not change the default of `sendMessage`; other callers
  rely on it.
- Which party members may trigger commands, cooldowns, config.
- `build.gradle.kts` — no new task is needed.

## Git workflow

- Branch `advisor/003-party-commands` from `main`.
- One commit, e.g. `fix(party): !coords, !fps, !tps and !ping answer in party chat; !kick and !transfer match names exactly or by unique prefix`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, bump the version, release or deploy.

## Steps

### Step 1: Send the four replies to party chat

Add `ChatChannel.PARTY` as the second argument in the `COORDS`, `FPS`, `TPS`
and `PING` branches:

```kotlin
PartyCommandTypes.FPS -> sendMessage("FPS: ${MC.fps}", ChatChannel.PARTY)
```

**Verify**: `grep -n "sendMessage(" src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt`
→ exactly four matches, each ending in `ChatChannel.PARTY)`.

### Step 2: Replace substring matching with a pure, exact matcher

Add a top-level function at the bottom of `PartyCommands.kt` (outside the
`object` and outside the enum):

```kotlin
/**
 * Resolves what a party member typed to a member name: an exact name (any case), otherwise the only member
 * whose name starts with it. Anything else is returned unchanged so the server resolves or rejects it.
 */
internal fun matchPartyMember(members: List<String>, query: String): String =
    members.firstOrNull { it.equals(query, ignoreCase = true) }
        ?: members.filter { it.startsWith(query, ignoreCase = true) }.singleOrNull()
        ?: query
```

Change `findPartyMember` inside the object to use it:

```kotlin
    fun findPartyMember(name: String) = matchPartyMember(PartyAPI.members.mapNotNull { it.name }, name)
```

Leave `targetArgument` as it is.

**Verify**: `grep -n "contains(name" src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt`
→ no matches.

### Step 3: Add the check

Create `src/test/kotlin/me/mycellium/skymyce/features/general/PartyCommandsCheck.kt`:

```kotlin
package me.mycellium.skymyce.features.general

fun checkPartyCommands() {
    val members = listOf("Alice", "Alina", "Bob", "Bobby")
    check(matchPartyMember(members, "alice") == "Alice")   // exact, any case
    check(matchPartyMember(members, "Bob") == "Bob")        // exact wins over the longer "Bobby"
    check(matchPartyMember(members, "Alin") == "Alina")     // unique prefix
    check(matchPartyMember(members, "Al") == "Al")          // ambiguous prefix is left for the server
    check(matchPartyMember(members, "li") == "li")          // a substring never matches
    check(matchPartyMember(members, "Carol") == "Carol")    // unknown name passes through
    check(matchPartyMember(emptyList(), "Alice") == "Alice")
    println("Party command checks passed: exact and unique-prefix member matching")
}
```

In `DungeonFriendsCheck.kt`, add one line directly after
`me.mycellium.skymyce.features.general.checkPersonalBestCommand()`:

```kotlin
    me.mycellium.skymyce.features.general.checkPartyCommands()
```

**Verify**: `./gradlew dungeonFriendsCheck` → `BUILD SUCCESSFUL`, and the
output contains `Party command checks passed`.

### Step 4: Full check

**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

## Test plan

- New `checkPartyCommands()` (step 3) covers: exact match in any case, exact
  beating a longer name, unique prefix, ambiguous prefix, substring not
  matching, unknown name, empty party.
- The channel change in step 1 has no unit check (it is one argument on a
  call that sends a chat command); the grep in step 1 is its gate.

## Done criteria

- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] `grep -c "ChatChannel.PARTY)" src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt` prints at least `7`
- [ ] `grep -c "contains(name" src/main/kotlin/me/mycellium/skymyce/features/general/PartyCommands.kt` prints `0`
- [ ] `git status --short` lists only the three in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- The four reply lines or `findPartyMember` do not match the excerpts.
- `./gradlew dungeonFriendsCheck` fails with an error mentioning
  `FabricLoader`, `SkyMyce` or `ExceptionInInitializerError`: the check touched
  the `PartyCommands` object or the enum. Make the check call only
  `matchPartyMember`; if it already does, stop and report.
- Gradle cannot start because Java 25 is unavailable.

## Maintenance notes

- If more commands gain a player argument, route them through
  `targetArgument` so they get the same matching.
- Reviewer: confirm no reply in this file is sent without a channel.
- Not changed: any party member can still trigger the enabled commands. That
  is the feature's design; the per-command switches are the control.
