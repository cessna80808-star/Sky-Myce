# Plan 006: Three small relay fixes — leaderboard 429, alarm that re-arms, read-only autocomplete

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- relay/src/accounts.ts relay/src/leaderboards.ts relay/src/prompts.ts relay/src/irc.ts relay/src/rng-forwarding.ts relay/src/discord-accounts.ts relay/test/leaderboards.mjs`
> If any of these changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition. (`relay/src/irc.ts` is also edited
> by plan 005; only the `armGlobal` excerpt below matters here.)

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none (touches `relay/src/irc.ts` like plan 005; do them one after the other, in either order)
- **Category**: bug
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

`relay/` is a Cloudflare Worker backend with two Durable Object classes:
`RelayRoom` (`src/index.ts`) and `AccountStore` (`src/accounts.ts`). Three
independent defects:

1. **False outage on the leaderboard.** When a player exceeds the leaderboard
   rate limit, the limiter throws inside `AccountStore.communityLeaderboard`,
   nothing catches it, and the router answers `503 community_unavailable` and
   logs an outage. The sibling method next to it catches the same error and
   returns `rate_limited`.
2. **An alarm that can stay dead.** Durable Object alarms drive reminders,
   admin alerts, prompt delivery and cleanup. `RelayRoom` knows that an alarm
   whose retries were exhausted "keeps reporting its past time but never fires
   again" and replaces it. `AccountStore` and three helpers do not, so one bad
   period can silently stop those jobs for good. Also, the first statement of
   `AccountStore.alarm()` is unguarded, so one failing stage skips all others.
3. **Autocomplete spends the command budget.** Typing in the Discord
   `/account unlink` autocomplete calls the full "status" command on every
   keystroke. Each call records an interaction row and spends the user's
   20-per-minute command limit, so typing can lock the same user out of
   `/status` and `/connect`.

## Current state

### 1. Leaderboard limit — `relay/src/accounts.ts:334-349`

```ts
    return this.ctx.storage.transactionSync(() => {
      const current = this.community.checkSession({ … });
      if (!current.ok) return { ok: false, error: current.error };
      this.limit(`leaderboards:${session.accountId}`, 60);                         // throws AuthorizationError("rate_limited")
      if (query.category === "rng" && …) this.leaderboards.restoreAcceptedRng(session.uuid!, session.sessionId!);
      return this.leaderboards.query(query);
    });
  }
  async communityJournalComparison(token: string, query: JournalComparisonQuery): Promise<JournalComparisonResult> {
    …
      try { this.limit(`journal-comparison:${session.accountId}`, 60); }
      catch (error) { return { ok: false, error: error instanceof AuthorizationError ? error.code : "comparison_unavailable" }; }
```

HTTP mapping, `relay/src/leaderboards.ts:287-291`:

```ts
    return Response.json(result, { status: result.ok ? 200 : result.error === "invalid_journal_comparison" ? 400 : result.error === "comparison_unavailable" ? 503 : result.error === "rate_limited" ? 429 : 401, … });   // comparison: has 429
  …
  const result = await env.ACCOUNT_STORE.getByName("global").communityLeaderboard(token, Object.fromEntries(url.searchParams));
  return Response.json(result, { status: result.ok ? 200 : result.error === "invalid_leaderboard" ? 400 : 401, headers: { "Cache-Control": "no-store" } });   // leaderboard: no 429
```

### 2. Alarms

The guard to copy, `relay/src/index.ts:311-313` (`RelayRoom`):

```ts
    const alarm = await this.ctx.storage.getAlarm();
    // An alarm whose retries were exhausted keeps reporting its past time but never fires again; replace it.
    if (alarm === null || alarm > session.expires || alarm < now - 300_000) await this.ctx.storage.setAlarm(session.expires);
```

Sites without it:

```ts
// relay/src/accounts.ts:233-236
  private async armCosmeticCleanup(): Promise<void> {
    const due = this.cosmeticAssets.nextCleanup(), existing = await this.ctx.storage.getAlarm();
    if (due !== null && (existing === null || due < existing)) await this.ctx.storage.setAlarm(Math.max(Date.now() + 1000, due));
  }
// relay/src/accounts.ts:274-278
  private async armGreenhouse(due = this.greenhouse.nextDue()): Promise<void> {
    if (due === null) return;
    const current = await this.ctx.storage.getAlarm(), next = Math.max(Date.now() + 1000, due);
    if (current === null || current > next) await this.ctx.storage.setAlarm(next);
  }
// relay/src/accounts.ts:389-399
  async alarm(): Promise<void> {
    await this.prompts.alarm();
    await Promise.all(this.claimAccountAlerts(4).map(async alert => {
      this.completeAccountAlert(alert.id, alert.claimToken, await deliverAccountAlert(this.env, alert));
    }));
    const due = this.nextAccountAlertAt(), current = await this.ctx.storage.getAlarm();
    if (due !== null && (current === null || due < current)) await this.ctx.storage.setAlarm(Math.max(Date.now() + 1000, due));
    try { await this.greenhouse.deliver(); } catch (error) { console.warn({ event: "greenhouse_delivery_failed", error: String(error).slice(0, 200) }); }
    await this.armGreenhouse();
    await this.cleanupCosmeticAssets();
  }
// relay/src/prompts.ts:428-429
    const current = await this.storage.getAlarm(), at = Math.max(Date.now() + 1000, due);
    if (current === null || current > at) await this.storage.setAlarm(at);
// relay/src/irc.ts (armGlobal, near the end of the file)
    const current = await this.ctx.storage.getAlarm();
    if (current === null || current > next) await this.ctx.storage.setAlarm(next);
// relay/src/rng-forwarding.ts:45-47
    const current = await this.storage.getAlarm();
    if (current === null || current > next) await this.storage.setAlarm(Math.max(Date.now() + 1, next));
```

Logging convention: objects with an `event` name and a short error string,
e.g. `console.warn({ event: "greenhouse_delivery_failed", error: String(error).slice(0, 200) })`.
Never log tokens, IDs or message bodies.

### 3. Autocomplete — `relay/src/discord-accounts.ts:326-329`

```ts
    if (kind === "user" && command.name === "account" && sub.name === "unlink" && focused[0].name === "uuid") {
      const result = await store.communityUserCommand(actor, "status", {}) as CommunityResult;
      choices = result.identity?.uuids.filter(mc => mc.name.toLowerCase().includes(query) || mc.uuid.includes(query.replaceAll("-", "")))
        .map(mc => ({ name: mc.name.slice(0, 100), value: mc.uuid })) ?? [];
```

`communityUserCommand(…"status"…)` runs `this.hooks.interaction(actor); this.hooks.limit(`community-user:${actor.id}`, 20);`
(`relay/src/community.ts:343`). A read-only alternative exists on the same
store, `relay/src/accounts.ts:411`:

```ts
  getAccountByDiscordId(discordId: string): AccountSummary | null { const account = this.byDiscord(discordId); return account ? this.summary(account) : null; }
```

`AccountSummary.uuids` is `{ uuid: string; name: string }[]`. At this point in
the handler the interaction's Discord signature has already been verified, so
`actor.id` is the real caller.

## Commands you will need

Run from `relay/`.

| Purpose | Command | Expected on success |
|---|---|---|
| Install (only if `node_modules/` is missing) | `npm ci` | exit 0 |
| Types | `npm run check` | exit 0 |
| Tests | `npm test` | exit 0 |

## Scope

**In scope**:
- `relay/src/accounts.ts`, `relay/src/leaderboards.ts`
- `relay/src/prompts.ts`, `relay/src/irc.ts` (only `armGlobal`), `relay/src/rng-forwarding.ts` (only `arm`)
- `relay/src/discord-accounts.ts` (only the autocomplete branch above)
- `relay/test/leaderboards.mjs`

**Out of scope**:
- The limiter itself (`AccountStore.limit`) — plan 007 changes its storage.
- `RelayRoom` in `src/index.ts`: its guard is already correct.
- The other autocomplete branch (`skyhawk search`) and every non-autocomplete
  command.
- Any deploy.

## Git workflow

- Branch `advisor/006-relay-small-fixes` from `main`.
- One commit, e.g. `fix(relay): leaderboard rate limit answers 429, account alarms replace a stale alarm and isolate their stages, unlink autocomplete no longer spends the command limit`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, deploy or release.

## Steps

### Step 1: Leaderboard limit returns `rate_limited` / 429

In `accounts.ts`, `communityLeaderboard`, mirror the sibling:

```ts
      try { this.limit(`leaderboards:${session.accountId}`, 60); }
      catch (error) { if (error instanceof AuthorizationError) return { ok: false, error: error.code }; throw error; }
```

In `leaderboards.ts`, the leaderboard response status:

```ts
  return Response.json(result, { status: result.ok ? 200 : result.error === "invalid_leaderboard" ? 400 : result.error === "rate_limited" ? 429 : 401, headers: { "Cache-Control": "no-store" } });
```

If TypeScript rejects `error.code` because the leaderboard result type's
`error` field is a narrower union, widen that union to include
`"rate_limited"` where the type is declared (search `leaderboards.ts` for the
result type). Do not cast to `any`.

**Verify**: `npm run check` → exit 0.

### Step 2: Test the limit

In `relay/test/leaderboards.mjs`, find an existing successful call to
`communityLeaderboard` (or a GET to `/community/leaderboard`) and, after the
existing assertions that depend on it, add a loop that makes the same call
until it fails, bounded at 70 calls, and assert the failure is
`rate_limited`:

```js
  let limited; for (let i = 0; i < 70 && !limited; i++) { const r = await <same call>; if (!r.ok) limited = r; }
  assert.equal(limited?.error, 'rate_limited', 'The leaderboard limit is reported as a rate limit, not an outage');
```

If the file calls the HTTP route, assert `response.status === 429` instead.
Put this at the **end** of that test's leaderboard section so earlier
assertions are not rate-limited.

**Verify**: `npm test` → exit 0.

### Step 3: One `arm` helper in `AccountStore`; same clause in the three helpers

In `accounts.ts` add:

```ts
  /** Sets the alarm when none is pending, a later one is, or a stale one stopped firing (see RelayRoom.fetch). */
  private async arm(due: number): Promise<void> {
    const now = Date.now(), at = Math.max(now + 1000, due), current = await this.ctx.storage.getAlarm();
    if (current === null || current > at || current < now - 300_000) await this.ctx.storage.setAlarm(at);
  }
```

Use it in `armCosmeticCleanup` (`if (due !== null) await this.arm(due);`),
`armGreenhouse` (`if (due !== null) await this.arm(due);`) and for the alert
re-arm inside `alarm()`.

In `prompts.ts`, `irc.ts` (`armGlobal`) and `rng-forwarding.ts` (`arm`), add
the stale clause to the existing condition, e.g.:

```ts
    if (current === null || current > next || current < Date.now() - 300_000) await this.ctx.storage.setAlarm(next);
```

Keep each site's own `Math.max(…)` expression for the alarm time.

**Verify**: `grep -n "getAlarm()" relay/src/accounts.ts relay/src/prompts.ts relay/src/irc.ts relay/src/rng-forwarding.ts`
→ every match is either inside the new `arm` helper or on/next to a line
containing `300_000`.
**Verify**: `npm run check` → exit 0.

### Step 4: Isolate the stages of `AccountStore.alarm()`

Wrap the two unguarded stages so one failure cannot skip the rest:

```ts
  async alarm(): Promise<void> {
    try { await this.prompts.alarm(); } catch (error) { console.warn({ event: "prompt_alarm_failed", error: String(error).slice(0, 200) }); }
    try {
      await Promise.all(this.claimAccountAlerts(4).map(async alert => {
        this.completeAccountAlert(alert.id, alert.claimToken, await deliverAccountAlert(this.env, alert));
      }));
    } catch (error) { console.warn({ event: "account_alert_delivery_failed", error: String(error).slice(0, 200) }); }
    const due = this.nextAccountAlertAt(); if (due !== null) await this.arm(due);
    try { await this.greenhouse.deliver(); } catch (error) { console.warn({ event: "greenhouse_delivery_failed", error: String(error).slice(0, 200) }); }
    await this.armGreenhouse();
    try { await this.cleanupCosmeticAssets(); } catch (error) { console.warn({ event: "cosmetic_cleanup_failed", error: String(error).slice(0, 200) }); }
    await this.prompts.arm();
  }
```

`this.prompts.arm()` exists (`prompts.ts:424`) and is already called after
other prompt operations in this class. It is added at the end so a failed
prompt stage still gets a future alarm.

**Verify**: `npm run check` → exit 0. `npm test` → exit 0.

### Step 5: Autocomplete reads without recording an interaction

Replace the `communityUserCommand(actor, "status", {})` call in the
`account unlink` autocomplete branch:

```ts
      const account = await store.getAccountByDiscordId(actor.id);
      choices = account?.uuids.filter(mc => mc.name.toLowerCase().includes(query) || mc.uuid.includes(query.replaceAll("-", "")))
        .map(mc => ({ name: mc.name.slice(0, 100), value: mc.uuid })) ?? [];
```

Remove the `CommunityResult` import only if nothing else in the file uses it.

**Verify**: `grep -n '"status", {})' relay/src/discord-accounts.ts` → no match
inside the autocomplete function.
**Verify**: `npm run check` → exit 0. `npm test` → exit 0.

## Test plan

- New: leaderboard limit case in `relay/test/leaderboards.mjs` (step 2).
- The alarm changes have **no new test**: a stale alarm cannot be produced in
  the local runtime without waiting out real retry back-off. Their gates are
  the type check, the grep in step 3 and the existing alarm tests in
  `global-chat.mjs` and `rng-forwarding.mjs` still passing. Say so in your
  report.
- Autocomplete: existing coverage in `relay/test/discord-ux.mjs` /
  `discord-bots.mjs` must still pass.

## Done criteria

- [ ] `npm test` and `npm run check` exit 0 (from `relay/`)
- [ ] `grep -c "rate_limited" relay/test/leaderboards.mjs` prints at least `1` more than before your change
- [ ] `grep -c "300_000" relay/src/accounts.ts` prints at least `1`
- [ ] `grep -c "prompt_alarm_failed" relay/src/accounts.ts` prints `1`
- [ ] `git status --short` lists only in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- An existing test asserts that autocomplete is rate-limited or records an
  interaction (a failure in `discord-ux.mjs` or `discord-bots.mjs` after step
  5 that mentions `rate_limited` or `interaction_replayed`).
- `getAccountByDiscordId` no longer exists or no longer returns `uuids` with
  `name` and `uuid`.
- The leaderboard test file has no way to obtain a valid session to call the
  leaderboard 61 times (then implement steps 1 and 3–5, skip step 2, and
  report it).

## Maintenance notes

- New alarm users in `AccountStore` should call `arm(due)` rather than
  `setAlarm` directly.
- The 300-second staleness window is copied from `RelayRoom`; keep the two in
  step.
- Reviewer: check that no stage in `alarm()` can now throw past the method
  except the `arm` calls, which should propagate so the runtime retries.
