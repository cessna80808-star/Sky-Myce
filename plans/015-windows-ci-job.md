# Plan 015: CI runs the update and restart checks on Windows

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- .github/workflows/build.yml build.gradle.kts`
> If `build.yml` changed since this plan was written, compare the "Current
> state" excerpt against the live file before proceeding; on a mismatch,
> treat it as a STOP condition. (For `build.gradle.kts` only the existence of
> the `communityCheck` task matters.)

## Status

- **Priority**: P3
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none (plan 014 also edits `build.yml`; do them one after the other)
- **Category**: dx
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

Sky-Myce is a Minecraft mod that updates itself: a helper process replaces
the mod JAR while the game restarts. The code has Windows-only branches for
exactly the parts where Windows differs — `javaw.exe`, the command-line
length limit, and retrying while the old JAR's file handle is still held
(`src/main/java/me/mycellium/skymyce/community/update/GameRestart.java`,
`UpdateInstaller.java`). The check that exercises this path
(`communityCheck`) runs a real `UpdateInstaller` subprocess, but CI runs only
on Ubuntu. Most players are on Windows, so a regression in those branches
would leave them stuck on an old version, unnoticed by CI.

## Current state

`.github/workflows/build.yml` (whole file, 51 lines; the first job is shown):

```yaml
name: build
on: [pull_request, push]

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - name: checkout repository
        uses: actions/checkout@v6
      - name: validate gradle wrapper
        uses: gradle/actions/wrapper-validation@v6
      - name: setup jdk
        uses: actions/setup-java@v5
        with:
          java-version: '25'
          distribution: 'microsoft'
      - name: make gradle wrapper executable
        run: chmod +x ./gradlew
      - name: install Skija native dependencies
        run: |
          sudo apt-get update
          sudo apt-get install --no-install-recommends -y libegl1 libgl1 libfontconfig1
      - name: build
        run: ./gradlew build
      - name: capture build artifacts
        uses: actions/upload-artifact@v7
        with:
          name: Artifacts
          path: build/libs/
  community-services:
    runs-on: ubuntu-24.04
    …
```

The Gradle task (`build.gradle.kts` lines 238–243):

```kotlin
val communityCheck by tasks.registering(JavaExec::class) {
    group = "verification"
    dependsOn(tasks.testClasses)
    classpath = sourceSets.test.get().runtimeClasspath
    mainClass = "me.mycellium.skymyce.community.CommunityCheckKt"
}
```

(If plan 013 has landed, the same task is registered through
`registerCheck("communityCheck", …)`; the task name is unchanged.)

`communityCheck` needs only the compiled test classes: no Skija native
libraries and no display.

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Run the check locally | `./gradlew communityCheck` | `BUILD SUCCESSFUL` |
| Validate YAML | `python -c "import yaml,sys; yaml.safe_load(open('.github/workflows/build.yml')); print('ok')"` | `ok` |

If Python or PyYAML is unavailable, use
`node -e "require('fs').readFileSync('.github/workflows/build.yml','utf8').split('\n').forEach((l,i)=>{if(/\t/.test(l))throw new Error('tab on line '+(i+1))});console.log('ok')"`
(a tab check only) and say in your report that full YAML validation was not
run.

## Scope

**In scope**:
- `.github/workflows/build.yml` — add one job

**Out of scope**:
- The existing `build` and `community-services` jobs.
- Running the whole `check` on Windows (slower; `skijaRendererCheck` would
  need its own investigation there).
- Gradle caching actions; the existing job does not use them either.

## Git workflow

- Branch `advisor/015-windows-ci-job` from `main`.
- One commit, e.g. `ci: run the update and restart checks on Windows`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push; the operator pushes and watches the first run.

## Steps

### Step 1: Confirm the task exists and passes locally

**Verify**: `./gradlew communityCheck` → `BUILD SUCCESSFUL`.

### Step 2: Add the job

Append to `.github/workflows/build.yml`, at the same indentation as the
`build:` job (two spaces), after the last job:

```yaml
  windows-update-check:
    # The self-updater's file-replacement and restart paths differ on Windows.
    runs-on: windows-latest
    steps:
      - name: checkout repository
        uses: actions/checkout@v6
      - name: setup jdk
        uses: actions/setup-java@v5
        with:
          java-version: '25'
          distribution: 'microsoft'
      - name: update and restart checks
        run: ./gradlew.bat communityCheck
```

Use spaces only, no tabs. Use the same action versions as the existing jobs;
if the file's versions differ from `@v6` / `@v5` when you read it, copy the
file's.

**Verify**: the YAML validation command → `ok`.
**Verify**: `grep -c "windows-update-check" .github/workflows/build.yml` → `1`.
**Verify**: `grep -c "runs-on:" .github/workflows/build.yml` → `3`.

## Test plan

- Local: `./gradlew communityCheck` passes (step 1).
- The job itself can only be proven by a push. The operator checks that the
  first run of `windows-update-check` is green (see Maintenance notes).

## Done criteria

- [ ] `./gradlew communityCheck` → `BUILD SUCCESSFUL`
- [ ] YAML validation prints `ok`
- [ ] `grep -c "gradlew.bat communityCheck" .github/workflows/build.yml` prints `1`
- [ ] `git status --short` lists only `.github/workflows/build.yml` and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated (set it to `DONE (first CI run pending)`)

## STOP conditions

- `./gradlew communityCheck` fails locally before you change anything.
- The `communityCheck` task no longer exists (`./gradlew tasks --all | grep communityCheck` is empty).
- The workflow file no longer has the structure shown (for example the jobs
  were moved to a reusable workflow).

## Maintenance notes

- After the operator pushes: if the Windows job fails while the Ubuntu build
  passes, that is the signal this plan was written to produce — a real
  platform difference or a runner assumption in the check. Read the log
  before changing the check.
- The first Windows run downloads and remaps Minecraft and can take ten
  minutes or more; Windows runner minutes are billed at a higher rate on
  private repositories.
- If the cost is unwelcome, restrict the job with
  `if: github.event_name == 'push'` or a `paths:` filter on
  `src/main/java/me/mycellium/skymyce/community/**` and
  `src/main/kotlin/me/mycellium/skymyce/community/**`.
