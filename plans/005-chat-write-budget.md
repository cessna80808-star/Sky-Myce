# Plan 005: Global chat stops writing a database row per recipient

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- relay/src/irc.ts relay/test/global-chat.mjs`
> If either file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: perf
- **Planned at**: commit `e5ad836`, 2026-11-10 (revised the same day, see "Revision note")

## Revision note

The first version of this plan also moved chat rate limits and duplicate
checks from SQLite to memory. An executor stopped before editing because the
existing tests deliberately require those to survive a Durable Object
eviction:

- `relay/test/global-chat.mjs` (about lines 448–452): a rate-limited sender is
  still `rate_limited` after `mf.unsafeEvictDurableObject(...)`; the message
  text in the test is "quota survives eviction".
- `relay/test/irc.mjs` (about lines 151–152 and 165–169): a replayed message
  id is still `duplicate_message` after eviction, and a sender over quota is
  still `rate_limited` after eviction.

Those guarantees stay. This revision changes only the per-recipient delivery
markers, which no test or feature needs to be durable and which are the only
chat rows whose number grows with the audience.

## Why this matters

`relay/` is a Cloudflare Worker with Durable Objects that store state in
SQLite. The production account is on the free plan, which allows about
100,000 SQLite **rows written per day** across all Durable Objects; when the
budget is spent, every write fails until the next day. Later deletes count
too.

When a Global chat message is delivered in a room, the room writes one
"delivered to this connection" row **for every recipient**, and deletes each
of them five minutes later. With 25 listeners that is about 50 row writes per
message on top of the message's own bookkeeping. The markers exist only so
that a delivery run that is retried does not send the same message twice to
the same connection. A second, durable marker per room already covers the
normal retry case.

After this plan the per-recipient markers live in memory and the per-room
marker stays in SQLite.

## Current state

File: `relay/src/irc.ts`, class `RoomIrc` (one instance per room Durable
Object), method `deliverGlobal()` (about lines 566–596). Lines are long;
`…` marks shortened parts.

```ts
  /** Binding-only fan-out; only opted-in authorized sockets receive the identity-free packet. */
  async deliverGlobal(message: GlobalChatMessage): Promise<void> {
    if (!globalChatChannel(this.env) || !packetId.test(message.id) || message.expiresAt <= Date.now()) return;
    if (message.source === "minecraft" && (!message.sender || !await this.validSender(message.sender))) return;
    this.prune(Date.now());
    const sql = this.ctx.storage.sql, roomDelivery = `room:${message.id}`;
    if (sql.exec("SELECT 1 FROM global_chat_delivered WHERE id=?", roomDelivery).toArray().length) return;          // keep
    …
    for (const peer of this.ctx.getWebSockets()) {
      if (peer.readyState !== WebSocket.OPEN) continue;
      let recipient = peer.deserializeAttachment() as IrcSession;
      if (recipient.bridge || !recipient.globalChatSubscribed || !await this.authorized(peer, recipient)) continue;
      const current = currentIrcSession(peer, recipient);
      if (!current || !current.globalChatSubscribed) continue;
      recipient = current;
      if (message.expiresAt <= Date.now()) break;
      const peerDelivery = `peer:${message.id}:${recipient.connectionId}`;
      if (sql.exec("SELECT 1 FROM global_chat_delivered WHERE id=?", peerDelivery).toArray().length) continue;      // ← memory
      const isMentioned = …;
      try {
        peer.send(…);
        sql.exec("INSERT OR IGNORE INTO global_chat_delivered VALUES(?,?)", peerDelivery, Date.now() + 300_000);    // ← memory
      } catch { /* Live clients reconnect without replaying history. */ }
    }
    sql.exec("INSERT OR IGNORE INTO global_chat_delivered VALUES(?,?)", roomDelivery, Date.now() + 300_000);        // keep
    sql.exec("DELETE FROM global_chat_delivered WHERE rowid NOT IN (SELECT rowid FROM global_chat_delivered ORDER BY rowid DESC LIMIT 10000)");  // keep
  }
```

The table (constructor, about line 121):
`CREATE TABLE IF NOT EXISTS global_chat_delivered (id TEXT PRIMARY KEY, expires INTEGER NOT NULL);`

`prune()` (about lines 516–524) deletes expired rows from this table; leave it
unchanged.

The class already keeps live-only state in a field, as a model for style:

```ts
  // Awaited handlers keep this instance active; restarts cancel them. Persist subscriptions, not in-flight ordering.
  private readonly subscriptionIntents = new WeakMap<WebSocket, Partial<Record<SubscriptionIntent["field"], symbol>>>();
```

### What "memory" means here

A Durable Object is evicted from memory after an idle period and re-created
on the next event; class fields are lost then. For the per-recipient marker
that is acceptable: it only matters while one delivery of one message is
being retried within the same few minutes. If the object is evicted in the
middle of a delivery run and the run is retried, a recipient that already got
the message can get it once more. The durable `room:<id>` marker still stops
a completed room delivery from ever being repeated.

Tests: `relay/test/global-chat.mjs` runs the built Worker in Miniflare. It
adds test-only methods to the room class by text replacement on the built
script:

```js
  const anchor = 'async globalChatMinecraft(sender, input) {';
  assert.equal(script.split(anchor).length, 2, 'Exactly one production coordinator method is instrumented');
  script = script.replace(anchor, `async testOnlyGatewayWake() { … }
  async testOnlyGlobalAlarm(remove = false) { … }
  …\n  ${anchor}`);
```

The same file reads room SQL directly through a helper, e.g.
`await globalSql.exec('SELECT * FROM global_chat_messages WHERE id=?', offline.packet.id)`
(`globalSql` runs SQL in the `global-chat` coordinator room). Messages are
delivered to listeners connected to other rooms too; find how the file gets
SQL access to the room where the listening clients (`alice`, `bob`,
`otherAlice`) are connected, or use the `testOnly…` method pattern on that
room.

## Commands you will need

Run from `relay/`.

| Purpose | Command | Expected on success |
|---|---|---|
| Install (only if `node_modules/` is missing) | `npm ci` | exit 0 |
| Types | `npm run check` | exit 0 |
| All tests | `npm test` | exit 0 |

`npm test` first builds the bundle into `.test-build` (a local dry run; it
deploys nothing). Always run the whole `npm test` after changing `relay/src`,
otherwise the old bundle is tested.

## Scope

**In scope**:
- `relay/src/irc.ts` — `deliverGlobal()` and one new private field plus one or
  two tiny private helpers on `RoomIrc`
- `relay/test/global-chat.mjs` — one probe and one assertion

**Out of scope** (do NOT change):
- `accept()`, `enqueue()` and the tables `irc_limits`, `irc_seen`,
  `global_chat_limits`, `global_chat_seen`, `global_chat_repeats`: the tests
  require their state to survive eviction (see "Revision note").
- The `room:` marker statements, `prune()`, every `CREATE TABLE`.
- `relay/src/irc-model.ts`, `relay/test/irc.mjs`, `relay/test/rich-irc.mjs`.
- Any deploy.

## Git workflow

- Branch `advisor/005-global-chat-recipient-rows` (the name
  `advisor/005-chat-write-budget` was used by the stopped first attempt and
  has no commits of its own).
- One commit, e.g. `perf(relay): Global chat keeps per-recipient delivery markers in memory instead of writing a row per listener`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, deploy or release.

## Steps

### Step 1: Add a probe and record the starting point

In `relay/test/global-chat.mjs`, find a point **after** a Global chat message
has been delivered to at least one subscribed game client (for example right
after the first successful `await minecraft(alice, …)` or `await discord(…)`
call whose listeners include `bob`). There, count the per-recipient rows in
the room those listeners are connected to:

```sql
SELECT COUNT(*) AS n FROM global_chat_delivered WHERE id LIKE 'peer:%'
```

Use whichever access the file already has for that room's SQL; if it only has
SQL access to the coordinator room, add a test-only method next to the
existing ones in the instrumentation template and call it on the listeners'
room the same way the file calls other `testOnly…` methods:

```js
  testOnlyPeerDeliveryRows() { return this.ctx.storage.sql.exec("SELECT COUNT(*) AS n FROM global_chat_delivered WHERE id LIKE 'peer:%'").one().n; }
```

Temporarily `console.log` the number.

**Verify**: `npm test` → exit 0, and the logged number is **greater than 0**.
Write the number down for your report. (This proves the probe looks at the
right room before you remove the rows. If it prints 0, the probe is on the
wrong room or runs too early; fix the probe, not the source.)

### Step 2: Keep per-recipient markers in memory

In `RoomIrc` add:

```ts
  /** Live-only: which connections already received a message during this instance's lifetime. The durable guard is the `room:` row. */
  private readonly peerDeliveries = new Map<string, number>();
  private peerDelivered(key: string, now: number): boolean { const expires = this.peerDeliveries.get(key); return expires !== undefined && expires > now; }
  private notePeerDelivery(key: string, now: number): void {
    if (this.peerDeliveries.size >= 10_000) for (const [name, expires] of this.peerDeliveries) if (expires <= now) this.peerDeliveries.delete(name);
    if (this.peerDeliveries.size >= 10_000) this.peerDeliveries.delete(this.peerDeliveries.keys().next().value!);
    this.peerDeliveries.set(key, now + 300_000);
  }
```

In `deliverGlobal()`:

- replace `if (sql.exec("SELECT 1 FROM global_chat_delivered WHERE id=?", peerDelivery).toArray().length) continue;`
  with `if (this.peerDelivered(peerDelivery, Date.now())) continue;`
- replace `sql.exec("INSERT OR IGNORE INTO global_chat_delivered VALUES(?,?)", peerDelivery, Date.now() + 300_000);`
  with `this.notePeerDelivery(peerDelivery, Date.now());`

Change nothing else in the method.

**Verify**: `grep -n "peerDelivery" relay/src/irc.ts` → three matches (the
declaration and the two new calls), none of them inside `sql.exec(`.
**Verify**: `grep -c "roomDelivery" relay/src/irc.ts` → `3` (unchanged).
**Verify**: `npm run check` → exit 0.

### Step 3: Turn the probe into an assertion

Replace the temporary `console.log` with an assertion that the count is `0`:

```js
    assert.equal(<count>, 0, 'Global chat writes no per-recipient delivery rows');
```

**Verify**: `npm test` → exit 0. `npm run check` → exit 0.

## Test plan

- New assertion in `relay/test/global-chat.mjs`: after a Global message has
  been delivered to a subscribed client, the room has zero `peer:` rows. Step
  1 proves the same probe saw rows before the change.
- All existing chat tests (`global-chat.mjs`, `irc.mjs`, `rich-irc.mjs`) must
  pass unchanged; they cover delivery, retries after a bridge outage and
  eviction behaviour.

## Done criteria

- [ ] `npm test` exits 0 (from `relay/`)
- [ ] `npm run check` exits 0 (from `relay/`)
- [ ] `grep -c "peer:%" relay/test/global-chat.mjs` prints at least `1`
- [ ] `grep -n "global_chat_delivered" relay/src/irc.ts` shows no line that also contains `peerDelivery`
- [ ] `git diff --stat` for your commit lists only `relay/src/irc.ts` and `relay/test/global-chat.mjs`
- [ ] `plans/README.md` status row updated

## STOP conditions

- The step 1 probe cannot be made to show a number greater than 0 after two
  attempts at placing it.
- Any existing test fails after step 2 (for example a duplicate message
  arriving at a client). Do not adjust existing assertions; report which one
  failed.
- `deliverGlobal()` does not match the excerpt.
- You find yourself editing `accept()`, `enqueue()` or any limit/seen/repeat
  statement.

## Maintenance notes

- Still written per chat message, by design and pinned by tests: two limit
  rows and one seen row for room chat; two limit rows, one seen row, one
  repeat row, the message, its outbox rows and its metadata for Global chat.
  Reducing the limit rows without losing "quota survives eviction" would mean
  the pattern in `relay/src/traffic.ts` (memory first, store a bucket only
  once it is drained); that changes a tested guarantee and needs the
  maintainer's decision.
- After deploy, compare Durable Object "rows written" for a day before and
  after.
- Reviewer: confirm both `roomDelivery` statements and the trailing trim
  `DELETE` are untouched.
