# Plan 010: Remote chat text is drawn as one line

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChat.kt src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatRendering.kt src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatModelCheck.kt`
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

Sky-Myce is a client-side Minecraft mod with a Global chat bridged to
Discord. Messages from other people are validated on arrival; the validator
refuses colour codes and control characters but deliberately **allows line
breaks** for multi-line Discord posts. The text is then put into Minecraft's
chat as-is. Minecraft starts a new chat row at every line break, and only the
first row carries the "Global: name:" prefix. A sender can therefore make the
later rows look like an unrelated line, such as a party or system message.

After this plan a remote message always renders as a single chat entry: line
breaks become a visible ` | ` separator.

## Current state

Validator, `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChat.kt:73-79`
(`multiline = true` lets `\n` through):

```kotlin
internal fun ircText(value: String, maximum: Int, multiline: Boolean = false): Boolean = value.length <= maximum &&
    value.none { it == '§' || it in '‪'..'‮' || it in '⁦'..'⁩' || it.isISOControl() && !(multiline && it == '\n') } &&
    value.indices.all { when { … } }
```

Incoming messages accept multi-line text (same file, lines 153 and 520):

```kotlin
    val text = json.ircString("text"); require(ircText(text, if (json.has("model")) 4096 else 256, true))
    …
    val text = string("text"); require(if (json.get("model")?.asInt == 1) ircText(text, 4096, true) else safeGlobalText(text, 4096, true))
```

Rendering, `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatRendering.kt:384-386`:

```kotlin
                val text = if (url != null && trustedIrcGifUrl(url)) "[GIF]" else span.text
                for (readable in ircReadableText(text)) {
                    val part = Component.literal(readable.text).withColor(if (url == null) 0xE2E7EF else 0x68B9F5)
```

Other places in the same file that turn message-derived text into components
(find them with
`grep -n "Component.literal(" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatRendering.kt`):
line 122 (`Component.literal(text)`), lines 128–130 (`ircDisplayText`, used
for sender and reply names) and line 146 (a hover tooltip with `reply.text`).
Tooltips may keep line breaks; they are not chat rows.

Checks for this area: `src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatModelCheck.kt`,
function `checkIrcChatModel()`, Gradle task `ircChatModelCheck`. The project
has no test framework; checks are `check(…)` lines.

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Focused check | `./gradlew ircChatModelCheck` | `BUILD SUCCESSFUL` |
| Chat checks | `./gradlew globalChatCheck ircChatModelCheck` | `BUILD SUCCESSFUL` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**:
- `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChat.kt` — one new function
- `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatRendering.kt` — the render call sites
- `src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatModelCheck.kt`

**Out of scope**:
- `ircText` and the parsers: keep accepting multi-line text. Stored messages,
  edits and the Discord side need the original text.
- The IRC screen (`MenuLabel` / owo UI widgets at the bottom of
  `IrcChatRendering.kt`): it is not Minecraft's chat list.
- The `relay/` backend.

## Git workflow

- Branch `advisor/010-chat-newline-spoofing` from `main`.
- One commit, e.g. `fix(chat): multi-line Global messages render as one chat entry so later rows cannot pose as other chat`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, bump the version, release or deploy.

## Steps

### Step 1: Add the pure helper

In `IrcChat.kt`, directly below `ircText`:

```kotlin
private val ircLineBreaks = Regex("\\s*\\n\\s*")
/** Remote text is drawn as one chat entry: a line break would start a row without the sender prefix. */
internal fun ircSingleLine(text: String): String = if ('\n' in text) text.replace(ircLineBreaks, " | ") else text
```

**Verify**: `./gradlew ircChatModelCheck` → `BUILD SUCCESSFUL`.

### Step 2: Apply it where message text becomes chat components

In `IrcChatRendering.kt`:

- Line 384: `… else ircSingleLine(span.text)`.
- Line 122 (`Component.literal(text)…`): read the enclosing function. If
  `text` there can come from a remote message (message body, sender name or
  reply preview), wrap it: `Component.literal(ircSingleLine(text))`. If it is
  only ever a fixed label, leave it.
- `ircDisplayText` (lines 126–132): at its first line, normalise its text
  parameter the same way if that parameter is a remote string (sender names
  are validated without `multiline`, so this is usually already safe; apply
  the helper anyway if the function also receives reply or body text).

Do not change the hover tooltip at line 146.

**Verify**: `grep -n "ircSingleLine" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatRendering.kt`
→ at least one match (the `span.text` site).
**Verify**: `./gradlew globalChatCheck ircChatModelCheck` → `BUILD SUCCESSFUL`.

### Step 3: Add checks

In `IrcChatModelCheck.kt`, inside `checkIrcChatModel()`:

```kotlin
    check(ircSingleLine("hello") == "hello")
    check(ircSingleLine("first\nsecond") == "first | second")
    check(ircSingleLine("first  \n\n  Party > Friend: second") == "first | Party > Friend: second")   // runs of breaks collapse
    check('\n' !in ircSingleLine("a\nb\nc\n"))
```

**Verify**: `./gradlew ircChatModelCheck` → `BUILD SUCCESSFUL`.

### Step 4: Full check

**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

## Test plan

- New checks (step 3): unchanged single-line text, one break, a run of breaks
  with a spoof-shaped second line, trailing break.
- The render call sites are covered by compilation and the existing chat
  checks; the visible result needs one in-game look by the operator (see
  Maintenance notes).

## Done criteria

- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] `grep -c "ircSingleLine" src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatModelCheck.kt` prints at least `4`
- [ ] `grep -c "ircSingleLine(span.text)" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/IrcChatRendering.kt` prints `1`
- [ ] `git status --short` lists only the three in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- Line 384 of `IrcChatRendering.kt` no longer builds `text` from `span.text`.
- An existing check asserts that a rendered chat component contains `\n`.
- You cannot tell, for the line 122 site, whether `text` can be remote. Leave
  that site unchanged and say so in your report.

## Maintenance notes

- Operator check after the next build: post a three-line message from Discord
  into the Global channel and confirm it appears in game as one entry with
  ` | ` between the parts.
- If multi-line display is wanted back later, indent continuation rows with a
  fixed marker instead of emitting raw line breaks.
- Any new place that puts remote text into Minecraft chat should call
  `ircSingleLine` first.
