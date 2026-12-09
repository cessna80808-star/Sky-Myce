# Plan 001: The Discord link confirmation page cannot be skipped

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat e5ad836..HEAD -- relay/src/community.ts relay/test/community.mjs`
> If either file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: M
- **Risk**: MED
- **Depends on**: none
- **Category**: security
- **Planned at**: commit `e5ad836`, 2026-11-10

## Why this matters

A player links Discord to their Minecraft account through a browser flow.
The page `/community/oauth/start` names the Minecraft account and says "Only
continue if you started this request". But the next step,
`/community/oauth/authorize`, is a plain GET that works on its own. Someone
can start a flow for **their** Minecraft account and send the `/authorize`
link to another person. If that person approves the ordinary Discord consent
screen (which never mentions Minecraft), their Discord identity is bound to
the sender's Minecraft account, and the sender's game client receives a
session with that Discord account's authority.

After this plan, the only way to reach Discord's consent screen is a
same-site form POST from the confirmation page, carrying a cookie that page
set. A link to `/authorize` no longer does anything.

## Current state

- `relay/src/community.ts` — community HTTP routes. The OAuth browser routes are
  at the end of `handleCommunityRequest` (about lines 544–577).
- `relay/test/community.mjs` — Miniflare test for the community routes; the
  OAuth section is about lines 213–221.

The routes today (`relay/src/community.ts`, about lines 544–561; lines are
long, shortened here with `…`):

```ts
  if (!url.pathname.startsWith("/community/oauth/")) return null;
  if (request.method !== "GET") return html("<p>This connection could not be completed. Start again in Minecraft.</p>", 400);
  if (!env.DISCORD_OAUTH_CLIENT_ID || !env.DISCORD_OAUTH_CLIENT_SECRET || !env.DISCORD_OAUTH_REDIRECT_URI) return html("<p>Browser connection is unavailable. …</p>", 503);
  if (url.pathname === "/community/oauth/start") {
    const flow = url.searchParams.get("flow") ?? "", result = await store.communityOAuthPreview(flow);
    return result.ok ? html(`<h1>Connect Discord</h1><p>Connect your Discord identity to Minecraft account <strong>${htmlEscape(String(result.minecraftName))}</strong>. Only continue if you started this request in Sky-Myce.</p><a href="/community/oauth/authorize?flow=${htmlEscape(encodeURIComponent(flow))}">Continue with Discord</a>`) : html("<p>This connection expired. Start again in Minecraft.</p>", 400);
  }
  if (url.pathname === "/community/oauth/authorize") {
    const cookie = randomToken(), result = await store.communityOAuthBegin(url.searchParams.get("flow") ?? "", cookie);
    if (!result.ok) return html("<p>This connection expired. Start again in Minecraft.</p>", 400);
    const authorization = new URL("https://discord.com/oauth2/authorize");
    for (const [key, value] of Object.entries({ client_id: …, state: String(result.state), prompt: "consent" })) authorization.searchParams.set(key, value);
    return new Response(null, { status: 302, headers: { Location: authorization.toString(), "Cache-Control": "no-store", "Referrer-Policy": "no-referrer",
      "Set-Cookie": `__Host-SkyMyceOAuth=${cookie}; Secure; HttpOnly; SameSite=Lax; Path=/; Max-Age=600` } });
  }
  if (url.pathname !== "/community/oauth/callback" || …) return html("<p>Invalid connection response.</p>", 400);
  const cookie = request.headers.get("Cookie")?.split(";").map(value => value.trim()).find(value => value.startsWith("__Host-SkyMyceOAuth="))?.slice("__Host-SkyMyceOAuth=".length) ?? "";
  const claim = await store.communityOAuthClaim(url.searchParams.get("state") ?? "", cookie), code = url.searchParams.get("code");
```

Facts you need:

- `store.communityOAuthBegin(flow, cookie)` stores a hash of `cookie` on the
  flow and returns `{ ok: true, state }`. `communityOAuthClaim(state, cookie)`
  in the callback only succeeds when the browser presents the same cookie.
  Keep both calls and their arguments; only *where the cookie comes from*
  changes.
- `html(content, status = 200, extra = {})` (same file, about line 512) builds
  the page and sets this header:
  `"Content-Security-Policy": "default-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'"`.
  `extra` is spread last, so passing a `"Content-Security-Policy"` key in
  `extra` replaces it for that one response.
- Browsers apply `form-action` to redirects that follow a form submission. The
  form will POST to this origin and be redirected to `https://discord.com`, so
  the confirmation page (only that page) needs
  `form-action 'self' https://discord.com`.
- The page is sent with `Referrer-Policy: no-referrer`. Under that policy a
  same-origin form POST carries `Origin: null`. **Do not add an `Origin`
  header check** — it would reject every real browser. Use the cookie plus the
  `Sec-Fetch-Site` header as described in step 2.
- A `SameSite=Lax` cookie is not sent on a cross-site POST. That is what stops
  another site from submitting the form on a visitor's behalf.

The test today (`relay/test/community.mjs`, about lines 213–221):

```js
    const oauth = await start('Alice', physical);
    const browser = await mf.dispatchFetch(oauth.browserUrl); assert.equal(browser.status, 200); assert.match(await browser.text(), /Alice/);
    const launch = new URL(oauth.browserUrl).searchParams.get('flow');
    const redirect = await mf.dispatchFetch(`https://community.test/community/oauth/authorize?flow=${launch}`, { redirect: 'manual' }); assert.equal(redirect.status, 302);
    const state = new URL(redirect.headers.get('Location')).searchParams.get('state'), cookie = redirect.headers.get('Set-Cookie').split(';')[0];
    const callbackUrl = `https://community.test/community/oauth/callback?code=synthetic-code&state=${state}`;
    assert.equal((await mf.dispatchFetch(callbackUrl)).status, 400); assert.equal(oauthCalls, 0, 'Unbound OAuth state never reaches token exchange');
    const callback = await mf.dispatchFetch(callbackUrl, { headers: { Cookie: cookie } }); assert.equal(callback.status, 200); assert.equal(oauthCalls, 2);
```

Conventions: this file uses long single-line statements, double quotes and
`const a = …, b = …` declarations. Match that style; do not reformat lines you
are not changing. The relay convention is fail-closed: on any doubt, return
the existing 400 page.

## Commands you will need

Run from `relay/`.

| Purpose | Command | Expected on success |
|---|---|---|
| Install (only if `node_modules/` is missing) | `npm ci` | exit 0 |
| Types | `npm run check` | exit 0, no errors |
| Tests | `npm test` | exit 0 |

`npm test` first runs `wrangler deploy --dry-run` (a local bundle build; it
deploys nothing) and then the local test files.

## Scope

**In scope** (the only files you should modify):
- `relay/src/community.ts` — only the `/community/oauth/` block
- `relay/test/community.mjs` — only the OAuth section

**Out of scope** (do NOT touch):
- `communityOAuthPreview` / `beginOAuth` / `claimOAuth` / `finishOAuth` in the
  store classes — their cookie and state binding is correct.
- The bot fallback code flow (`/community/connect/*`).
- The mod's Kotlin client; `browserUrl` still points at `/community/oauth/start`.
- Any deploy, release or version bump.

## Git workflow

- Branch `advisor/001-discord-link-confirm` from `main`.
- One commit, conventional style as in `git log`, for example:
  `fix(relay): Discord link confirmation cannot be skipped (authorize is a same-site POST)`.
- No AI attribution or co-author trailers.
- The working tree may hold unrelated uncommitted changes (`AGENTS.md`,
  `InGameBrowser.kt`, `GuiVisualBrowserFixture.kt`). Never stage them.
- Do NOT push, deploy or release. The operator does that after review.

## Steps

### Step 1: Allow POST only for `/authorize`, GET only for the other two

Replace the single method check with one that depends on the path:

```ts
  const authorize = url.pathname === "/community/oauth/authorize";
  if (request.method !== (authorize ? "POST" : "GET")) return html("<p>This connection could not be completed. Start again in Minecraft.</p>", 400);
```

**Verify**: `npm run check` → exit 0.

### Step 2: Move the cookie to the confirmation page and make `/authorize` require it

1. Hoist the cookie reader so both `/authorize` and the callback use it. Put
   this once, above the `/start` branch, and delete the identical expression
   from the callback line:

   ```ts
   const oauthCookie = request.headers.get("Cookie")?.split(";").map(value => value.trim()).find(value => value.startsWith("__Host-SkyMyceOAuth="))?.slice("__Host-SkyMyceOAuth=".length) ?? "";
   ```

   In the callback, `communityOAuthClaim(url.searchParams.get("state") ?? "", oauthCookie)`.

2. `/community/oauth/start`: when the preview is ok, create the cookie here and
   render a form instead of a link:

   ```ts
   const cookie = randomToken();
   return html(`<h1>Connect Discord</h1><p>Connect your Discord identity to Minecraft account <strong>${htmlEscape(String(result.minecraftName))}</strong>. Only continue if you started this request in Sky-Myce.</p><form method="post" action="/community/oauth/authorize?flow=${htmlEscape(encodeURIComponent(flow))}"><button type="submit">Continue with Discord</button></form>`, 200,
     { "Set-Cookie": `__Host-SkyMyceOAuth=${cookie}; Secure; HttpOnly; SameSite=Lax; Path=/; Max-Age=600`,
       "Content-Security-Policy": "default-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self' https://discord.com" });
   ```

   Keep the existing expired-flow 400 page for `!result.ok`.

3. `/community/oauth/authorize`: stop creating a cookie. Reject cross-site
   submissions, then bind the cookie the browser sent:

   ```ts
   const site = request.headers.get("Sec-Fetch-Site");
   if (site !== null && site !== "same-origin") return html("<p>This connection expired. Start again in Minecraft.</p>", 400);
   const result = await store.communityOAuthBegin(url.searchParams.get("flow") ?? "", oauthCookie);
   ```

   `communityOAuthBegin` already rejects an empty or malformed cookie
   (`token.test(cookie)`), so a request without the cookie gets the 400 page.
   Return the redirect with status **303** (the correct code after a POST) and
   **without** a `Set-Cookie` header:

   ```ts
   return new Response(null, { status: 303, headers: { Location: authorization.toString(), "Cache-Control": "no-store", "Referrer-Policy": "no-referrer" } });
   ```

**Verify**: `npm run check` → exit 0.
**Verify**: `grep -n "oauth/authorize" relay/src/community.ts` → the only
matches are the path comparison and the form `action`; no `<a href`.

### Step 3: Update and extend the test

In `relay/test/community.mjs`, replace the three lines that fetch
`/authorize` and read the cookie with this sequence (keep the variable names
`state`, `cookie` and `callbackUrl`, which later lines use):

```js
    const cookie = browser.headers.get('Set-Cookie').split(';')[0];
    const launch = new URL(oauth.browserUrl).searchParams.get('flow');
    const authorizeUrl = `https://community.test/community/oauth/authorize?flow=${launch}`;
    assert.equal((await mf.dispatchFetch(authorizeUrl, { redirect: 'manual' })).status, 400, 'A link to authorize does nothing');
    assert.equal((await mf.dispatchFetch(authorizeUrl, { method: 'POST', redirect: 'manual' })).status, 400, 'Authorize needs the confirmation page cookie');
    assert.equal((await mf.dispatchFetch(authorizeUrl, { method: 'POST', redirect: 'manual', headers: { Cookie: cookie, 'Sec-Fetch-Site': 'cross-site' } })).status, 400, 'Cross-site submissions are refused');
    const redirect = await mf.dispatchFetch(authorizeUrl, { method: 'POST', redirect: 'manual', headers: { Cookie: cookie, 'Sec-Fetch-Site': 'same-origin' } }); assert.equal(redirect.status, 303);
    assert.equal(redirect.headers.get('Set-Cookie'), null);
    const state = new URL(redirect.headers.get('Location')).searchParams.get('state');
```

Note that `browser` is the response of `mf.dispatchFetch(oauth.browserUrl)`
two lines earlier; its body is read with `await browser.text()` in an
assertion, which does not prevent reading its headers afterwards. Also add,
right after the existing `assert.match(await browser.text(), /Alice/)`:

```js
    assert.match(browser.headers.get('Content-Security-Policy'), /form-action 'self' https:\/\/discord\.com/);
```

Because `browser.text()` consumes the body, read the header into a variable
before that assertion if the order gives you trouble.

Leave the remaining assertions (unbound callback → 400, bound callback → 200,
one-time state, `oauthCalls` counts) exactly as they are.

**Verify**: `npm test` → exit 0.

## Test plan

- Covered by the edited section of `relay/test/community.mjs`:
  GET `/authorize` → 400; POST without cookie → 400; POST with cookie but
  `Sec-Fetch-Site: cross-site` → 400; POST with cookie → 303 to Discord with a
  `state`; the callback still requires the cookie and still completes the link.
- Pattern: the surrounding lines of the same file.
- Verification: `npm test` → all pass.

## Done criteria

- [ ] `npm run check` exits 0 (from `relay/`)
- [ ] `npm test` exits 0 (from `relay/`)
- [ ] `grep -c "a href=\"/community/oauth/authorize" relay/src/community.ts` prints `0`
- [ ] `grep -c "Sec-Fetch-Site" relay/src/community.ts` prints `1` or more
- [ ] `git status --short` lists only `relay/src/community.ts`, `relay/test/community.mjs` and `plans/README.md` as changed by you
- [ ] `plans/README.md` status row updated

## STOP conditions

- The OAuth block in `relay/src/community.ts` does not match the excerpt above.
- Any existing assertion outside the OAuth section of `community.mjs` starts
  failing.
- You find another caller that links to `/community/oauth/authorize` directly
  (`grep -rn "oauth/authorize" relay/ src/ --include=*.ts --include=*.mjs --include=*.kt`
  should match only the two files in scope).
- `npm test` fails twice after a reasonable fix attempt.

## Maintenance notes

- A person can still be talked into pressing "Continue with Discord" on a page
  that names someone else's Minecraft account. A stronger variant shows a
  second page after Discord login naming both identities and finishes only on
  a second POST. That needs the pending Discord identity stored on the flow
  row; it was left out to keep this change small.
- Real-browser check for the operator after the next backend deploy: start a
  link from the mod, confirm the button reaches Discord (this proves the
  `form-action` header is right), and confirm pasting the old
  `/community/oauth/authorize?flow=…` URL shows the "could not be completed"
  page.
- Reviewer: check that `/authorize` sets no cookie and that the callback still
  reads the same cookie name.
