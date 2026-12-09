# Plan 016: The update check works when the temp folder is not a canonical path

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat ea19016..HEAD -- src/test/kotlin/me/mycellium/skymyce/community/CommunityCheck.kt`
> If the file changed since this plan was written, compare the "Current
> state" excerpt against the live code before proceeding; on a mismatch,
> treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: plans/015-windows-ci-job.md (DONE)
- **Category**: tests
- **Planned at**: commit `ea19016`, 2026-11-10

## Why this matters

Plan 015 added a Windows CI job that runs `./gradlew communityCheck`. Its
first two runs failed at `CommunityCheck.kt:88`, the line that runs the
update helper in a fresh JVM and expects exit code 0. The same check passes on
Ubuntu and on the maintainer's Windows machine.

Cause (reproduced locally): the helper, `UpdateInstaller.install`, resolves
the `mods`, `staging`, `target` and `next` paths with `toRealPath()` and
requires the backup file's parent to equal the resolved staging folder. The
check builds its fixture under `Files.createTempDirectory(...)` without
resolving it. On the hosted Windows runner the temp folder is given in short
8.3 form (`C:\Users\RUNNER~1\...`), so the resolved staging path differs from
the backup path's parent and the helper refuses the plan. The same happens
when the temp folder is reached through a junction or symlink.

The game is not affected: the code that builds the real plan resolves the
staging folder first and derives the backup path from it
(`src/main/kotlin/me/mycellium/skymyce/community/CommunityUpdates.kt`, about
lines 234–268: `val staging = directory.toRealPath()` …
`setProperty("backup", staging.resolve(…).toString())`). Only the check's
fixture is wrong, and that keeps the new CI job red.

## Current state

`src/test/kotlin/me/mycellium/skymyce/community/CommunityCheck.kt`, about line 57:

```kotlin
    val root = Files.createTempDirectory("sky-myce-community-check-")
```

Everything the update part of the check uses (`mods`, `staging`, `target`,
`next`, `backup`, the helper JAR, `root.resolve("restart")`) is derived from
`root`. Line 88 is:

```kotlin
    check(process.waitFor(10, TimeUnit.SECONDS) && process.exitValue() == 0)
```

`src/main/java/me/mycellium/skymyce/community/update/UpdateInstaller.java`,
lines 45–51 (do not change):

```java
        Path mods = Path.of(plan.getProperty("mods")).toRealPath();
        Path staging = Path.of(plan.getProperty("staging")).toRealPath();
        …
        Path target = Path.of(plan.getProperty("target")).toRealPath();
        Path next = Path.of(plan.getProperty("next")).toRealPath();
        Path backup = Path.of(plan.getProperty("backup")).toAbsolutePath().normalize();
        if (!target.getParent().equals(mods) || … || !backup.getParent().equals(staging) || Files.exists(backup)) throw new IllegalArgumentException(…);
```

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| The check | `./gradlew communityCheck` | `BUILD SUCCESSFUL`, prints `Community checks passed` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**: `src/test/kotlin/me/mycellium/skymyce/community/CommunityCheck.kt` (one line)

**Out of scope**: `UpdateInstaller.java`, `GameRestart.java`,
`CommunityUpdates.kt` — the updater's strict path checks are correct and must
not be loosened. `.github/workflows/build.yml`.

## Git workflow

- Branch `advisor/016-community-check-real-temp-path`.
- One commit: `test(community): build the update fixture under the temp folder's real path so the check passes on runners with short or linked temp paths`.
- No AI attribution or co-author trailers. Do NOT push, bump the version or release.

## Steps

### Step 1: Reproduce the failure (Windows, Git Bash)

```bash
mkdir -p build/realtmp
cmd //c "mklink /J $(cygpath -w "$PWD/build/jtmp") $(cygpath -w "$PWD/build/realtmp")"
JAVA_TOOL_OPTIONS="-Djava.io.tmpdir=$(cygpath -w "$PWD/build/jtmp")" ./gradlew communityCheck --rerun-tasks
```

**Verify**: the last command ends in `BUILD FAILED` with
`IllegalStateException: Check failed.` at `CommunityCheck.kt:88`.
(Run `./gradlew communityCheck` once without the variable first if the
project has not been compiled yet; it must pass.)

### Step 2: Resolve the fixture root

Change the line to:

```kotlin
    // The helper compares real paths; a temp folder given as a short (8.3) or linked path must not make the fixture differ.
    val root = Files.createTempDirectory("sky-myce-community-check-").toRealPath()
```

### Step 3: Verify both ways

**Verify**: the junction command from step 1 again → `BUILD SUCCESSFUL` and
`Community checks passed`.
**Verify**: `./gradlew communityCheck --rerun-tasks` (no variable) → `BUILD SUCCESSFUL`.
**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

### Step 4: Clean up

`cmd //c "rmdir $(cygpath -w "$PWD/build/jtmp")"` (removes only the junction),
then `rm -rf build/realtmp`.

**Verify**: `git status --short` lists only `CommunityCheck.kt`.

## Test plan

The check itself is the test. Step 1 proves the failure, step 3 proves the
fix under the same condition and under the normal one.

## Done criteria

- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] The junction run in step 3 passed
- [ ] `grep -c "createTempDirectory(\"sky-myce-community-check-\").toRealPath()" src/test/kotlin/me/mycellium/skymyce/community/CommunityCheck.kt` prints `1`
- [ ] `git status --short` lists only that file (plus `plans/README.md` if you maintain it)

## STOP conditions

- Step 1 does not fail (the reproduction does not work on this machine):
  stop and report; do not change the code on a guess.
- After step 2 the junction run still fails. Report the file and line; do not
  touch the updater.
- The junction cannot be created (not Windows, or `mklink` refused).

## Maintenance notes

- After the next push, check that the `windows-update-check` CI job is green.
  If it fails at a different line, that is a new finding; read the log first.
- Any new fixture for the updater should derive its paths from a resolved
  root, as the game code does.
