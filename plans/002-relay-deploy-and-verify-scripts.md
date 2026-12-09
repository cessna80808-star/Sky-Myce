# Plan 002: Relay scripts target the right Worker and can verify a live release

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- relay/package.json relay/scripts/release.mjs relay/test/live.mjs relay/AGENTS.md`
> If any of these changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: dx
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

`relay/` holds the backend Worker `sky-myce-backend`, which is the `backend`
environment in `wrangler.jsonc`. The root environment of the same file is a
different production service, the Discord Gateway `skyblock-relay`, whose
source lives in another checkout. `relay/AGENTS.md` says: "Never use bare
`wrangler deploy` from this directory: it targets the root `skyblock-relay`
Gateway." Yet `npm run deploy` is exactly bare `wrangler deploy`.

Two more gaps sit next to it. `test/live.mjs` (the `npm run smoke` script)
defaults to the Gateway's URL and expects an old protocol, so it would fail
against the real backend. And the release procedure ends with "read back the
current manifest and artifact; verify the Ed25519 signature, version, size
and SHA-256", but no script does that — it is done by hand roughly once a day.

## Current state

- `relay/package.json` scripts (excerpt):

  ```json
  "deploy": "wrangler deploy",
  "check": "wrangler types && tsc --noEmit",
  "smoke": "node test/live.mjs",
  "test": "wrangler deploy --dry-run --outdir .test-build && node test/drm-cache.mjs && … && node scripts/release.mjs check"
  ```

- `relay/AGENTS.md` line 20–22: "Deploy the backend only with
  `npx wrangler deploy --env backend --keep-vars --strict`."

- `relay/test/live.mjs` lines 3–5 and 16:

  ```js
  const endpoint = new URL(process.argv[2] ?? "https://skyblock-relay.skyblock-relay.workers.dev");
  assert.equal(endpoint.protocol, "https:");
  assert.deepEqual(await (await fetch(new URL("/health", endpoint))).json(), { service: "SkyMyce relay", version: 2 });
  …
        assert.equal(packet.protocol, 2);
  ```

  The backend actually answers (`relay/src/index.ts:147`)
  `{ service: "Sky-Myce relay", version: 3 }` and sends `protocol: 3` in its
  challenge packet unless a legacy mode is on (`relay/src/index.ts:310`).

- `relay/scripts/release.mjs` (67 lines) has three commands: `keygen`,
  `sign-community`, `check`. Useful existing pieces:

  ```js
  const fail = message => { throw new Error(message); };
  const encode = value => Buffer.from(value).toString("base64url");
  function envelope(manifest, key, kid) {
    const bytes = Buffer.from(JSON.stringify(manifest));
    const signature = sign(null, bytes, key);
    assert.ok(verify(null, bytes, createPublicKey(key), signature));
    return { payload: encode(bytes), signature: encode(signature), kid };
  }
  function fabricMetadata(archive) { … returns the parsed fabric.mod.json of a JAR buffer … }
  ```

  A signed manifest (built in `sign-community`) has the fields `product`,
  `protocol`, `installation`, `minecraft`, `version`, `artifact`, `size`,
  `sha256`, `issuedAt`, `expiresAt`, `notes`. The whole script body is wrapped
  in one `try { … } catch` that prints a generic message, because crypto and
  file errors can contain private key paths.

- Live routes (public, read-only): `GET /community/release` returns the
  envelope `{ payload, signature, kid }`; `GET /community/artifact?version=<v>`
  returns the JAR for the current version (limited to 6 requests a minute per
  IP).

- The pinned public key is in the repo root `gradle.properties` as
  `skyMyceSigningKeyId` and `skyMyceSigningPublicKey`. The value is base64 of
  an Ed25519 SPKI DER public key. It is public by design.

## Commands you will need

Run from `relay/`.

| Purpose | Command | Expected on success |
|---|---|---|
| Install (only if `node_modules/` is missing) | `npm ci` | exit 0 |
| Signing self-check | `node scripts/release.mjs check` | prints `Sky-Myce release signing check passed.` |
| Types | `npm run check` | exit 0 |
| Tests | `npm test` | exit 0 |

**Never run** `npm run deploy`, `wrangler deploy` (without `--dry-run`),
`npm run smoke` or `release.mjs verify` against a production URL as part of
this plan. They are the operator's commands.

## Scope

**In scope**:
- `relay/package.json` — the `deploy` script only
- `relay/scripts/release.mjs` — add a `verify` command and extend `check`
- `relay/test/live.mjs`
- `relay/AGENTS.md` — one sentence in "Mod release order" step 6

**Out of scope**:
- `relay/wrangler.jsonc`, any deploy, any upload to R2.
- The `sign-community` and `keygen` commands.
- A scripted `publish` (upload) command: it would write to production storage;
  deliberately not part of this plan.

## Git workflow

- Branch `advisor/002-relay-deploy-and-verify-scripts` from `main`.
- One commit, e.g. `chore(relay): deploy script targets the backend, live smoke test matches protocol 3, release.mjs verify reads back a live release`.
- No AI attribution or co-author trailers. Never stage unrelated working-tree
  changes. Do NOT push, deploy or release.

## Steps

### Step 1: Make `npm run deploy` safe

In `relay/package.json` change the script to:

```json
"deploy": "wrangler deploy --env backend --keep-vars --strict",
```

**Verify**: `node -e "console.log(require('./package.json').scripts.deploy)"`
→ prints `wrangler deploy --env backend --keep-vars --strict`.

### Step 2: Add a pure release check and a `verify` command to `release.mjs`

1. Add a pure function near `envelope` (no network, no file access):

   ```js
   /** Returns the manifest when the envelope, key and bytes all agree; otherwise throws with a plain reason. */
   function verifyRelease(signed, kid, publicKeyBase64, artifact) {
     if (!signed || signed.kid !== kid) fail("key id differs from the pinned key id");
     const key = createPublicKey({ key: Buffer.from(publicKeyBase64, "base64"), format: "der", type: "spki" });
     const bytes = Buffer.from(String(signed.payload), "base64url");
     if (!verify(null, bytes, key, Buffer.from(String(signed.signature), "base64url"))) fail("signature does not verify");
     const manifest = JSON.parse(bytes.toString("utf8"));
     if (manifest.size !== artifact.length) fail("artifact size differs from the manifest");
     if (manifest.sha256 !== createHash("sha256").update(artifact).digest("hex")) fail("artifact SHA-256 differs from the manifest");
     return manifest;
   }
   ```

2. Add the command branch before the final `else fail("Commands: …")` and add
   `verify` to that usage text:

   ```js
   } else if (args[0] === "verify") {
     // Public data only (public key, public routes), so failures may be printed in full.
     const [, origin, artifactPath, kid, publicKey] = args;
     try {
       if (args.length !== 5 || new URL(origin).protocol !== "https:") fail("usage: node scripts/release.mjs verify <https-backend-origin> <jar-path> <key-id> <public-key-base64>");
       const local = await readFile(artifactPath);
       const signed = await (await fetch(new URL("/community/release", origin))).json();
       const manifest = verifyRelease(signed, kid, publicKey, local);
       if (fabricMetadata(local).version !== manifest.version) fail("local JAR version differs from the live manifest");
       if (manifest.expiresAt <= Date.now()) fail("live manifest has expired");
       const response = await fetch(new URL(`/community/artifact?version=${encodeURIComponent(manifest.version)}`, origin));
       if (!response.ok) fail(`artifact download returned ${response.status}`);
       verifyRelease(signed, kid, publicKey, Buffer.from(await response.arrayBuffer()));
       console.log(`Live release verified: ${manifest.version}, ${manifest.size} bytes, expires ${new Date(manifest.expiresAt).toISOString()}`);
     } catch (error) { console.error(`Release verification failed: ${error.message}`); process.exitCode = 1; }
   ```

   The inner `try/catch` is deliberate: the outer catch hides messages, and
   this command needs to say which comparison failed.

3. Extend the existing `check` command (it runs inside `npm test`) with an
   offline test of `verifyRelease`. Add before its final `console.log`:

   ```js
   const pair = generateKeyPairSync("ed25519"), jar = Buffer.from("synthetic artifact");
   const publicKey = pair.publicKey.export({ type: "spki", format: "der" }).toString("base64");
   const live = envelope({ version: "1.2.3", size: jar.length, sha256: createHash("sha256").update(jar).digest("hex") }, pair.privateKey, "pinned");
   assert.equal(verifyRelease(live, "pinned", publicKey, jar).version, "1.2.3");
   assert.throws(() => verifyRelease(live, "other", publicKey, jar));
   assert.throws(() => verifyRelease(live, "pinned", publicKey, Buffer.from("synthetic artifacT")));
   assert.throws(() => verifyRelease({ ...live, payload: encode(Buffer.from(JSON.stringify({ version: "9.9.9", size: jar.length, sha256: "0".repeat(64) }))) }, "pinned", publicKey, jar));
   ```

**Verify**: `node scripts/release.mjs check` → prints
`Sky-Myce release signing check passed.` and exits 0.
**Verify**: `node scripts/release.mjs verify` → prints a line starting with
`Release verification failed: usage:` and exits 1.

### Step 3: Bring `test/live.mjs` up to date and remove its production default

- Line 3: require the argument instead of defaulting to a URL:

  ```js
  if (!process.argv[2]) { console.error("Usage: node test/live.mjs <https backend origin>"); process.exit(2); }
  const endpoint = new URL(process.argv[2]);
  ```

- Health expectation: `{ service: "Sky-Myce relay", version: 3 }`.
- Challenge expectation: `assert.equal(packet.protocol, 3);`.
- Leave the rest (the two WebSocket rejection probes and their close codes
  `4004` / `1008`) unchanged.

**Verify**: `node test/live.mjs` (no argument) → prints the usage line, exit
code 2. Do not run it with a URL.

### Step 4: Point the release instructions at the new command

In `relay/AGENTS.md`, "Mod release order", step 6, append one sentence:

> `node scripts/release.mjs verify <backend origin> <jar> <key id> <public key>`
> does this read-back; the key id and public key are `skyMyceSigningKeyId` and
> `skyMyceSigningPublicKey` in the root `gradle.properties`.

**Verify**: `grep -n "release.mjs verify" relay/AGENTS.md` → one match.

### Step 5: Full check

**Verify**: `npm run check` → exit 0. `npm test` → exit 0.

## Test plan

- New assertions inside `release.mjs check` (step 2.3): matching envelope
  passes; wrong key id, changed artifact byte and swapped payload each throw.
- `npm test` already runs `node scripts/release.mjs check`.

## Done criteria

- [ ] `node -e "console.log(require('./relay/package.json').scripts.deploy)"` (from the repo root) prints `wrangler deploy --env backend --keep-vars --strict`
- [ ] `node relay/scripts/release.mjs check` exits 0
- [ ] `grep -c "skyblock-relay.skyblock-relay.workers.dev" relay/test/live.mjs` prints `0`
- [ ] `grep -c "version: 3" relay/test/live.mjs` prints `1`
- [ ] `npm test` and `npm run check` exit 0 (from `relay/`)
- [ ] `git status --short` lists only the four in-scope files and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- `relay/AGENTS.md` no longer says the backend is deployed with
  `--env backend --keep-vars --strict` (the deploy script must mirror it).
- `release.mjs` no longer has the `envelope` / `fabricMetadata` helpers shown
  above.
- You are tempted to run a deploy, an upload or a command against a production
  URL to "confirm" something. Don't; report instead.

## Maintenance notes

- If the release manifest gains fields that must match the JAR, add them to
  `verifyRelease` and to the `check` assertions.
- The live smoke test's WebSocket close codes (`4004`, `1008`) were not
  re-verified against production in this plan; the operator should run
  `npm run smoke -- https://sky-myce-backend.skyblock-relay.workers.dev` once
  and adjust if the backend answers differently.
- A `publish` command (upload JAR, then manifest, then `verify`) is the natural
  next step; it was left out because it writes to production storage.
