# Plan: Coalroot double-click cue + Pest helper

Status: **plan only** — nothing below is implemented yet.
Target: `main` at `d82d325` (`mod_version=2.8.0-beta-026`).

Two small, client-local Garden features:

1. **Coalroot double-click cue** — a toggle that tells you when a Coalroot harvest
   left its Dead Bush behind, so you know a second click is needed.
2. **Pest helper** — a spawn alert with a clickable `/setspawn`, and a delayed
   `[Back to the Garden]` prompt (click or key) once the last pest is gone.

Neither feature sends anything on its own. Every command is one click or one key
press by the player, the same rule the rest of the mod follows.

---

## 1. Coalroot double-click cue

### What the player sees

- Harvesting a Coalroot normally: nothing.
- Harvesting one with **Delicate** (the known bug): the Dead Bush part comes back,
  so the crop is not actually cleared. The mod shows a short action-bar line
  `§eCoalroot: click the Dead Bush again` and, if enabled, a soft click sound.
- No title, no chat spam, no automatic second click.

### Why a cue and not an auto-click

A mod that clicks again for you is a macro: two attacks from one input, and it can
be flagged. A cue is the compliant equivalent: the game still gets exactly one
click per click you make.

### Detection

Add the logic to `GreenhousePlanner` so it can reuse the anchored plot, cell map
and catalog. It must **not** require the planner overlay to be enabled
(`GreenhouseConfig.enabled`): gate on a new `coalrootCue` setting plus the module
being enabled.

1. Subscribe to `BlockMinedEvent` (`tech.thatgravyboat.skyblockapi.api.events.level`).
   Its `state` is the block that was mined, so we know it was `Blocks.DEAD_BUSH`.
2. Cheap guards first:
   - `GreenhouseConfig.coalrootCue`, module enabled, `LocationAPI.island == SkyBlockIsland.GARDEN`;
   - the block is within a few blocks of the player (the event can include other
     players' blocks; verify this in game and keep the distance guard regardless);
   - the player holds a farming tool (SkyBlockAPI `FarmingTool`, or the existing
     item/lore helper). Delicate is the usual cause, but do not require the
     enchantment until we have seen whether the block reappears without it.
3. Resolve the crop cell:
   - find the anchored plot containing the position (`cellOf(anchor, pos)`, currently
     private at `GreenhousePlanner.kt:1324`; expose an internal `plotAt`/`cellAt`);
   - require `soilOf(level.getBlockState(pos.below())) != null` so it is a crop slot,
     not decoration elsewhere;
   - identify the plant at that cell with the existing
     `GreenhouseWorld.fingerprint` + `plantFor` (`GreenhouseModel.kt:808`), or the
     pinned layout's `CellPlan` for the cell. Require `COALROOT`.
4. Confirm the bug before cueing:
   - wait 1–2 client ticks (~50–100 ms) and read the block again;
   - cue only if it is a Dead Bush again (or a `BlockChangeEvent` re-placed it at the
     same position within ~500 ms);
   - if it is air, the harvest worked, so stay silent.
   This avoids cueing on every normal harvest.
5. Cue once per crop position with a ~1 s cooldown, so a burst of block updates
   cannot produce several messages/sounds.

**Open verification step (do this first, in game):** log the `BlockMinedEvent` and
`BlockChangeEvent` sequence while harvesting Coalroot with and without Delicate.
The wiki only documents that Delicate replants the Dead Bush; the exact packet order
(client prediction vs. server correction) decides whether step 4 should be a tick
poll, a `BlockChangeEvent`, or both. Keep the log behind `Config.devMode`.

### Settings (in `GreenhouseConfig`, `config/misc/MiscConfig.kt:221`)

| Key | Type / default | Text |
| --- | --- | --- |
| `coalrootCue` | boolean, `true` | "Coalroot Double-Click Cue" — "When a Coalroot harvest leaves its Dead Bush behind (the Delicate bug), show a short hint and sound so you know to click again. Does not click for you" |
| `coalrootCueSound` | boolean, `true` | "Cue Sound" — "Play a soft click when the hint appears" |

Both are independent of "Enabled" so the cue still works with the planner overlay
off. If a plot is not anchored, the cue stays silent; add a one-time chat hint only
when `Config.devMode` is on (see open question 5).

### Files

- `src/main/kotlin/me/mycellium/skymyce/config/misc/MiscConfig.kt` — two settings.
- `src/main/kotlin/me/mycellium/skymyce/features/garden/greenhouse/GreenhousePlanner.kt`
  — subscription, pending-confirmation map, internal cell lookup, action-bar cue.
- `src/main/kotlin/me/mycellium/skymyce/features/garden/greenhouse/GreenhouseModel.kt`
  — only if a pure `coalrootCue(...)` decision helper is extracted there for tests.
- `src/test/kotlin/me/mycellium/skymyce/features/garden/GreenhouseCheck.kt` — decision
  table tests (no world access).

### Edge cases

- Crop already harvested by another player / server correction: distance + the
  "is it still a Dead Bush" confirmation suppress it.
- A non-Coalroot crop whose model uses a Dead Bush: the plant-id check suppresses it;
  if the fingerprint is unknown, do not cue (fail closed) and log once in dev mode.
- Plot re-anchored or layout replaced: the pending confirmation is keyed by position
  and expires after ~1 s, so a stale entry cannot fire later.
- No sound if Minecraft's own volume is off; the action bar still shows.

---

## 2. Pest helper

### What the player sees

| Moment | Behaviour |
| --- | --- |
| Pests appear (count goes up) | Title `§cPest spawned` + subtitle `§7N pests in your Garden`, one sound, and one chat line with `[Set spawn here]` (runs `/setspawn` when clicked). |
| Pests are cleared (count reaches 0) | After the configured delay, one chat line with `[Back to the Garden]` (runs `/warp garden` when clicked). Optional key does the same, once per press. |
| Count goes back up during the delay | Nothing; the pending clear prompt is cancelled. |
| First Garden data after joining | Never alerts or prompts; it only records a baseline. |

All commands are the player's own click or key press. The helper never warps,
never sets spawn and never clicks a pest for you.

### Detection

Prefer SkyBlockAPI over a new parser:

- Read `PlotAPI.currentPestAmount` after `TabWidgetChangeEvent` when
  `widget == TabWidget.PESTS` (SkyBlockAPI already parses the Garden pest widget
  and scoreboard, including spawn chat). This is the count the tab list shows.
- Also read it on `TickEvent` (cheap integer compare) so a transition is not missed
  if the widget fires before our subscriber.
- Treat the value as a *signal*, not a fact: the API starts at `0` before any data,
  so wrap it in a small state machine that distinguishes **unknown**, **known N**,
  and **changed**.

State machine (pure, testable):

```
Unknown --first signal--> Known(n)            (no alert, no prompt)
Known(0) --signal n>0--> Known(n) + SPAWN     (title + sound + [Set spawn here])
Known(n>0) --signal 0--> Clearing(deadline)   (start delay; no prompt yet)
Clearing --signal n>0--> Known(n)             (cancel, no prompt)
Clearing --deadline, still 0--> Known(0) + CLEAR PROMPT (once)
Known(0) --signal 0--> Known(0)               (no repeat)
leave Garden / unknown --> reset to Unknown
```

Rules:

- Require a **known** previous value before any alert. This prevents a false
  "pests cleared" prompt on join when the API is still at its `0` default.
- After joining the Garden, ignore transitions for a short grace period (e.g. 3 s)
  while the tab list settles.
- The clear prompt fires once per `n>0 -> 0` transition. Do not repeat it every
  second while the count stays 0.
- Delay setting `clearDelaySeconds` (default 5, range 0–60). The deadline starts at
  the first observed 0 and is cancelled by any later positive count.
- Location guard: `LocationAPI.island == SkyBlockIsland.GARDEN` for alerts and
  prompts; reset all state on island change and server disconnect.
- If the player is already somewhere `/warp garden` would not help (e.g. the prompt
  was shown long ago), the click simply does nothing; the chat line is not re-sent.

### Warp key (optional, same phase)

- Register a `KeyMapping` in the module's `init()` with
  `KeyMappingHelper.registerKeyMapping`, mirroring `SkyMyceCommands.kt:39-56`.
- `ClientTickEvents.END_CLIENT_TICK`: `consumeClick()` and act only when the module
  is enabled, the player is in the Garden, `MC.screen == null`, the clear prompt is
  active (count 0, delay elapsed), and the key is bound. One press = one
  `/warp garden`.
- Default `GLFW_KEY_UNKNOWN` (unbound), so nothing changes for existing players.
- When the config key changes, call `setKey(...)` + `KeyMapping.resetMapping()` (the
  same pattern as `SkyMyceCommands.updateSettingsKey`). Compare the current binding
  each tick instead of relying on the settings screen to notify the module.
- If this turns out noisy or conflicts, ship v1 with the clickable line only and
  add the key later; the state machine does not depend on it.

### Settings (new `PestHelperConfig : CategoryKt("Pest Helper")`)

Register it in `GeneralConfig.init` next to `GreenhouseConfig`
(`MiscConfig.kt:27`). Keep the existing category and key names untouched.

| Key | Type / default | Text |
| --- | --- | --- |
| `enabled` | boolean, `false` | "Enabled" — "Show a title and sound when a pest spawns, with a clickable /setspawn, and a delayed [Back to the Garden] once the last pest is gone. Never clicks or warps for you" |
| `spawnAlert` | boolean, `true` | "Pest Spawn Alert" — "Title and sound when the Garden pest count goes up" |
| `setSpawnPrompt` | boolean, `true` | "Set Spawn Prompt" — "Add a clickable [Set spawn here] line to the spawn alert; clicking it runs /setspawn" |
| `clearPrompt` | boolean, `true` | "Pests Cleared Prompt" — "After the last pest, show a clickable [Back to the Garden] line" |
| `clearDelaySeconds` | int, `5` (0–60) | "Cleared Prompt Delay" — "Seconds after the last pest before the prompt appears; a new pest cancels it" |
| `warpKey` | key, `GLFW_KEY_UNKNOWN` | "Warp to Garden Key" — "One press runs /warp garden while the cleared prompt is active" |

### Files

- `src/main/kotlin/me/mycellium/skymyce/features/garden/pests/PestHelper.kt` — module,
  subscriptions, titles/sounds/chat lines, key mapping.
- `src/main/kotlin/me/mycellium/skymyce/features/garden/pests/PestPrompts.kt` — pure
  state machine (`observe(count, known, now)` etc.), no Minecraft types.
- `src/main/kotlin/me/mycellium/skymyce/config/misc/MiscConfig.kt` — new category.
- `src/main/kotlin/me/mycellium/skymyce/SkyMyce.kt:88` — add `PestHelper` to
  `initializeModules`.
- `src/test/kotlin/me/mycellium/skymyce/features/garden/PestHelperCheck.kt` — tests.
- `build.gradle.kts` — `pestHelperCheck` JavaExec task and
  `tasks.check { dependsOn(pestHelperCheck) }`, next to `greenhouseCheck`
  (`build.gradle.kts:466-473`).

### Chat line details

- Use `Component.literal(...)` with `ClickEvent.RunCommand` (the pattern already in
  `GreenhousePlanner.kt:537-561`) and a `HoverEvent.ShowText` explaining the command.
- The spawn alert line: `§cPests: 3 §7· §b[Set spawn here]` (only when
  `setSpawnPrompt`).
- The cleared line: `§aPests cleared. §b[Back to the Garden]` (only when
  `clearPrompt` and the delay elapsed).
- Do not use `displayModMessage` for the alert if it would prefix it every time;
  a plain `displayMessage` is fine, but keep the same look as other mod prompts.

---

## 3. Shared work

- No relay, network, persistence or Discord changes; both features are session-only
  and rebuild their state from the tab list / world after a restart.
- No new mixins: `BlockMinedEvent`, `BlockChangeEvent`, `TabWidgetChangeEvent`,
  `TickEvent`, `IslandChangeEvent` and the existing click events cover it.
- Keep all new user-visible estimates/behaviour explicit; no hidden automation.
- Update `MANUAL.md` only if the project keeps a feature list there (check before
  editing); do not add a changelog entry without a release.

## 4. Tests

Extend `GreenhouseCheck.kt` (or a small new `PestHelperCheck.kt` for the pest part):

**Coalroot decision table** — pure function inputs: enabled, in Garden, on an
anchored plot, cell plant, held farming tool, block after confirmation.

- returns "cue" only for COALROOT + farming tool + Dead Bush still present;
- returns nothing for: disabled, wrong island, no anchor, non-Coalroot plant,
  block gone, no farming tool;
- one cue per position per cooldown.

**Pest state machine** — pure, with a fake clock:

- first observation never alerts, even when the count is 0 or 5;
- 0 -> 3 alerts once (and `[Set spawn here]` only when enabled);
- 3 -> 0 starts the timer, no prompt before the deadline;
- 0 at the deadline prompts exactly once;
- 0 -> 1 before the deadline cancels it;
- 3 -> 0 -> 0 does not prompt twice;
- leaving the Garden resets to unknown and cancels a pending prompt;
- delay 0 prompts on the same tick, delay 60 waits 60 s.

Add the new check to `build.gradle.kts` and `check`; keep it runnable alone:

```bash
./gradlew pestHelperCheck
./gradlew greenhouseCheck
```

## 5. Verification and release

1. `./gradlew check` (Java 25) — compiles and runs all checks.
2. In-game, in the Garden:
   - harvest Coalroot with and without Delicate, confirm the cue appears only when
     the Dead Bush returns and never on a normal harvest;
   - spawn/kill pests, confirm one alert, one `[Set spawn here]`, one delayed
     `[Back to the Garden]`, and that a new pest cancels the pending prompt;
   - press the warp key only while the prompt is active; confirm it sends one
     command and does nothing in a screen/chat.
3. `./gradlew build` and the usual beta release flow (new version, sign manifest,
   upload artifact + `releases/community-current.json`, verify signature/hash).
   No relay deploy is needed.

## 6. Risks / unknowns

| Risk | Mitigation |
| --- | --- |
| Exact Coalroot block/packet order differs from the wiki description | Do the 15-minute in-game logging step first; the decision helper stays the same. |
| `BlockMinedEvent` includes blocks mined by other players | Distance guard + "still a Dead Bush" confirmation + plot cell check. |
| `PlotAPI.currentPestAmount` is 0 before it knows the Garden | Unknown-state machine; never alert/prompt on the first observation; join grace period. |
| Tab list updates lag or flicker | Delay window is cancellable; prompt fires once per clear, not per update. |
| `/setspawn` or `/warp garden` unavailable in some Garden areas | The click runs the command; Hypixel's own error is shown. No fallback command is invented. |
| Keybind conflicts / config changes | Default unbound; rebind each tick when the config key differs; key is optional for v1. |

## 7. Open questions

1. **Double-click toggle:** cue only (recommended, compliant), or did you expect the
   mod to perform the second click? The latter is automation and I will not build it.
2. **Cue style:** action bar + soft sound (proposed), or a title/flash instead?
3. **Pest alert style:** title + sound as proposed, and keep `[Set spawn here]` in the
   same chat line?
4. **Cleared prompt:** is 5 s the right default delay, and should the keybind ship in
   v1 or stay click-only?
5. **Unanchored plots:** should the Coalroot cue work only on anchored Greenhouse
   plots (proposed, reliable), or should it try to guess from any Dead Bush on
   farmland in the Garden (more false positives)?
6. **Scope:** one release for both features, or the cue first (small) and pests after?
