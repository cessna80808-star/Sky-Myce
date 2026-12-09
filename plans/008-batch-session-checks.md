# Plan 008: Room fan-outs check all recipients' sessions in one account-store call

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- relay/src/index.ts relay/src/accounts.ts relay/src/irc.ts`
> If any of these changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition. (Plans 005–007 edit other parts of
> these files; that alone is not a mismatch.)

## Status

- **Priority**: P2
- **Effort**: M
- **Risk**: MED
- **Depends on**: none (apply after plans 005–007 if they are planned, to avoid edit conflicts)
- **Category**: perf
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

`relay/` is a Cloudflare Worker. Game clients hold WebSockets to a room
Durable Object (`RelayRoom`, `src/index.ts`). Whether a socket's community
session is still valid is decided by a second, single Durable Object
(`AccountStore`, `src/accounts.ts`), reached by an RPC call.

Today the room makes **one RPC per recipient**: for every broadcast, for every
Global chat delivery, and every 30 seconds for every connected socket from the
room alarm. The alarm alone is about 2,880 calls per connected player per day.
Calls between Durable Objects are billed requests (the free plan allows about
100,000 a day), each one runs several SQL reads, and the fan-out loops await
them one after another through a single object.

After this plan those three loops ask once for all recipients.

## Current state

### The per-socket check — `relay/src/index.ts:742-776`

```ts
  private async authorized(ws: WebSocket, session: IrcSession, heartbeat = false, greenhouse?: { upload: GreenhouseUpload | null; result: string }): Promise<boolean> {
    if (session.bridge) return true;
    if (legacyRelay(this.env)) return true;
    if (ws.readyState !== WebSocket.OPEN) return false;
    try {
      if (!session.accountId || !session.uuid || !session.communitySessionId || session.generation === undefined) {
        ws.close(4007, "Connect Discord in Sky-Myce"); return false;
      }
      if (!Number.isSafeInteger(session.leaseExpiresAt) || session.leaseExpiresAt! <= Date.now()) {
        ws.close(4006, "Authorization renewal required"); return false;
      }
      const input = { accountId: session.accountId,
        uuid: session.uuid, sessionId: session.communitySessionId, generation: session.generation,
        heartbeatAt: this.ctx.getWebSocketAutoResponseTimestamp(ws)?.getTime(), connectionId: session.connectionId };
      const store = this.env.ACCOUNT_STORE.getByName("global");
      const state = !heartbeat ? await store.checkCommunitySession(input)
        : greenhouse?.upload ? await store.consumeCommunitySessionRequest(input, greenhouse.upload) : await store.consumeCommunitySessionRequest(input);
      if (greenhouse && "greenhouse" in state) greenhouse.result = String(state.greenhouse);
      if (!state.ok) {
        if (ws.readyState === WebSocket.OPEN) {
          if (["rate_limited", "traffic_cooldown", "service_busy"].includes(state.error ?? "")) {
            ws.close(1013, state.error!); return false;
          }
          ws.send(JSON.stringify({ type: "authorization_revoked", reason: state.error ?? "session_expired" }));
          ws.close(state.error === "identity_blacklisted" ? 4005 : 4006, state.error ?? "session_expired");
        }
        return false;
      }
      if (session.leaseExpiresAt! <= Date.now()) {
        if (ws.readyState === WebSocket.OPEN) ws.close(4006, "Authorization renewal required");
        return false;
      }
      return ws.readyState === WebSocket.OPEN;
    } catch {
      // An unavailable authority cannot grant online access, but it is not a revocation.
      if (ws.readyState === WebSocket.OPEN) ws.close(1013, "Authorization service unavailable");
      return false;
    }
  }
```

The store side, `relay/src/accounts.ts:264`:

```ts
  checkCommunitySession(input: CommunitySessionCheck) { return this.community.checkSession(input); }
```

### The three loops to change

Room alarm, `relay/src/index.ts:887-901`:

```ts
    for (const ws of this.ctx.getWebSockets()) {
      const session = ws.deserializeAttachment() as Session;
      if (session.bridge || ws.readyState !== WebSocket.OPEN) continue;
      if (session.name) {
        if (!legacyRelay(this.env) && await this.authorized(ws, session)) {
          next = Math.min(next, Date.now() + 30_000, session.leaseExpiresAt!);
          if (currentIrcSession(ws, session)?.globalChatSubscribed) globalListener = true;
        }
        continue;
      }
      if (session.expires <= Date.now()) { … ws.close(1008, "Authentication timed out"); }
      else next = Math.min(next, session.expires);
    }
```

Broadcast, `relay/src/index.ts:863-876`:

```ts
  private async broadcast(sender: WebSocket, packet: object, privacy?: {…}[]): Promise<void> {
    const text = JSON.stringify(packet);
    for (const peer of this.ctx.getWebSockets()) {
      const session = peer.deserializeAttachment() as Session;
      if (peer !== sender && peer.readyState === WebSocket.OPEN && session.name && session.liveUpdates) {
        if (privacy) {
          const policies = await this.sharingPermissions(peer, session, privacy);
          if (peer.readyState !== WebSocket.OPEN || privacy.some(…)) continue;
        } else if (!await this.authorized(peer, session)) continue;
        try { peer.send(text); } catch { /* The recipient disconnected during delivery. */ }
      }
    }
  }
```

Global chat delivery, `relay/src/irc.ts` in `deliverGlobal()` (about lines
575–581):

```ts
    for (const peer of this.ctx.getWebSockets()) {
      if (peer.readyState !== WebSocket.OPEN) continue;
      let recipient = peer.deserializeAttachment() as IrcSession;
      if (recipient.bridge || !recipient.globalChatSubscribed || !await this.authorized(peer, recipient)) continue;
      const current = currentIrcSession(peer, recipient);
      if (!current || !current.globalChatSubscribed) continue;
      recipient = current;
      …
```

`RoomIrc` receives the check as a constructor argument
(`relay/src/index.ts:198`):

```ts
    this.irc = new RoomIrc(ctx, env, (ws, session) => this.authorized(ws, session), uuid => this.cosmetics.get(uuid).name);
```

and declares it (`relay/src/irc.ts`, constructor):

```ts
  constructor(private ctx: DurableObjectState, private env: IrcConfig,
      private authorized: (ws: WebSocket, session: IrcSession) => Promise<boolean>, private cosmeticName?: (uuid: string) => string | null) {
```

A room holds at most 128 sockets (`index.ts:299`), so a batch is small.

Rules that must keep holding:

- **Fail closed.** If the store call throws, no socket in the batch is
  authorized, and each open socket is closed with
  `1013 "Authorization service unavailable"`, exactly as today.
- After any `await`, a socket may have closed or changed its attachment. Loops
  must keep re-checking `readyState` and re-reading the attachment after the
  batched call, as the current code does after each single call.
- Close codes and the `authorization_revoked` message must stay byte-for-byte
  the same.

## Commands you will need

Run from `relay/`.

| Purpose | Command | Expected on success |
|---|---|---|
| Install (only if `node_modules/` is missing) | `npm ci` | exit 0 |
| Types | `npm run check` | exit 0 |
| Tests | `npm test` | exit 0 |

## Scope

**In scope**:
- `relay/src/accounts.ts` — one new RPC method
- `relay/src/index.ts` — `authorized()` refactor, new `authorizedMany()`, `alarm()`, `broadcast()`, the `RoomIrc` constructor call
- `relay/src/irc.ts` — constructor signature and `deliverGlobal()` only

**Out of scope**:
- The heartbeat path (`authorized(ws, session, true, …)` at `index.ts:419`):
  it charges the sender's own rate limit and must stay one call per message.
- `sharingPermissions()` (the `privacy` branch of `broadcast`): it needs
  per-recipient policy answers.
- Other callers of `authorized` (`leap-pov.ts`, `bazaar-notifications.ts`,
  `irc.ts` lines 248, 265, 416, 735, `index.ts` lines 265, 268, 432, 485, 693,
  798, 842). Leave them; see Maintenance notes.
- The 30-second alarm cadence. Any deploy.

## Git workflow

- Branch `advisor/008-batch-session-checks` from `main`.
- One commit, e.g. `perf(relay): room alarm, broadcast and Global chat delivery check recipients' sessions in one account-store call`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, deploy or release.

## Steps

### Step 1: Batched RPC on the store

In `accounts.ts`, next to `checkCommunitySession`:

```ts
  /** One call for a room fan-out; answers are in input order. */
  checkCommunitySessions(inputs: CommunitySessionCheck[]) { return inputs.slice(0, 128).map(input => this.community.checkSession(input)); }
```

**Verify**: `npm run check` → exit 0.

### Step 2: Split `authorized()` into three reusable parts (no behaviour change)

In `index.ts`, extract from `authorized()`:

1. `private sessionInput(ws: WebSocket, session: IrcSession)` — performs the
   local checks (missing identity → `ws.close(4007, …)`; expired lease →
   `ws.close(4006, …)`) and returns the `input` object, or `null` after
   closing.
2. `private applySessionState(ws: WebSocket, session: IrcSession, state: { ok: boolean; error?: string }): boolean`
   — everything after the RPC: the `!state.ok` block, the second lease check
   and the final `return ws.readyState === WebSocket.OPEN;`.

`authorized()` then reads: bridge/legacy/readyState early returns → `try {
const input = this.sessionInput(ws, session); if (!input) return false;` →
the existing RPC selection → the `greenhouse` line →
`return this.applySessionState(ws, session, state);` → the existing `catch`.

**Verify**: `npm run check` → exit 0. `npm test` → exit 0 (pure refactor; all
tests must pass before continuing).

### Step 3: Add `authorizedMany()`

```ts
  /** Same decisions as authorized() for each socket, using one account-store call. */
  private async authorizedMany(pairs: [WebSocket, IrcSession][]): Promise<Set<WebSocket>> {
    const allowed = new Set<WebSocket>(), pending: { ws: WebSocket; session: IrcSession; input: NonNullable<ReturnType<RelayRoom["sessionInput"]>> }[] = [];
    for (const [ws, session] of pairs) {
      if (session.bridge || legacyRelay(this.env)) { allowed.add(ws); continue; }
      if (ws.readyState !== WebSocket.OPEN) continue;
      const input = this.sessionInput(ws, session); if (input) pending.push({ ws, session, input });
    }
    if (!pending.length) return allowed;
    try {
      const states = await this.env.ACCOUNT_STORE.getByName("global").checkCommunitySessions(pending.map(entry => entry.input));
      pending.forEach((entry, index) => { if (states[index] && this.applySessionState(entry.ws, entry.session, states[index])) allowed.add(entry.ws); });
    } catch {
      // An unavailable authority cannot grant online access, but it is not a revocation.
      for (const entry of pending) if (entry.ws.readyState === WebSocket.OPEN) entry.ws.close(1013, "Authorization service unavailable");
    }
    return allowed;
  }
```

Adjust the helper's type annotation to whatever compiles cleanly; do not use
`any`.

**Verify**: `npm run check` → exit 0.

### Step 4: Use it in `alarm()`

Before the socket loop, collect the named, open, non-bridge sockets and check
them once (skip the call entirely in legacy mode, as today):

```ts
    const named = this.ctx.getWebSockets().map(ws => [ws, ws.deserializeAttachment() as Session] as [WebSocket, Session])
      .filter(([ws, session]) => !session.bridge && ws.readyState === WebSocket.OPEN && session.name);
    const current = legacyRelay(this.env) ? new Set<WebSocket>() : await this.authorizedMany(named);
```

Inside the loop replace
`if (!legacyRelay(this.env) && await this.authorized(ws, session))` with
`if (current.has(ws) && ws.readyState === WebSocket.OPEN)`.
Everything else in the loop stays.

**Verify**: `npm run check` → exit 0. `npm test` → exit 0.

### Step 5: Use it in `broadcast()` for the non-privacy branch

When `privacy` is undefined, compute the recipients first, check them once,
then send:

```ts
    if (!privacy) {
      const recipients = this.ctx.getWebSockets().map(peer => [peer, peer.deserializeAttachment() as Session] as [WebSocket, Session])
        .filter(([peer, session]) => peer !== sender && peer.readyState === WebSocket.OPEN && session.name && session.liveUpdates);
      const allowed = await this.authorizedMany(recipients);
      for (const [peer] of recipients) if (allowed.has(peer) && peer.readyState === WebSocket.OPEN) { try { peer.send(text); } catch { /* The recipient disconnected during delivery. */ } }
      return;
    }
```

Leave the existing loop below it for the `privacy` case (remove only its
now-unreachable `else if (!await this.authorized(peer, session)) continue;`
branch).

**Verify**: `npm run check` → exit 0. `npm test` → exit 0.

### Step 6: Use it in `deliverGlobal()`

1. Add a fifth constructor parameter to `RoomIrc` (after `cosmeticName`, so
   existing argument order is kept):
   `private authorizedMany?: (pairs: [WebSocket, IrcSession][]) => Promise<Set<WebSocket>>`
   and pass `pairs => this.authorizedMany(pairs)` from `index.ts:198`.
2. In `deliverGlobal()`, before the loop:

   ```ts
    const candidates = this.ctx.getWebSockets().map(peer => [peer, peer.deserializeAttachment() as IrcSession] as [WebSocket, IrcSession])
      .filter(([peer, recipient]) => peer.readyState === WebSocket.OPEN && !recipient.bridge && recipient.globalChatSubscribed);
    const allowed = this.authorizedMany ? await this.authorizedMany(candidates) : null;
   ```

3. In the loop, replace `|| !await this.authorized(peer, recipient)` with
   `|| !(allowed ? allowed.has(peer) : await this.authorized(peer, recipient))`.
   Keep the lines after it (`currentIrcSession` re-read, expiry check, send)
   unchanged.

**Verify**: `npm run check` → exit 0. `npm test` → exit 0.

## Test plan

- No new test file. The existing suites cover the behaviour that must not
  change: session revocation closes sockets with the right codes
  (`community.mjs`, `relay.mjs`), Global chat reaches only subscribed,
  authorized clients (`global-chat.mjs`, `rich-irc.mjs`), blacklisted users are
  dropped (`community.mjs`).
- Optional, if time allows: in `relay/test/global-chat.mjs`, add a test-only
  counter the same way that file adds `testOnly…` methods (text replacement on
  the built script) to count `checkCommunitySession` versus
  `checkCommunitySessions` calls during one Global message to two listeners,
  and assert the batched method was used once. Skip it if it takes more than
  one attempt.

## Done criteria

- [ ] `npm test` and `npm run check` exit 0 (from `relay/`)
- [ ] `grep -c "checkCommunitySessions" relay/src/accounts.ts` prints `1`
- [ ] `grep -c "authorizedMany" relay/src/index.ts` prints at least `4`
- [ ] The `alarm()` socket loop in `relay/src/index.ts` contains no `await this.authorized(`
- [ ] `git status --short` lists only the three in-scope source files (plus the test file if you did the optional test) and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- After step 2 (the pure refactor) any test fails. Do not continue to step 3.
- A test fails after steps 4–6 with a different WebSocket close code or a
  missing `authorization_revoked` packet: the batched path diverged from
  `authorized()`. Compare `applySessionState` with the excerpt once; if it
  still fails, stop.
- `CommunitySessionCheck` or `this.community.checkSession` no longer exist
  under those names.
- You find yourself changing the heartbeat path or `sharingPermissions`.

## Maintenance notes

- Remaining per-recipient callers (Leap POV poses make two calls per
  recipient; room IRC at `irc.ts:265`; party chat at `irc.ts:416`; updates at
  `irc.ts:735`) can adopt `authorizedMany` the same way once this has run in
  production for a while.
- The 30-second alarm still makes one call per room every 30 seconds
  (about 2,880 a day per active room, down from that many per player).
- Reviewer: confirm the `catch` in `authorizedMany` closes sockets and
  authorizes none, and that every loop re-checks `readyState` after the await.
