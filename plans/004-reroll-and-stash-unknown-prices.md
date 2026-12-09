# Plan 004: Safe Kismet Reroll and Stash Helper treat an unknown price as unknown

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChests.kt src/main/kotlin/me/mycellium/skymyce/features/general/StashHelper.kt src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChestProfitCheck.kt`
> If any of these changed since this plan was written, compare the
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

Sky-Myce is a client-side Minecraft mod for Hypixel SkyBlock. Two features
cancel the player's clicks based on item prices:

- **Safe Kismet Reroll** (on by default) should stop the player from rerolling
  a dungeon reward chest that holds a valuable item. Today it reads values
  from a map that is only filled when a *different* setting, the chest profit
  overlay, is on. With the overlay off it protects nothing. And a price that
  could not be looked up counts as 0, so an unpriced rare item is never
  protected.
- **Stash Helper** (on by default) marks low-value stash items red and blocks
  clicks on them. An item whose price is not known is treated as worth 0, so
  it is marked worthless and blocked.

The repository's developer guide (`AGENTS.md`) states the rule this plan
enforces: "Distinguish an unknown price from a valid zero value when safety
decisions depend on lookup completeness."

## Current state

### Reroll guard

File: `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChests.kt`.

```kotlin
object DungeonChestOverlay : SkyMyceModule() {
    private val rerollThreshold
        get() = DungeonsConfig.safeRerollThreshold * 1_000_000
    …
    private var items: Map<Slot, ChestOverlayItem>? = emptyMap()
    private var clickedTimestamp = 0L
    …
    @Subscription
    fun onChestInit(event: ContainerInitializedEvent) {
        if (!DungeonsConfig.dungeonChestProfit) return          // overlay off → items never filled
        …
            val value = id.getPrice(DungeonTrackerConfig.bazaarPriceType, DungeonTrackerConfig.auctionPriceType)   // unknown → 0.0
        …
    }

    @Subscription
    fun onChestReroll(event: DungeonChestRerollEvent) {
        if (!DungeonsConfig.safeReroll) return
        if (MC.instance.hasControlDown()) return
        if (items != null) {
            for ((_, overlay) in items) {
                if (overlay.totalValue >= rerollThreshold) {
                    clickedTimestamp = System.currentTimeMillis()
                    event.cancel()
                }
            }
        }
    }
```

The event already carries the chest contents
(`src/main/kotlin/me/mycellium/skymyce/api/events/Events.kt:22-28`):

```kotlin
data class DungeonChestRerollEvent(
    val floor: DungeonFloor,
    val chest: DungeonChest,
    val contents: Map<SkyBlockId, Int>,
    val slots: List<Slot>,
    val observation: String = java.util.UUID.randomUUID().toString()
): CancellableSkyBlockEvent()
```

Price helpers (`src/main/kotlin/me/mycellium/skymyce/utils/ItemUtils.kt`):
`SkyBlockId.getPrice(bazaar, auction): Double` returns `0.0` when unknown;
`SkyBlockId.getPriceOrNull(bazaar, auction): Double?` returns `null` when
unknown. Both are already imported in `DungeonChests.kt`.

The same file has a pure, testable calculator used for a sibling feature —
follow its shape:

```kotlin
object DungeonChestProfitCalculator {
    …
    fun <T : Any> calculate(chestCost: Long?, rewards: Map<T, Int>, priceOf: (T) -> Double?): Result { … }

    fun blocks(profit: Double, lossThreshold: Double): Boolean =
        profit.isFinite() && lossThreshold.isFinite() && lossThreshold >= 0.0 && profit < -lossThreshold
}
```

`DungeonChestProfitCalculator` is a plain `object` (not a `SkyMyceModule`), so
checks can call it without a running game. Its check file is
`src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChestProfitCheck.kt`,
with one function `checkDungeonChestProfit()` full of `check(…)` lines and a
final `println`. Gradle task: `dungeonChestProfitCheck`.

User messages are shown with `displayModMessage(String)` from
`me.mycellium.skymyce.utils.Utils` (prefixes the mod name). Holding CTRL is
the existing override for both features.

### Stash Helper

File: `src/main/kotlin/me/mycellium/skymyce/features/general/StashHelper.kt`
(lines 35–43):

```kotlin
        for (slot in event.containerSlots) {
            if (slot.container is Inventory) continue
            val id = slot.item.getSkyBlockId() ?: continue
            val count = materialRegex.find(slot.item.hoverName.stripped)?.groupValues[2]?.toIntOrNull() ?: 1
            val value = Pricing.getPrice(id.bazaarId)
            if ((value * count) < (StashHelperConfig.stashValueThreshold * 1_000_000)) {
                worthlessItems?.add(slot)
            }
        }
```

`Pricing` is a library class (`tech.thatgravyboat.skyblockapi…pricing.Pricing`).
What it returns for a missing price was not verified; this plan replaces the
call with the project helper, whose behaviour is known.

## Commands you will need

Gradle needs Java 25 (`java -version`). If the default Java is older, set
`JAVA_HOME` to a JDK 25 first (IntelliJ's bundled JBR works).

| Purpose | Command | Expected on success |
|---|---|---|
| Focused check | `./gradlew dungeonChestProfitCheck` | `BUILD SUCCESSFUL` |
| Everything | `./gradlew check` | `BUILD SUCCESSFUL` |

## Scope

**In scope**:
- `src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChests.kt`
- `src/main/kotlin/me/mycellium/skymyce/features/general/StashHelper.kt`
- `src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChestProfitCheck.kt`

**Out of scope**:
- `src/main/kotlin/me/mycellium/skymyce/api/DungeonApi.kt`. Note for the
  record: it posts the reroll event only when the dungeon floor is known
  (`val floor = chestFloor ?: return`), so an unknown floor still skips the
  guard. Fixing that changes an event used by the tracker; it is deferred.
- `DungeonChestProtection` (the negative-profit guard for *opening* chests):
  it already handles unknown prices on purpose by allowing the click.
- Config files, the overlay rendering (`onRender`, `onChestInit`).

## Git workflow

- Branch `advisor/004-reroll-and-stash-prices` from `main`.
- One commit, e.g. `fix(dungeons): Safe Kismet Reroll works with the profit overlay off and blocks when a reward has no known price; fix(stash): unpriced items are not marked worthless`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, bump the version, release or deploy.

## Steps

### Step 1: Add a pure reroll decision to `DungeonChestProfitCalculator`

Inside `object DungeonChestProfitCalculator`:

```kotlin
    enum class RerollVerdict { ALLOW, VALUABLE, UNKNOWN_PRICE }

    /** A reroll destroys the current rewards, so a reward that cannot be valued blocks it just like a valuable one. */
    fun <T : Any> rerollVerdict(contents: Map<T, Int>, threshold: Double, priceOf: (T) -> Double?): RerollVerdict {
        if (contents.isEmpty() || !threshold.isFinite()) return RerollVerdict.UNKNOWN_PRICE
        var unknown = false
        for ((reward, count) in contents) {
            val unitPrice = priceOf(reward)?.takeIf { it.isFinite() && it > 0.0 }
            if (unitPrice == null) unknown = true
            else if (unitPrice * count >= threshold) return RerollVerdict.VALUABLE
        }
        return if (unknown) RerollVerdict.UNKNOWN_PRICE else RerollVerdict.ALLOW
    }
```

**Verify**: `./gradlew dungeonChestProfitCheck` → `BUILD SUCCESSFUL` (it
compiles; behaviour is checked in step 3).

### Step 2: Use it in `onChestReroll`

Replace the body of `DungeonChestOverlay.onChestReroll` after the two early
returns with a decision that does not depend on `items`:

```kotlin
        val verdict = DungeonChestProfitCalculator.rerollVerdict(event.contents, rerollThreshold.toDouble()) { id ->
            id.getPriceOrNull(DungeonTrackerConfig.bazaarPriceType, DungeonTrackerConfig.auctionPriceType)
        }
        if (verdict == DungeonChestProfitCalculator.RerollVerdict.ALLOW) return
        clickedTimestamp = System.currentTimeMillis()
        event.cancel()
        displayModMessage(if (verdict == DungeonChestProfitCalculator.RerollVerdict.VALUABLE)
            "§cReroll blocked: this chest holds a reward worth at least ${DungeonsConfig.safeRerollThreshold}M. §7Hold CTRL to reroll anyway."
        else "§cReroll blocked: a reward has no known price yet. §7Hold CTRL to reroll anyway.")
```

Add the import `me.mycellium.skymyce.utils.Utils.displayModMessage`. Check the
type of `DungeonsConfig.safeRerollThreshold` (it is declared with `int(5)` in
`config/instances/dungeons/DungeonsConfig.kt:70`); `rerollThreshold` is
therefore an `Int`, hence `.toDouble()`.

Do not touch `onChestInit` or `onRender`.

**Verify**: `./gradlew dungeonChestProfitCheck` → `BUILD SUCCESSFUL`.
**Verify**: `grep -n "for ((_, overlay) in items)" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChests.kt`
→ no matches.

### Step 3: Add reroll cases to the check

In `DungeonChestProfitCheck.kt`, inside `checkDungeonChestProfit()` before the
final `println`, add:

```kotlin
    val allow = DungeonChestProfitCalculator.RerollVerdict.ALLOW
    val valuable = DungeonChestProfitCalculator.RerollVerdict.VALUABLE
    val unknownPrice = DungeonChestProfitCalculator.RerollVerdict.UNKNOWN_PRICE
    check(DungeonChestProfitCalculator.rerollVerdict(mapOf("A" to 2, "B" to 1), 5_000_000.0, prices::get) == allow)
    check(DungeonChestProfitCalculator.rerollVerdict(mapOf("A" to 2, "B" to 10), 5_000_000.0, prices::get) == valuable)   // 10 × 500k
    check(DungeonChestProfitCalculator.rerollVerdict(mapOf("B" to 1), 500_000.0, prices::get) == valuable)                // exactly at the threshold
    check(DungeonChestProfitCalculator.rerollVerdict(mapOf("A" to 1, "unknown" to 1), 5_000_000.0, prices::get) == unknownPrice)
    check(DungeonChestProfitCalculator.rerollVerdict(mapOf("B" to 10, "unknown" to 1), 5_000_000.0, prices::get) == valuable) // a known valuable item wins
    check(DungeonChestProfitCalculator.rerollVerdict(mapOf("A" to 1), 5_000_000.0) { 0.0 } == unknownPrice)               // zero is not a price
    check(DungeonChestProfitCalculator.rerollVerdict(emptyMap<String, Int>(), 5_000_000.0, prices::get) == unknownPrice)
```

`prices` is the map already defined at the top of that function:
`mapOf("A" to 200_000.0, "B" to 500_000.0)`. Update the final `println` text
to mention "reroll verdicts".

**Verify**: `./gradlew dungeonChestProfitCheck` → `BUILD SUCCESSFUL` and the
printed line mentions reroll verdicts.

### Step 4: Stash Helper leaves unpriced items alone

In `StashHelper.kt` replace the price line and keep the rest of the loop:

```kotlin
            val value = id.getPriceOrNull(DungeonTrackerConfig.bazaarPriceType, DungeonTrackerConfig.auctionPriceType) ?: continue
```

Add imports `me.mycellium.skymyce.config.instances.dungeons.DungeonTrackerConfig`
and `me.mycellium.skymyce.utils.ItemUtils.getPriceOrNull`; remove the now
unused `Pricing` import. (`DungeonTrackerConfig.bazaarPriceType` /
`auctionPriceType` are the project's only configured price types; the chest
features in step 2 use the same pair.)

**Verify**: `grep -n "Pricing" src/main/kotlin/me/mycellium/skymyce/features/general/StashHelper.kt`
→ no matches.

### Step 5: Full check

**Verify**: `./gradlew check` → `BUILD SUCCESSFUL`.

## Test plan

- New cases in `DungeonChestProfitCheck.kt` (step 3): allow, valuable by
  count, exactly at threshold, unknown price, valuable beats unknown, zero
  price counts as unknown, empty contents.
- Stash Helper's change is one expression in game-facing code and has no pure
  seam; its gate is the grep in step 4 plus compilation.

## Done criteria

- [ ] `./gradlew check` → `BUILD SUCCESSFUL`
- [ ] `grep -c "rerollVerdict" src/test/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChestProfitCheck.kt` prints at least `7`
- [ ] `grep -c "Pricing" src/main/kotlin/me/mycellium/skymyce/features/general/StashHelper.kt` prints `0`
- [ ] `grep -c "getPriceOrNull" src/main/kotlin/me/mycellium/skymyce/features/instances/dungeons/DungeonChests.kt` prints at least `2`
- [ ] `git status --short` lists only the three in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- `DungeonChestRerollEvent` no longer has a `contents: Map<SkyBlockId, Int>`
  field.
- `getPriceOrNull` no longer exists in `utils/ItemUtils.kt` with the
  `(BazaarType, AuctionType)` parameters.
- The compiler rejects `DungeonTrackerConfig` in `StashHelper.kt` for a reason
  other than a missing import.

## Maintenance notes

- Behaviour change to announce in the changelog: a reroll is now also blocked
  when any reward has no known price (CTRL overrides), and a chat line
  explains every block. If that proves noisy for rewards that never have a
  price, the place to relax it is `rerollVerdict`.
- Stash Helper now values items with the configured Bazaar/Auction price
  types instead of the library's blended price; a few items near the
  threshold may flip.
- Deferred: the unknown-floor path in `DungeonApi.kt` (see "Out of scope").
