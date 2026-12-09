# Plan 012: The developer guide maps the whole codebase and the docs agree with the code on party chat

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- AGENTS.md MANUAL.md relay/README.md`
> If any of these changed since this plan was written, compare the
> "Current state" excerpts against the live files before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P3
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: docs
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

Coding agents do most of the implementation in this repository and start from
`AGENTS.md`. Its source map leaves out about a quarter of the code, including
the most frequently edited areas (`ui/`, the Greenhouse Planner, mining), and
does not say that the chat client lives under a dungeon package. Agents
following the map search the wrong places.

Separately, two documents say party chat does not work while the code, the
tests and the feature list say it does. Anyone "fixing" party chat based on
those documents starts from a false premise.

## Current state

### `AGENTS.md` source map (lines 12–29)

```markdown
## Source map

| Path | Responsibility |
| --- | --- |
| `src/main/kotlin/me/mycellium/skymyce/SkyMyce.kt` | Fabric client entry point, module initialization and the `SkyMyceModule`/`ModuleManager` lifecycle |
| `.../api/` | SkyBlock API integration and shared events |
| `.../config/` | Resourceful Config categories, persistence and settings UI |
| `.../features/general/` | General client features, auction browser and widgets |
| `.../features/instances/dungeons/` | Dungeon features, friends and tracker |
| `.../features/digest/` | Daily Digest and RNG tracking |
| `.../community/` | Optional Discord connection, sharing, leaderboards and signed Fabric updates |
| `.../hud/` | HUD widgets and theme/editor UI |
| `.../utils/` | Shared Minecraft, item, text and persistence helpers |
| `src/main/java/me/mycellium/mixin/` | Narrow Minecraft UI/input integrations |
| `src/test/kotlin/` | Lightweight executable checks; this project does not use a test framework |
| `relay/src/` | Worker routes and feature handlers |
| `relay/test/` | Relay tests |
| `relay/AGENTS.md` | Relay-specific development notes |
```

Directories that exist but are not in the map (from `git ls-files`; `...`
stands for `src/main/kotlin/me/mycellium/skymyce`):

| Directory | Files | What is in it |
|---|---|---|
| `.../ui/` | 9 | The `/sm` menu: catalog, directory/search, navigation, canvas, Skija renderer, motion, shortcuts |
| `.../commands/` | 1 | `SkyMyceCommands.kt`: the `/sm` command tree and help |
| `.../features/garden/greenhouse/` | 3 | Greenhouse Planner: model and layout solver, planner module, screen |
| `.../features/mining/` | 1 | Mining helpers (`MiningFeatures.kt`) |
| `.../features/social/` | 4 | Cosmetics: custom names, capes, studio screen |
| `.../features/browser/` | 1 | In-game browser (`InGameBrowser.kt`) |
| `.../features/dev/` | 1 | Developer tooltips and the runtime profiler |
| `.../features/troll/` | 1 | Easter-egg modules (`CheesePizza`, `Plane`) |
| `.../features/instances/dungeons/friends/` | 8 | Dungeon friends **and** the relay client plus IRC/Global/Party chat (`DungeonFriendRelay.kt`, `IrcChat*.kt`, `IrcMedia.kt`, `IrcEmoji.kt`) |
| `.../hud/widget/` | 2 | HUD widgets and the widget editor screen |
| `src/main/java/me/mycellium/skymyce/` | 15 | Java-only pieces: update installer and restart helper (`community/update/`), secondary camera rendering (`features/instances/dungeons/camera/render/`), Skija GL state |
| `shared/` | 4 | ESM helpers shared by the relay and scripts (RNG presentation and delivery) |

The existing row for `.../features/general/` says "auction browser and
widgets"; widgets are in `.../hud/widget/`. That directory actually holds
general features, the auction browser, overlays and price history.

### Party chat

What the code does (verified at the commit above):

- The mod registers `/sm party [message]` with the alias `/sm pc`
  (`src/main/kotlin/me/mycellium/skymyce/commands/SkyMyceCommands.kt:54, 155, 161`;
  help text: "Minecraft-only Party IRC (alias /sm pc)").
- The relay advertises it to connected accounts
  (`relay/src/index.ts:403`: `partyChat: !!session.accountId, partyChatVersion: 1`).
- Membership works by roster consent (`relay/src/irc.ts:350-360`,
  `partyRegister`): each client subscribes with `scope: "party"`, the list of
  member UUIDs and the leader; the party id is a digest of that roster; the
  sender must be in the roster. Only clients that registered the identical
  roster share a party room. `relay/test/rich-irc.mjs:40` asserts
  `ready.partyChat === true`, and lines 251–264 exercise the roster flow.
- Older clients that send `irc_send` with `scope: "party"` are still refused
  with `party_membership_unverified` (`relay/src/irc.ts:203-208`).
- The backend does not verify Hypixel party membership itself; it relies on
  each member's client reporting the same roster.
- `FEATURES.md:74` already describes it correctly: "a Party IRC that stays
  Minecraft only. Open it with /sm irc or /sm party."

What the documents say:

- `MANUAL.md:62`: "`/sm pc` is unavailable because current Hypixel party
  membership cannot be verified by the community service. Party Finder tools
  are separate and remain available."
- `relay/README.md:19-23`: "Current Hypixel party membership cannot be
  verified by this backend. Readiness therefore advertises `partyChat: false`
  and `partyChatError: "party_membership_unverified"`. Party chat requests
  receive an explicit party-scoped rejection, never legacy room or global
  delivery. Existing Party Finder `party_set`/`party_get` policies do not
  establish membership."

The `MANUAL.md` commands table (starting line 38) has rows in this format:

```markdown
| `/sm pf` | Open dungeon friends / LFG |
```

### Working-tree note

`AGENTS.md` may have an unrelated uncommitted edit (one sentence under "Mod
architecture and conventions"). Check with `git status --short AGENTS.md`.

## Commands you will need

| Purpose | Command | Expected on success |
|---|---|---|
| List source directories | `git ls-files src/main \| sed 's\|/[^/]*$\|\|' \| sort -u` | directory list |
| Confirm party chat facts | `grep -n "partyChat" relay/src/index.ts relay/test/rich-irc.mjs` | matches as quoted above |

No build is needed; this plan changes Markdown only.

## Scope

**In scope**:
- `AGENTS.md` — the "Source map" table only
- `MANUAL.md` — the party chat sentence and one table row
- `relay/README.md` — the party chat paragraph

**Out of scope**:
- Every other section of `AGENTS.md`, including the deployment and
  conventions paragraphs.
- `FEATURES.md` (generated from the menu catalog) and `CHANGELOG.md`.
- Any source code.

## Git workflow

- Branch `advisor/012-docs-source-map-party-chat` from `main`.
- One commit, e.g. `docs: source map covers ui, garden, mining, social, browser, commands and chat; manual and relay README describe Party IRC as it works`.
- No AI attribution or co-author trailers.
- If `git status --short AGENTS.md` shows ` M` **before** you start, make your
  edit but do **not** commit `AGENTS.md`: commit the other two files, and
  report that `AGENTS.md` needs the operator to commit it together with their
  pending change.
- Do NOT push.

## Steps

### Step 1: Complete the source map

In `AGENTS.md`, edit only the table under "## Source map":

1. Change the `.../features/general/` row to:
   `| `.../features/general/` | General client features, auction browser, overlays and price history |`
2. Change the `.../features/instances/dungeons/` row to:
   `| `.../features/instances/dungeons/` | Dungeon features: tracker, splits, routing, Goldor, leap menu, camera |`
3. Add these rows (keep the table's `.../` prefix style), placed next to
   related rows:

   ```markdown
   | `.../features/instances/dungeons/friends/` | Dungeon friends, plus the relay client and IRC/Global/Party chat (`DungeonFriendRelay.kt`, `IrcChat*.kt`, `IrcMedia.kt`, `IrcEmoji.kt`) |
   | `.../features/garden/greenhouse/` | Greenhouse Planner: model and layout solver, planner module, screen |
   | `.../features/mining/` | Mining helpers |
   | `.../features/social/` | Cosmetics: custom names, capes and the studio screen |
   | `.../features/browser/` | In-game browser |
   | `.../features/dev/` | Developer tooltips and the runtime profiler |
   | `.../features/troll/` | Easter-egg modules |
   | `.../ui/` | The `/sm` menu: catalog, search, navigation, canvas, Skija renderer, motion, shortcuts |
   | `.../commands/` | The `/sm` command tree and help |
   | `.../hud/widget/` | HUD widgets and the widget editor |
   | `src/main/java/me/mycellium/skymyce/` | Java-only pieces: update installer and restart helper, secondary camera rendering, Skija GL state |
   | `shared/` | ESM helpers shared by the relay and scripts (RNG presentation and delivery) |
   ```

4. Change the `.../hud/` row to: `| `.../hud/` | HUD renderer and theme |`.

**Verify**: for every directory printed by
`git ls-files src/main/kotlin | sed 's|/[^/]*$||' | sort -u`, either that
directory or one of its parents (other than the package root) appears in the
table. Check with:
`for d in ui commands features/garden features/mining features/social features/browser features/dev features/troll hud/widget; do grep -c "\.\.\./$d" AGENTS.md; done`
→ every line prints `1` or more.

### Step 2: Correct `MANUAL.md`

1. Delete the sentence at line 62 that begins "`/sm pc` is unavailable …"
   (the whole paragraph is that one or two sentences; remove it entirely).
2. Add one row to the commands table, after the other `/sm chat` rows:

   ```markdown
   | `/sm party [message]` | Party IRC: Minecraft-only chat with party members who also run Sky-Myce (alias `/sm pc`) |
   ```

3. In the "Chat, sharing, and updates" section, add one sentence:

   > Party IRC reaches only party members who run Sky-Myce and are connected
   > to community services; each member's game reports the same party list,
   > and players outside that list cannot read it.

**Verify**: `grep -c "is unavailable because current Hypixel party" MANUAL.md` → `0`.
**Verify**: `grep -c "/sm party \[message\]" MANUAL.md` → `1`.

### Step 3: Correct `relay/README.md`

Replace the paragraph quoted above (lines 19–23) with:

```markdown
Party chat uses roster consent. A rich client (`richChatVersion: 1`) subscribes
with `scope: "party"`, the member UUID list and the leader; the party id is a
digest of that roster, and the sender must be in it. Only clients that
registered the identical roster share a party room. Readiness advertises
`partyChat: true` and `partyChatVersion: 1` to connected accounts. The backend
does not verify Hypixel party membership itself. Legacy `irc_send` packets with
`scope: "party"` are refused with `party_membership_unverified`, never
delivered to a room or to global chat. Party Finder `party_set`/`party_get`
policies do not establish membership.
```

**Verify**: `grep -c "partyChat: false" relay/README.md` → `0`.
**Verify**: `grep -c "roster consent" relay/README.md` → `1`.

## Test plan

Documentation only; the greps in each step are the checks. No build is
needed.

## Done criteria

- [ ] The loop in step 1 prints `1` or more for every directory
- [ ] `grep -c "is unavailable because current Hypixel party" MANUAL.md` prints `0`
- [ ] `grep -c "partyChat: false" relay/README.md` prints `0`
- [ ] `git diff --stat` shows only `AGENTS.md`, `MANUAL.md`, `relay/README.md` (plus `plans/README.md`) changed by you, and the `AGENTS.md` diff touches only the Source map table
- [ ] `plans/README.md` status row updated

## STOP conditions

- `grep -n "partyChat" relay/src/index.ts` no longer shows
  `partyChat: !!session.accountId` (the facts in this plan are then stale).
- `/sm party` or `/sm pc` is no longer registered in `SkyMyceCommands.kt`.
- A directory listed in the table above no longer exists.

## Maintenance notes

- When a top-level feature directory is added, add its row to the source map
  in the same change.
- `docs/` is ignored by `.gitignore` on purpose ("Local documentation"); design
  notes there are not visible to a fresh clone. That was left as is.
