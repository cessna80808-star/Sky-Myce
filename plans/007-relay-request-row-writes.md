# Plan 007: Read-path rate limits and login challenges stop writing database rows

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- relay/src/accounts.ts relay/src/community.ts`
> If either file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition. (Plan 006 edits other parts of
> `accounts.ts`; only the `limit()` method and its call sites matter here.)

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: MED
- **Depends on**: none (apply after plan 006 if both are planned, to avoid edit conflicts in `accounts.ts`)
- **Category**: perf
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

`relay/` is a Cloudflare Worker whose Durable Objects store state in SQLite.
The production account is on the free plan: about 100,000 SQLite rows written
per day across all objects, after which every write fails until the next day.
Index entries and later deletes count as well.

Two per-request writers remain in the account store:

- `AccountStore.limit()` upserts a row (plus an index entry) on **every**
  rate-limited request: each bazaar poll, leaderboard view, cosmetic save and
  Discord command.
- `/community/challenge` needs no login and inserts a row per call, later
  updated and deleted. One address may call it 20 times a minute.

After this plan, high-volume read limits and login challenges are held in
memory. The limits that guard code guessing and account linking stay in SQL.

## Current state

### `limit()` — `relay/src/accounts.ts:520-528`

```ts
  private limit(id: string, maximum: number, interval = 60000): void {
    const now = Date.now();
    this.ctx.storage.sql.exec("DELETE FROM account_limits WHERE started<?", now - 3600000);
    const row = this.ctx.storage.sql.exec<{ started: number; count: number }>("SELECT * FROM account_limits WHERE id=?", id).toArray()[0];
    const started = row && row.started > now - interval ? row.started : now;
    const count = started === row?.started ? row.count + 1 : 1;
    this.ctx.storage.sql.exec("INSERT INTO account_limits VALUES(?,?,?) ON CONFLICT(id) DO UPDATE SET started=excluded.started,count=excluded.count", id, started, count);
    if (count > maximum) deny("rate_limited");
  }
```

Every key passed to it today (from `grep -n "limit(\`" relay/src/*.ts`):

| Key prefix | Where | Kind |
|---|---|---|
| `bazaar:`, `bazaar-discord:` | `accounts.ts:196, 216` | high-volume read/submit |
| `leaderboards-discord:` | `accounts.ts:356` | Discord command reads |
| `leaderboards:` | `accounts.ts:337` | read; **stays in SQL** because `relay/test/leaderboards.mjs` (added by plan 006) sets its row directly |
| `journal-comparison:` | `accounts.ts:348` | read; **stays in SQL** because `relay/test/leaderboards.mjs:219` sets its row directly |
| `rng-carousel:` | `accounts.ts:372` | Discord button presses |
| `community-read:` | `community.ts:377` | admin reads |
| `studio-save:`, `cape-delete:` | `cosmetic-assets.ts:47, 130` | cosmetic edits |
| `cape-grant:` | `cosmetic-assets.ts:58` | cosmetic edits; **stays in SQL** because `relay/test/cosmetic-studio.mjs:71-74` deletes its rows directly |
| `link:`, `link-discord:` | `accounts.ts:561, 571` | **link-code issue and guess limit** |
| `community-connect:` | `community.ts:152` | **connect attempts per Minecraft profile** |
| `community-user:`, `community-prepare:`, `community-manage:` | `community.ts:343, 433, 463` | **account commands incl. code entry, admin actions** |

The bold rows protect against guessing short-lived codes, are admin actions,
or have tests that read or write their `account_limits` rows directly. They
stay in SQL. (Other tests touch `account_limits` only for `community-%` and
`link:%` keys, which also stay in SQL.)

### Challenges — `relay/src/community.ts` (class `CommunityAccounts`)

```ts
// line 63 (table)
    sql.exec(`CREATE TABLE IF NOT EXISTS community_challenges(id TEXT PRIMARY KEY,purpose TEXT NOT NULL,nonce TEXT NOT NULL,expires_at INTEGER NOT NULL,used_at INTEGER);
// lines 123-145
  challenge(raw: Record<string, unknown>): CommunityResult {
    try {
      if (!["connect", "refresh", "disconnect"].includes(String(raw.purpose)) || typeof raw.clientNonce !== "string" || !token.test(raw.clientNonce)) deny("invalid_request");
      const challengeId = crypto.randomUUID(), nonce = randomToken(), expiresAt = Date.now() + 300000;
      this.sql.exec("DELETE FROM community_challenges WHERE expires_at<=?", Date.now());
      this.sql.exec("INSERT INTO community_challenges VALUES(?,?,?,?,NULL)", challengeId, String(raw.purpose), nonce, expiresAt);
      return { ok: true, challengeId, nonce, expiresAt };
    } catch (error) { return failure(error); }
  }
  private async proof(raw: Record<string, unknown>, purpose: string) {
    const row = this.sql.exec<{ id: string; nonce: string; purpose: string; expires_at: number; used_at: number | null }>("SELECT * FROM community_challenges WHERE id=?", String(raw.challengeId)).toArray()[0];
    if (!row || row.purpose !== purpose || row.used_at !== null || row.expires_at <= Date.now()) deny("invalid_challenge");
    …
    const profile = await verifyAccount(raw.minecraftProof as Record<string, unknown>, row.nonce);
    …
    return { row, profile };
  }
  private consumeChallenge(challengeId: string): void {
    const row = this.sql.exec<{ used_at: number | null; expires_at: number }>("SELECT used_at,expires_at FROM community_challenges WHERE id=?", challengeId).toArray()[0];
    if (!row || row.used_at !== null || row.expires_at <= Date.now()) deny("invalid_challenge");
    this.sql.exec("UPDATE community_challenges SET used_at=? WHERE id=?", Date.now(), challengeId);
  }
```

Callers use only `row.id` and `row.nonce` from `proof()`'s result
(`community.ts:148-151` and `268-271`).

A challenge is a single-use nonce the game client signs within seconds to
prove its Minecraft identity. If a pending challenge disappears (object
restart), the proof fails with `invalid_challenge` and the client requests a
new one — a fail-closed outcome. A *used* challenge that disappears cannot be
replayed, because an unknown id is rejected.

### What "memory" means here

A Durable Object is evicted after roughly ten idle seconds and re-created on
the next event; class fields are lost then. For 60-second counters on read
paths this only ever makes the limit more generous for one window after a
quiet period, which is acceptable. It is **not** acceptable for the bold rows
in the table, which is why they stay durable.

The in-repo precedent is `relay/src/traffic.ts`
(`private readonly credits = new Map<string, TrafficCredit>();` with the
comment "Live buckets; SQL holds only drained ones, so ordinary traffic writes
no rows.").

Error helpers used below already exist in both files: `deny("rate_limited")`,
`deny("invalid_challenge")`, `deny("service_busy")` (mapped to HTTP 503 in
`handleCommunityRequest`).

## Commands you will need

Run from `relay/`.

| Purpose | Command | Expected on success |
|---|---|---|
| Install (only if `node_modules/` is missing) | `npm ci` | exit 0 |
| Types | `npm run check` | exit 0 |
| Tests | `npm test` | exit 0 |

## Scope

**In scope**:
- `relay/src/accounts.ts` — the `limit()` method and one new field
- `relay/src/community.ts` — `challenge()`, `proof()`, `consumeChallenge()` and one new field

**Out of scope**:
- `AccountStore.interaction()` (one row per Discord interaction): it is the
  replay guard for signed interactions and is human-paced. Leave it.
- The `CREATE TABLE` statements for `account_limits` and
  `community_challenges`: keep them; `account_limits` is still used and
  deployed databases have both tables.
- `relay/src/traffic.ts`, the Worker-level `REQUEST_LIMIT` / `CONNECT_LIMIT`
  bindings in `src/index.ts`.
- Any limit value or error code. Any deploy.

## Git workflow

- Branch `advisor/007-relay-request-row-writes` from `main`.
- One commit, e.g. `perf(relay): read-path rate limits and login challenges live in memory; link and account-command limits stay stored`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, deploy or release.

## Steps

### Step 1: Memory windows for read-path limits

In `accounts.ts`, above `limit()`, add:

```ts
/** Limits that may reset when the object restarts. Everything else (link codes, account and admin commands) stays in SQL. */
const memoryLimits = /^(bazaar|bazaar-discord|leaderboards-discord|rng-carousel|community-read|studio-save|cape-delete):/;
```

(module scope, next to the other top-level constants) and a field on
`AccountStore`:

```ts
  private readonly windows = new Map<string, { started: number; count: number }>();
```

At the start of `limit()`, before any SQL:

```ts
    const now = Date.now();
    if (memoryLimits.test(id)) {
      if (this.windows.size > 10_000) for (const [key, value] of this.windows) if (value.started < now - 3600000) this.windows.delete(key);
      const row = this.windows.get(id), started = row && row.started > now - interval ? row.started : now, count = started === row?.started ? row.count + 1 : 1;
      this.windows.set(id, { started, count });
      if (count > maximum) deny("rate_limited");
      return;
    }
```

Leave the existing SQL body below it unchanged for all other keys (reuse the
`now` constant rather than declaring it twice).

**Verify**: `npm run check` → exit 0.
**Verify**: run `grep -n "limit(\`" relay/src/*.ts` and confirm every key
prefix in the output appears in the table above. A prefix that is not in the
table is a STOP condition.

### Step 2: Challenges in memory

In `CommunityAccounts` (`community.ts`) add a field:

```ts
  /** Pending Minecraft-proof challenges. Memory only: a lost challenge is invalid and the client asks for a new one. */
  private readonly challenges = new Map<string, { id: string; purpose: string; nonce: string; expiresAt: number; used: boolean }>();
```

Rewrite the three methods without SQL:

```ts
  challenge(raw: Record<string, unknown>): CommunityResult {
    try {
      if (!["connect", "refresh", "disconnect"].includes(String(raw.purpose)) || typeof raw.clientNonce !== "string" || !token.test(raw.clientNonce)) deny("invalid_request");
      const now = Date.now(), challengeId = crypto.randomUUID(), nonce = randomToken(), expiresAt = now + 300000;
      if (this.challenges.size >= 2048) for (const [key, value] of this.challenges) if (value.expiresAt <= now) this.challenges.delete(key);
      if (this.challenges.size >= 2048) deny("service_busy");
      this.challenges.set(challengeId, { id: challengeId, purpose: String(raw.purpose), nonce, expiresAt, used: false });
      return { ok: true, challengeId, nonce, expiresAt };
    } catch (error) { return failure(error); }
  }
```

In `proof()`: `const row = this.challenges.get(String(raw.challengeId));` and
the check becomes
`if (!row || row.purpose !== purpose || row.used || row.expiresAt <= Date.now()) deny("invalid_challenge");`.
The rest of the method is unchanged (`row.nonce`, `return { row, profile }`).

In `consumeChallenge()`:

```ts
    const row = this.challenges.get(challengeId);
    if (!row || row.used || row.expiresAt <= Date.now()) deny("invalid_challenge");
    row.used = true;
```

**Verify**: `grep -n "community_challenges" relay/src/community.ts` → exactly
one match, the `CREATE TABLE` line.
**Verify**: `npm run check` → exit 0.

### Step 3: Run everything

**Verify**: `npm test` → exit 0.

## Test plan

- No new test file. The existing community tests (`relay/test/community.mjs`,
  `community-cancel.mjs`, `accounts.mjs`) already cover: a challenge works
  once, a reused or wrong-purpose challenge is refused, connect/refresh/
  disconnect flows, and rate-limited paths. They must pass unchanged.
- Machine check that the writes are gone: the greps in steps 1–2 and in "Done
  criteria".

## Done criteria

- [ ] `npm test` and `npm run check` exit 0 (from `relay/`)
- [ ] `grep -c "INSERT INTO community_challenges\|UPDATE community_challenges" relay/src/community.ts` prints `0`
- [ ] `grep -c "memoryLimits" relay/src/accounts.ts` prints `2`
- [ ] `git status --short` lists only `relay/src/accounts.ts`, `relay/src/community.ts` and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- `grep -n "limit(\`" relay/src/*.ts` shows a key prefix that is not in this
  plan's table (someone added a limit; its durability must be decided by a
  human).
- A test fails because it expects a challenge or a read-path limit to survive
  re-creating the Durable Object.
- `proof()` callers use fields of `row` other than `id` and `nonce`.
- `deny("service_busy")` is not an accepted error code in `community.ts`.

## Maintenance notes

- New limit keys are durable (SQL) by default. Add a prefix to `memoryLimits`
  only for high-volume paths where a reset after a quiet period is harmless.
- The cap of 2048 pending challenges bounds memory; at 20 challenge calls per
  minute per address it takes many addresses to fill, and filling it only
  delays new logins for up to five minutes.
- After deploy, the operator should compare `AccountStore` rows written per
  day before and after.
- Reviewer: check that `link:`, `link-discord:`, `community-connect:`,
  `community-user:`, `community-prepare:` and `community-manage:` still reach
  the SQL branch.
