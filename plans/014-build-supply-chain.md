# Plan 014: The release build pins its wrapper, scopes its repositories and avoids a floating plugin

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- build.gradle.kts gradle.properties gradle/wrapper/gradle-wrapper.properties .github/workflows/build.yml`
> If any of these changed since this plan was written, compare the "Current
> state" excerpts against the live files before proceeding; on a mismatch,
> treat it as a STOP condition.

## Status

- **Priority**: P3
- **Effort**: S (steps 1, 2, 5) to M (step 3)
- **Risk**: LOW
- **Depends on**: none (if plan 013 is also planned, do that one first; both edit `build.gradle.kts`, in different sections)
- **Category**: security
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

Sky-Myce releases are built and signed on the maintainer's machine, then
installed automatically by players' clients. Several libraries are bundled
*inside* the signed JAR. The build trusts more than it needs to:

- seven third-party Maven repositories are declared with no content filters,
  so any one of them may answer for any dependency group;
- the Gradle wrapper has no distribution checksum;
- the build plugin (Fabric Loom) is a `-SNAPSHOT`, which can change between
  two builds of the same commit and runs on the machine that holds the
  release signing key;
- the CI workflow's token has default permissions.

A substituted artifact from any of these would be bundled, signed with the
pinned key and pushed to players. Each step below removes one of those
openings; each is independent and can land on its own.

## Current state

`build.gradle.kts` lines 39–60:

```kotlin
repositories {
	// … template comments …
	// Hypixel API
	maven("https://repo.hypixel.net/repository/Hypixel/")
	maven("https://api.modrinth.com/maven")

	// Resourceful Config
	maven("https://maven.teamresourceful.com/repository/maven-public/")

	// Devauth
	maven("https://pkgs.dev.azure.com/djtheredstoner/DevAuth/_packaging/public/maven/v1")

	// owo lib
	maven("https://maven.wispforest.io")
	maven("https://jitpack.io")
    maven("https://keksuccino.github.io/maven/")
}
```

(Loom adds the Fabric, Mojang and Maven Central repositories by itself.)

Direct dependencies and their groups (`build.gradle.kts` lines 89–137):

| Group | Artifact(s) | Expected repository |
|---|---|---|
| `de.keksuccino` | `rinku-fabric` | `keksuccino.github.io/maven` |
| `io.github.humbleui` | `skija-*`, `types` | Maven Central |
| `net.hypixel` | `mod-api` | `repo.hypixel.net` |
| `tech.thatgravyboat` | `skyblock-api` | `maven.teamresourceful.com` |
| `maven.modrinth` | `skyblock-profile-viewer` | `api.modrinth.com/maven` |
| `com.teamresourceful.*` | `resourcefulconfig-…`, `resourcefulconfigkt-…` | `maven.teamresourceful.com` |
| `io.wispforest` | `owo-lib` | `maven.wispforest.io` |
| `me.djtheredstoner` | `DevAuth-fabric` | the Azure DevAuth feed |

This table is the starting point, **not verified against the network**;
transitive dependencies add groups that only a real resolution reveals.

`gradle/wrapper/gradle-wrapper.properties`:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.5.1-bin.zip
networkTimeout=10000
retries=0
retryBackOffMs=500
validateDistributionUrl=true
```

(no `distributionSha256Sum` line)

`gradle.properties` line 12: `loom_version=1.17-SNAPSHOT`. The plugin is
resolved in `settings.gradle.kts` from `https://maven.fabricmc.net/` with the
id `net.fabricmc.fabric-loom`.

`.github/workflows/build.yml` starts:

```yaml
name: build
on: [pull_request, push]

jobs:
  build:
```

(no `permissions:` block)

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works). This plan needs
network access.

| Purpose | Command | Expected on success |
|---|---|---|
| Build from fresh metadata | `./gradlew build --refresh-dependencies` | `BUILD SUCCESSFUL` |
| Normal build and checks | `./gradlew build` | `BUILD SUCCESSFUL` |
| Official wrapper checksum | `curl -sL https://services.gradle.org/distributions/gradle-9.5.1-bin.zip.sha256` | 64 hex characters |

`--refresh-dependencies` re-resolves everything and can take several minutes.

## Scope

**In scope**:
- `gradle/wrapper/gradle-wrapper.properties`
- `gradle.properties` — the `loom_version` line (and a comment)
- `build.gradle.kts` — the `repositories { }` block only
- `.github/workflows/build.yml` — add a `permissions` block only

**Out of scope**:
- Gradle dependency verification metadata (`verification-metadata.xml`) and
  lockfiles: a larger change, deferred.
- Pinning GitHub Actions to commit SHAs: CI holds no secrets and does not
  produce the signed release.
- Upgrading any dependency version, including Gradle itself.
- `settings.gradle.kts`.

## Git workflow

- Branch `advisor/014-build-supply-chain` from `main`.
- One commit per completed step, e.g.
  `build: verify the Gradle wrapper distribution checksum`,
  `build: scope third-party Maven repositories to their groups`,
  `ci: read-only token for the build workflow`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, release or deploy.

## Steps

### Step 1: Wrapper checksum

1. Fetch the official checksum:
   `curl -sL https://services.gradle.org/distributions/gradle-9.5.1-bin.zip.sha256`.
   It must be exactly 64 lowercase hex characters.
2. Add a line to `gradle/wrapper/gradle-wrapper.properties` directly after
   `distributionUrl=…`:
   `distributionSha256Sum=<that value>`
3. If the version in `distributionUrl` is no longer `9.5.1`, fetch the
   checksum for the version that is there instead.

**Verify**: `./gradlew --version` → prints `Gradle 9.5.1` and exits 0.
**Verify** (forces a real checksum comparison): run once with an empty Gradle
home, `GRADLE_USER_HOME="$(pwd)/build/wrapper-verify" ./gradlew --version`
→ downloads the distribution and exits 0. Then delete
`build/wrapper-verify`.

### Step 2: Read-only CI token

In `.github/workflows/build.yml`, add between the `on:` line and `jobs:`:

```yaml
permissions:
  contents: read
```

**Verify**: `grep -n -A1 "^permissions:" .github/workflows/build.yml` → shows
`contents: read`.

### Step 3: Scope each third-party repository to its groups

Rewrite each `maven("…")` line in the `repositories` block with a content
filter. Starting point:

```kotlin
repositories {
	maven("https://repo.hypixel.net/repository/Hypixel/") { content { includeGroup("net.hypixel") } }
	maven("https://api.modrinth.com/maven") { content { includeGroup("maven.modrinth") } }
	maven("https://maven.teamresourceful.com/repository/maven-public/") { content {
		includeGroupByRegex("com\\.teamresourceful(\\..*)?"); includeGroupByRegex("tech\\.thatgravyboat(\\..*)?") } }
	maven("https://pkgs.dev.azure.com/djtheredstoner/DevAuth/_packaging/public/maven/v1") { content { includeGroup("me.djtheredstoner") } }
	maven("https://maven.wispforest.io") { content { includeGroupByRegex("io\\.wispforest(\\..*)?") } }
	maven("https://jitpack.io") { content { includeGroupByRegex("com\\.github\\..*") } }
	maven("https://keksuccino.github.io/maven/") { content { includeGroup("de.keksuccino") } }
}
```

Keep the short `// Hypixel API` style comments; remove nothing else.

Then resolve from scratch: `./gradlew build --refresh-dependencies`.

If it fails with `Could not find <group>:<artifact>:<version>`:

1. Note the group.
2. Find which of the seven repositories serves it: for each repository URL,
   request `<repo-url>/<group with dots replaced by slashes>/<artifact>/maven-metadata.xml`
   with `curl -s -o /dev/null -w "%{http_code}\n" <url>`; the one answering
   `200` is the owner. (If none of the seven does, the artifact comes from
   Fabric, Mojang or Maven Central and the failure has another cause — STOP.)
3. Add `includeGroup("<group>")` to that repository's `content { }` block and
   run the build again.

Repeat at most **six** times.

**Verify**: `./gradlew build --refresh-dependencies` → `BUILD SUCCESSFUL`.

### Step 4: Drop jitpack if nothing needs it

Temporarily delete the jitpack line and run
`./gradlew build --refresh-dependencies`.

- `BUILD SUCCESSFUL` → keep it deleted.
- Any `Could not find` failure → restore the line exactly as written in
  step 3.

**Verify**: `./gradlew build` → `BUILD SUCCESSFUL` in the state you leave.

### Step 5: Pin Loom to a release if one exists

1. List published versions:
   `curl -s https://maven.fabricmc.net/net/fabricmc/fabric-loom/net.fabricmc.fabric-loom.gradle.plugin/maven-metadata.xml`
2. If the list contains a `1.17.x` version **without** `-SNAPSHOT`, set
   `loom_version=<highest such version>` in `gradle.properties` and run
   `./gradlew build --refresh-dependencies`.
   - `BUILD SUCCESSFUL` → keep it.
   - Failure → restore `1.17-SNAPSHOT`.
3. If there is no `1.17.x` release (or the pin failed), keep
   `1.17-SNAPSHOT` and add a comment line directly above it:
   `# No fixed Loom 1.17 release supports this Minecraft version yet (checked <YYYY-MM-DD>); pin it when one does.`

Do not move to a different minor version (1.16, 1.18).

**Verify**: `./gradlew build` → `BUILD SUCCESSFUL`.

## Test plan

No new tests. The gates are the builds: `./gradlew build` runs compilation and
every check (`build` depends on `check`), and `--refresh-dependencies` proves
the filters resolve from a clean state.

## Done criteria

- [ ] `grep -c "^distributionSha256Sum=[a-f0-9]\{64\}$" gradle/wrapper/gradle-wrapper.properties` prints `1`
- [ ] `grep -c "contents: read" .github/workflows/build.yml` prints `1`
- [ ] Every `maven(` line in the `repositories` block of `build.gradle.kts` has a `content {` filter: `sed -n '/^repositories {/,/^}/p' build.gradle.kts | grep "maven(" | grep -vc "content"` prints `0`
- [ ] `./gradlew build --refresh-dependencies` → `BUILD SUCCESSFUL`
- [ ] `gradle.properties` has either a non-SNAPSHOT `loom_version` or the dated comment from step 5
- [ ] `git status --short` lists only the four in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- The checksum fetched in step 1 is not 64 hex characters, or the fresh-home
  verification fails. Do not commit a checksum you could not verify.
- Step 3 still fails after six added groups. Revert the `repositories` block
  to its original form (`git checkout -- build.gradle.kts` only if that file
  has no other changes of yours; otherwise undo by hand), keep steps 1, 2 and
  5, and report the unresolved coordinates.
- A resolution failure names a group that none of the seven repositories
  serves.
- There is no network access. Steps 1, 3, 4 and 5 need it; do step 2 only and
  report.

## Maintenance notes

- Adding a dependency from a new group now fails with `Could not find …`
  until the group is added to the right repository's filter. That failure is
  the feature.
- Next step, deferred: Gradle dependency verification
  (`./gradlew --write-verification-metadata sha256 build`). Loom's own
  downloads make the first file large; judge it by whether dependency bumps
  stay manageable.
- Releases are built with `--offline` (see `relay/AGENTS.md`), which uses
  whatever SNAPSHOT is cached; a pinned Loom makes CI and release builds use
  the same plugin.
- Reviewer: check that no filter is broader than a vendor's own namespace,
  and that the jitpack decision in step 4 was tested, not assumed.
