# Plan 011: One invalid entry no longer wipes the whole Daily Digest state

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- src/main/kotlin/me/mycellium/skymyce/features/digest/DailyDigest.kt src/test/kotlin/me/mycellium/skymyce/features/digest/DigestCheck.kt`
> If either file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: M
- **Risk**: MED
- **Depends on**: none
- **Category**: bug
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

Sky-Myce is a client-side Minecraft mod. Its Daily Digest feature saves
per-profile daily tasks, a recent RNG-drop list and a news cache to
`daily_digest.json`. On load the whole file is validated in one pass; a single
entry that fails any rule makes the entire file load as empty.

The rules depend on things that change between releases: the RNG list is
checked against an in-code drop catalog, and news links against an allowlist
of trusted hosts. Renaming one catalog item or tightening the allowlist
therefore erases every user's saved digest on the next start. The code
already contains one hand-written shim for exactly this kind of breakage
(adding a missing `links` field to old news items).

After this plan, loading drops only the entries that fail validation and
keeps the rest. Saving stays strict.

## Current state

File: `src/main/kotlin/me/mycellium/skymyce/features/digest/DailyDigest.kt`.

Data classes (lines 532–535; `DigestNewsState` / `DigestNewsItem` are in
`DigestSources.kt:364-368`):

```kotlin
data class DigestProfileState(val tasks: List<DailyTask> = emptyList(), val history: List<DigestRngEntry> = emptyList())
data class DigestSavedState(val version: Int = 1, val lastOpened: Map<String, String> = emptyMap(),
                           val profiles: Map<String, DigestProfileState> = emptyMap(),
                           val news: Map<String, DigestNewsState> = emptyMap(), val global: GlobalDigest? = null)
// DigestSources.kt
data class DigestNewsState(val items: List<DigestNewsItem> = emptyList(), val fetchedAt: Long = 0, …)
```

Store (lines 538–559):

```kotlin
class DigestStateStore(private val file: Path) {
    private val gson = Gson()
    var recovered = false
        private set

    fun load(): DigestSavedState = try {
        if (!Files.exists(file)) DigestSavedState() else {
            require(Files.size(file) <= 8 * 1024 * 1024)
            val json = Files.newBufferedReader(file).use { JsonParser.parseReader(it).asJsonObject }
            require(json.get("version")?.asInt == 1)
            // Retired news must not invalidate otherwise valid local profiles/history or become normal news.
            json.getAsJsonObject("news")?.remove("alpha")
            json.getAsJsonObject("news")?.entrySet()?.forEach { (_, news) -> … add missing "links" … }
            gson.fromJson(json, DigestSavedState::class.java).also(::validate)
        }
    } catch (_: Exception) {
        recovered = true
        DigestSavedState()
    }
```

`save()` (lines 561–574) calls `validate(state)` first and, when `recovered`
is true and the file exists, copies the old file to
`<name>.corrupt-<timestamp>` before overwriting, then clears `recovered`.

`validate()` (lines 576–611), the parts that are per-entry:

```kotlin
        state.profiles.forEach { (key, profile) ->
            require(key.length in 1..128 && key.none(Char::isISOControl))
            require(requireNotNull(profile.tasks).size <= 6 && requireNotNull(profile.history).size <= 530)
            profile.tasks.forEach { task ->
                require(requireNotNull(task.id).length in 1..32 && requireNotNull(task.title).length <= 100)
                require(task.state in DailyState.entries && requireNotNull(task.detail).length <= 1000 && requireNotNull(task.source).length <= 200)
                require(task.updatedAt >= 0 && task.readyAt >= 0 && task.progress >= 0 && task.total in 0..100)
                require(requireNotNull(task.slots).size <= 7)
                task.slots.forEach { require(it.index in 0..7 && requireNotNull(it.item).length <= 160 && it.state in DailyState.entries && it.readyAt >= 0) }
            }
            profile.history.forEach { require(validDigestRng(it, Long.MAX_VALUE / 2)) }
        }
        require(requireNotNull(state.news).size <= NewsSource.entries.size)
        state.news.forEach { (source, news) ->
            require(source in NewsSource.entries.map { it.wire } && news.fetchedAt >= 0 && news.retryAt >= 0)
            require(requireNotNull(news.items).size <= 8)
            news.items.forEach { item ->
                require(item.source.wire == source && requireNotNull(item.id).length in 1..80 && requireNotNull(item.title).length in 1..160)
                require(requireNotNull(item.content).length <= 2500 && item.publishedAt > 0 && (item.url == null || safeDigestNewsUrl(item.url, item.source) != null))
                require(item.thumbnailUrl == null || item.source == NewsSource.DERAILIOUS && safeDigestVideoUrl(item.thumbnailUrl, true) != null)
                require(requireNotNull(item.links).size <= 8 && item.links.distinct().size == item.links.size)
                require(item.links.sumOf { it.length } <= 1024)
                require(item.links.all { BrowserLinks.trusted(it) != null })
            }
        }
```

Note the `requireNotNull(...)` calls: Gson can leave Kotlin non-null fields
`null` when the JSON lacks them, so loaded objects may contain nulls the type
system does not show.

The status line that uses `recovered` (`DailyDigest.kt:128`):
`storageStatus = if (store.recovered) "Recovered damaged local cache; original will be preserved" else ""`.

Existing test of the store,
`src/test/kotlin/me/mycellium/skymyce/features/digest/DigestCheck.kt`
(about lines 234–263; the function `checkDigestLifecycleAndNews()`):

```kotlin
        val entry = DigestRngEntry("a".repeat(32), "NECRON_HANDLE", "dungeon", 900000, "Player")
        …
        val state = DigestSavedState(lastOpened = mapOf(account to day.toString()),
            profiles = mapOf(mainProfile to DigestProfileState(history = history.entries)),
            news = mapOf("game" to news.state(NewsSource.GAME)))
        store.save(state)
        check(store.load() == state)
        …
        Files.writeString(file, "{ damaged")
        check(store.load() == DigestSavedState() && store.recovered)
        store.save(state)
        check(store.load() == state && !store.recovered)
        check(Files.list(directory).use { files -> files.anyMatch { it.fileName.toString().startsWith("state.json.corrupt-") } })
```

`"DIRT"` is used in the same test as an item name the catalog rejects
(`check(!history.add(entry.copy(id = "b".repeat(32), item = "DIRT"), 100, now))`).

These digest checks are run by the Gradle task `dungeonFriendsCheck` (its
`main` calls `checkDigestLifecycleAndNews()`).

The project guide (`AGENTS.md`) asks features to "fail safely on malformed or
unavailable external/game data".

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Focused check | `./gradlew dungeonFriendsCheck` | `BUILD SUCCESSFUL` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**:
- `src/main/kotlin/me/mycellium/skymyce/features/digest/DailyDigest.kt` — `DigestStateStore` only
- `src/test/kotlin/me/mycellium/skymyce/features/digest/DigestCheck.kt`

**Out of scope**:
- `validate()`'s rules and limits: do not loosen any of them. `save()` keeps
  calling `validate()` unchanged, so nothing invalid is ever written.
- Whole-file problems (unparseable JSON, wrong `version`, file over 8 MB, a
  list over its size limit, a null map): these keep today's behaviour — load
  as empty and set `recovered`.
- `DigestSources.kt`, the RNG catalog, `BrowserLinks`.

## Git workflow

- Branch `advisor/011-digest-state-recovery` from `main`.
- One commit, e.g. `fix(digest): a saved entry that no longer validates is dropped on load instead of discarding the whole Daily Digest state`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, bump the version, release or deploy.

## Steps

### Step 1: Turn the per-entry rules into reusable functions (no behaviour change)

Inside `DigestStateStore`, move the bodies of the two inner `forEach` blocks
into private functions and call them from `validate()`:

```kotlin
    private fun requireTask(task: DailyTask) {
        require(requireNotNull(task.id).length in 1..32 && requireNotNull(task.title).length <= 100)
        … the remaining task lines exactly as they are today …
    }
    private fun requireNewsItem(source: String, item: DigestNewsItem) {
        require(item.source.wire == source && requireNotNull(item.id).length in 1..80 && requireNotNull(item.title).length in 1..160)
        … the remaining item lines exactly as they are today …
    }
```

`validate()` then has `profile.tasks.forEach(::requireTask)` and
`news.items.forEach { requireNewsItem(source, it) }`. Copy the conditions
character for character.

**Verify**: `./gradlew dungeonFriendsCheck` → `BUILD SUCCESSFUL` (same
behaviour, existing checks pass).

### Step 2: Repair on load

Add to `DigestStateStore`:

```kotlin
    /** Drops entries that no longer validate (a renamed catalog item, a link host no longer trusted) and keeps the rest. */
    private fun repair(state: DigestSavedState): DigestSavedState {
        fun <T> List<T>.valid(rule: (T) -> Unit) = filter { entry -> runCatching { rule(entry) }.isSuccess }
        return state.copy(
            profiles = state.profiles.mapValues { (_, profile) -> profile.copy(
                tasks = profile.tasks.valid(::requireTask),
                history = profile.history.valid { require(validDigestRng(it, Long.MAX_VALUE / 2)) }) },
            news = state.news.mapValues { (source, news) -> news.copy(items = news.items.valid { requireNewsItem(source, it) }) })
    }
```

In `load()`, replace
`gson.fromJson(json, DigestSavedState::class.java).also(::validate)` with:

```kotlin
            val parsed = gson.fromJson(json, DigestSavedState::class.java)
            val repaired = repair(parsed)
            validate(repaired)
            // Keep the original file (save() copies it aside) when anything had to be dropped.
            if (repaired != parsed) recovered = true
            repaired
```

If a map or list is `null` at runtime (Gson), `repair` throws, the existing
`catch` runs, and the file loads as empty with `recovered = true` — today's
behaviour for a damaged file. That is intended; do not add null handling.

**Verify**: `./gradlew dungeonFriendsCheck` → `BUILD SUCCESSFUL`.

### Step 3: Add the regression check

In `DigestCheck.kt`, in the block shown under "Current state", after the line
`check(Files.list(directory).use { … "state.json.corrupt-" … })`, add:

```kotlin
        // One entry the catalog no longer accepts must not cost the rest of the saved state.
        val stale = com.google.gson.Gson().toJsonTree(state).asJsonObject
        stale.getAsJsonObject("profiles").getAsJsonObject(mainProfile).getAsJsonArray("history")
            .add(com.google.gson.Gson().toJsonTree(entry.copy(id = "c".repeat(32), item = "DIRT")))
        Files.writeString(file, stale.toString())
        val partial = DigestStateStore(file)
        check(partial.load() == state && partial.recovered) { "A single invalid RNG entry discarded the saved digest" }
        val before = Files.list(directory).use { it.count() }
        partial.save(partial.load())
        check(Files.list(directory).use { it.count() } > before) { "The original file was not preserved before rewriting" }
        check(DigestStateStore(file).let { it.load() == state && !it.recovered })
```

`mainProfile`, `state`, `entry`, `file` and `directory` are existing local
variables in that block. If the profile key contains characters that make
`getAsJsonObject(mainProfile)` fail, look up the single entry of
`stale.getAsJsonObject("profiles")` instead.

**Verify**: `./gradlew dungeonFriendsCheck` → `BUILD SUCCESSFUL`.

To prove the check tests the fix: temporarily change `repair(parsed)` to
`parsed` in `load()`, run `./gradlew dungeonFriendsCheck`, confirm it now
**fails** with "A single invalid RNG entry discarded the saved digest", then
restore the line and confirm it passes again.

### Step 4: Full check

**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

## Test plan

- New check (step 3): a saved state with one invalid RNG entry loads as the
  same state minus that entry, sets `recovered`, preserves the original file
  on the next save, and loads cleanly afterwards.
- Existing checks in the same block still pass: clean round trip, retired
  news removal, fully damaged file loads as empty.

## Done criteria

- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] `grep -c "private fun repair" src/main/kotlin/me/mycellium/skymyce/features/digest/DailyDigest.kt` prints `1`
- [ ] `grep -c "A single invalid RNG entry" src/test/kotlin/me/mycellium/skymyce/features/digest/DigestCheck.kt` prints `1`
- [ ] `git status --short` lists only the two in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- `validate()` no longer contains the per-task and per-item `require` blocks
  shown above.
- After step 1 (a pure move) any existing check fails.
- The mutation test in step 3 does **not** fail when `repair` is bypassed
  (the new check is not exercising the fix).
- `DigestSavedState`, `DigestProfileState` or `DigestNewsState` are no longer
  data classes with the fields shown (the `copy(...)` calls would not compile).

## Maintenance notes

- The status line "Recovered damaged local cache; original will be preserved"
  now also appears after a partial repair. That wording is still true.
- When adding a field to a saved entry, give it a default and keep its rule
  inside `requireTask` / `requireNewsItem` so old files degrade per entry.
- Size limits (6 tasks, 530 history entries, 8 news items) still reset the
  whole file when exceeded; truncating instead would be a separate decision.
- Reviewer: confirm `save()` still calls `validate()` on the full state.
