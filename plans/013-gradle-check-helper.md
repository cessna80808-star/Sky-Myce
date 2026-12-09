# Plan 013: One helper registers and wires a check; hidden suites get their own tasks

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- build.gradle.kts`
> If the file changed since this plan was written, compare the "Current
> state" excerpts against the live file before proceeding; on a mismatch,
> treat it as a STOP condition.

## Status

- **Priority**: P3
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: dx
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

This project has no test framework. Each check is a Kotlin or Java program
with a `main`, registered by hand as a Gradle `JavaExec` task in
`build.gradle.kts` and then added, in a **separate statement**, to the `check`
task. There are about 33 such registrations and eight separate
`tasks.check { dependsOn(…) }` blocks. Forgetting the second statement means a
check exists but never runs in `./gradlew check` or CI, and nothing reports
that.

Also, the task `dungeonFriendsCheck` silently runs unrelated suites (Daily
Digest, tracker, auction, cosmetics). Someone changing the Daily Digest finds
no `digestCheck` task and has to run everything.

After this plan one function registers a check and wires it, and the hidden
suites can be run on their own.

## Current state

File: `build.gradle.kts` (518 lines). A typical registration and its wiring
(lines 257–263 and 443):

```kotlin
val dungeonChestProfitCheck by tasks.registering(JavaExec::class) {
    group = "verification"
    description = "Checks dungeon chest reward estimates and loss thresholds"
    dependsOn(tasks.testClasses)
    classpath = sourceSets.test.get().runtimeClasspath
    mainClass = "me.mycellium.skymyce.features.instances.dungeons.DungeonChestProfitCheckKt"
}
…
tasks.check { dependsOn(dungeonFriendsCheck, dungeonChestProfitCheck, dungeonSplitsCheck, dungeonWinSummaryCheck, priceHistoryCheck, goldorCheck, hudCheck, menuMotionCheck, menuNavigationCheck, menuCatalogCheck, menuShortcutsCheck, runtimeProfilerCheck, featureWorkCheck, dungeonRoutingCheck, globalChatCheck, ircChecks) }
```

Variants that exist and must keep working:

- extra settings, e.g. `dungeonFriendsCheck` (lines 246–255):

  ```kotlin
      // The cosmetic checks start Minecraft logging, which writes logs/ into the working directory.
      workingDir = layout.buildDirectory.dir("dungeon-friends-check").get().asFile
      doFirst { workingDir.mkdirs() }
  ```

  and `skijaRendererCheck` (`systemProperty("java.awt.headless", "true")`,
  `jvmArgs("--enable-native-access=ALL-UNNAMED")`);
- loops that register several tasks (`dungeonRoutingCheck` with five routing
  checks at lines 414–426; `ircChecks` at 434–442; browser checks at 491–499);
- tasks that are deliberately **not** in `check`: `menuCanvasBenchmark`
  (benchmark), `skijaGpuCheck` (needs a desktop GPU), `featureList`
  (documentation generator, group `documentation`);
- two non-`JavaExec` tasks that are in `check`: `communityPackagingCheck` and
  the aggregate `dungeonRoutingCheck`.

Suites that only run inside `dungeonFriendsCheck`'s `main`
(`src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/friends/DungeonFriendsCheck.kt:23-40`):

```kotlin
fun main() {
    me.mycellium.skymyce.community.checkCommunitySharing()
    checkFriendWork()
    me.mycellium.skymyce.features.general.checkPersonalBestCommand()
    me.mycellium.skymyce.features.general.auction.checkAuctions()
    me.mycellium.skymyce.features.instances.dungeons.tracker.checkTracker()
    me.mycellium.skymyce.features.instances.dungeons.checkPartyMatcher()
    me.mycellium.skymyce.features.digest.checkDigestActivities()
    me.mycellium.skymyce.features.digest.checkDigestRng()
    me.mycellium.skymyce.features.digest.checkDigestLifecycleAndNews()
    …
    me.mycellium.skymyce.features.social.checkCosmetics()
```

Where those functions live (none of these files has a `main` today):

| Function | File under `src/test/kotlin/me/mycellium/skymyce/` |
|---|---|
| `checkDigestActivities`, `checkDigestRng` | `features/digest/DigestActivityCheck.kt` |
| `checkDigestLifecycleAndNews` | `features/digest/DigestCheck.kt` |
| `checkTracker` | `features/instances/dungeons/tracker/TrackerCheck.kt` |
| `checkAuctions` | `features/general/auction/AuctionCheck.kt` |
| `checkCosmetics` | `features/social/CosmeticsCheck.kt` |

In Kotlin a top-level `fun main()` in `Foo.kt` compiles to the class
`<package>.FooKt`.

`AGENTS.md` describes the convention: "The lightweight checks are ordinary
top-level Kotlin functions with a `main()` entry point, registered as
`JavaExec` tasks in `build.gradle.kts`. Add coverage to the most relevant
existing check or define a corresponding task and wire it into `check`."

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Task list that `check` would run | `./gradlew check --dry-run --console=plain` | lines like `:dungeonSplitsCheck SKIPPED` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**:
- `build.gradle.kts`
- The five test files in the table above (add a `main` to each; nothing else)
- `AGENTS.md` — one sentence in "Build and verification" (see step 5)

**Out of scope**:
- `DungeonFriendsCheck.kt`: its `main` keeps calling every suite. The new
  tasks are extra entry points and are **not** added to `check`, so nothing
  runs twice and coverage does not change.
- Dependency declarations, the `prepareBrowserRuntime` / `guiVisualCheck`
  sections, the `maven-publish` block.
- Renaming any existing task.

## Git workflow

- Branch `advisor/013-gradle-check-helper` from `main`.
- One commit, e.g. `build: registerCheck registers and wires a check in one call; digest, tracker, auction and cosmetics checks can run on their own`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes (`AGENTS.md` may have one; if `git status --short AGENTS.md` shows
  ` M` before you start, skip step 5 and report it). Do NOT push.

## Steps

### Step 1: Record the current task set

```bash
./gradlew check --dry-run --console=plain | grep "SKIPPED" | sort > build/check-tasks-before.txt
```

**Verify**: `wc -l build/check-tasks-before.txt` → more than 40 lines.
(`build/` is ignored by git.)

### Step 2: Add the helper

In `build.gradle.kts`, after the `java { … }` block and before
`tasks.jar { … }`, add:

```kotlin
/** Registers a JavaExec check on the test classpath and, unless [inCheck] is false, makes `check` depend on it. */
fun registerCheck(name: String, main: String, about: String? = null, inCheck: Boolean = true, configure: JavaExec.() -> Unit = {}): TaskProvider<JavaExec> {
    val task = tasks.register<JavaExec>(name) {
        group = "verification"
        about?.let { description = it }
        dependsOn(tasks.testClasses)
        classpath = sourceSets.test.get().runtimeClasspath
        mainClass = main
        configure()
    }
    if (inCheck) tasks.check { dependsOn(task) }
    return task
}
```

**Verify**: `./gradlew help` → `BUILD SUCCESSFUL` (the script compiles).

### Step 3: Convert the existing registrations

Convert each `val xCheck by tasks.registering(JavaExec::class) { … }` and each
loop body to `registerCheck(…)`, keeping the task **name**, main class,
description and any extra settings exactly:

```kotlin
registerCheck("dungeonChestProfitCheck", "me.mycellium.skymyce.features.instances.dungeons.DungeonChestProfitCheckKt",
    "Checks dungeon chest reward estimates and loss thresholds")
registerCheck("dungeonFriendsCheck", "me.mycellium.skymyce.features.instances.dungeons.friends.DungeonFriendsCheckKt",
    "Checks dungeon friend scanning, profile parsing, filters, sorting and messages") {
    // The cosmetic checks start Minecraft logging, which writes logs/ into the working directory.
    workingDir = layout.buildDirectory.dir("dungeon-friends-check").get().asFile
    doFirst { workingDir.mkdirs() }
}
```

Rules:

- `menuCanvasBenchmark` and `skijaGpuCheck`: pass `inCheck = false`.
- `featureList`: leave as it is (different group, not a check).
- `communityPackagingCheck`: leave as it is (not a `JavaExec`) and keep
  `tasks.check { dependsOn(communityPackagingCheck) }` for it.
- The routing loop: register each with `inCheck = false` and keep the
  aggregate task, so the task graph is unchanged:

  ```kotlin
  for (checkName in listOf("RoomNavigation", "RoomTemplates", "RoomWorldGeometry", "RoomRoutingUpdates", "DungeonRouteContinuation")) {
      val routingCheck = registerCheck(checkName.replaceFirstChar { it.lowercase() } + "Check",
          "me.mycellium.skymyce.features.instances.dungeons.routing.${checkName}CheckKt", inCheck = false)
      dungeonRoutingCheck { dependsOn(routingCheck) }
  }
  tasks.check { dependsOn(dungeonRoutingCheck) }
  ```

- Delete every `tasks.check { dependsOn(…) }` line whose tasks are now wired
  by the helper. After this step the only remaining ones are for
  `communityPackagingCheck` and `dungeonRoutingCheck`.
- Two main classes are Java classes without the `Kt` suffix
  (`…hud.MenuCanvasBenchmark`, `…ui.SkijaGpuCheck`,
  `…camera.render.CameraRenderCheck`); copy each `mainClass` string as it is.
- Keep the comment `// Assertions run via the check tasks; this project does not use a test framework.`

**Verify**:

```bash
./gradlew check --dry-run --console=plain | grep "SKIPPED" | sort > build/check-tasks-after.txt
diff build/check-tasks-before.txt build/check-tasks-after.txt
```

→ `diff` prints nothing (identical task set).

### Step 4: Add standalone entry points for the hidden suites

Add a `main` at the bottom of each file:

| File | Add |
|---|---|
| `features/digest/DigestCheck.kt` | `fun main() { checkDigestActivities(); checkDigestRng(); checkDigestLifecycleAndNews() }` |
| `features/instances/dungeons/tracker/TrackerCheck.kt` | `fun main() = checkTracker()` |
| `features/general/auction/AuctionCheck.kt` | `fun main() = checkAuctions()` |
| `features/social/CosmeticsCheck.kt` | `fun main() = checkCosmetics()` |

(`DigestActivityCheck.kt` needs no `main`; its two functions are in the same
package as `DigestCheck.kt`.)

Register them in `build.gradle.kts`, not in `check`:

```kotlin
// Focused entry points for suites that `dungeonFriendsCheck` also runs; not in `check`, so nothing runs twice.
for ((name, main) in listOf(
    "digestCheck" to "me.mycellium.skymyce.features.digest.DigestCheckKt",
    "trackerCheck" to "me.mycellium.skymyce.features.instances.dungeons.tracker.TrackerCheckKt",
    "auctionCheck" to "me.mycellium.skymyce.features.general.auction.AuctionCheckKt",
    "cosmeticsCheck" to "me.mycellium.skymyce.features.social.CosmeticsCheckKt")) {
    registerCheck(name, main, inCheck = false) {
        // Some of these start Minecraft logging, which writes logs/ into the working directory.
        workingDir = layout.buildDirectory.dir(name).get().asFile
        doFirst { workingDir.mkdirs() }
    }
}
```

**Verify**: `./gradlew digestCheck trackerCheck auctionCheck cosmeticsCheck`
→ `BUILD SUCCESSFUL`.
**Verify**: repeat the `--dry-run` diff from step 3 → still prints nothing.

### Step 5: Document it

In `AGENTS.md`, section "Build and verification", replace the sentence
"Add coverage to the most relevant existing check or define a corresponding
task and wire it into `check`." with:

> Add coverage to the most relevant existing check, or register a new one
> with `registerCheck(name, mainClass, description)` in `build.gradle.kts`,
> which also wires it into `check`. Focused tasks exist for suites that
> `dungeonFriendsCheck` also runs: `digestCheck`, `trackerCheck`,
> `auctionCheck`, `cosmeticsCheck`.

**Verify**: `grep -c "registerCheck" AGENTS.md` → `1`.

### Step 6: Full check

**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

## Test plan

- The before/after `--dry-run` diff (steps 3 and 4) proves `check` runs the
  same tasks.
- `./gradlew check` proves they still pass.
- The four new tasks run on their own (step 4).

## Done criteria

- [ ] `diff build/check-tasks-before.txt build/check-tasks-after.txt` prints nothing
- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] `./gradlew digestCheck trackerCheck auctionCheck cosmeticsCheck` → `BUILD SUCCESSFUL`
- [ ] `grep -c "tasks.registering(JavaExec::class)" build.gradle.kts` prints `1` (only `featureList`)
- [ ] `grep -c "^tasks.check { dependsOn" build.gradle.kts` prints `2`
- [ ] `git status --short` lists only `build.gradle.kts`, the four test files, `AGENTS.md` and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- The before/after diff is not empty and you cannot see which registration
  caused it after one review pass.
- One of the four new tasks fails when run alone although
  `dungeonFriendsCheck` passes (the suite depends on state set up by an
  earlier suite in the same process). Remove that one task and its `main`,
  keep the rest, and report it.
- `registerCheck` does not compile where placed (for example
  `sourceSets.test` is not yet available at that point in the script). Move
  it directly above the first registration; if it still fails, stop.

## Maintenance notes

- New checks: one `registerCheck(...)` call. Use `inCheck = false` only for
  benchmarks, GPU-only checks and focused duplicates.
- If a hidden suite is later removed from `DungeonFriendsCheck.main`, flip its
  focused task to `inCheck = true` in the same change.
- Reviewer: compare task names before and after; a renamed task breaks
  documented commands such as `./gradlew dungeonChestProfitCheck`.
