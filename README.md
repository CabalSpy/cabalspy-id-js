# CabalSpy ID — SocialFi API & SDK

[![npm](https://img.shields.io/npm/v/cabalspy-id.svg)](https://www.npmjs.com/package/cabalspy-id) [![ci](https://github.com/CabalSpy/cabalspy-id-js/actions/workflows/ci.yml/badge.svg)](https://github.com/CabalSpy/cabalspy-id-js/actions/workflows/ci.yml) [![types](https://img.shields.io/npm/types/cabalspy-id.svg)](https://www.npmjs.com/package/cabalspy-id) [![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Official TypeScript SDK and React SocialFi widget for [CabalSpy ID](https://id.cabalspy.xyz). **CabalSpy ID is the SocialFi API for crypto apps**: one SocialFi integration gives your platform login with X, wallets verified by a tiny on-chain payment (no wallet connect, no signatures), reviewed KOL badges, live trades and PnL of your users and a drop-in SocialFi widget for token theses — on **Solana, BNB Chain, Base, Ethereum, Robinhood Chain and Elysium**.

Your platform adds "Login with CabalSpy ID" and receives the user's X profile, verified wallets, KOL badge and full trading stats — PnL, win rate, trades, holdings — for copy trading, leaderboards and social features.

[Website](https://www.cabalspy.xyz/cabalspy-id/) · [Docs](https://docs.cabalspy.xyz/cabalspy-id) · [Sign in](https://id.cabalspy.xyz) · [API dashboard](https://apidashboard.cabalspy.xyz)

```bash
npm install cabalspy-id
```

One package, everything you need:

| | |
|---|---|
| `CabalSpyIDAuth` | OpenID Connect for your server: PKCE, code exchange, refresh, revoke, userinfo, ID token verification (ES256 / JWKS) |
| `cabalspy-id/react` | `<CabalSpyLogin />` button, `<CabalSpyTheses />` widget and `useCabalSpyID()` hook |
| `ThesisClient` | public token thesis API for your own UI in the browser (your public `clientId` + user access token) with `live()` updates |
| `CabalSpyID` | Data API client for `https://api-id.cabalspy.xyz/v1`, typed responses, pagination, live trade stream, white-label platform users, trading competitions, callouts (on request), the Trade Feed and copy trading |
| `verifyWebhook` | Standard Webhooks signature verification |

Zero runtime dependencies: crypto runs on WebCrypto. Works in Node 18+, browsers, Deno, Bun and edge runtimes. ESM and CommonJS.

Everything for developers — instance (client_id), client secrets, redirect URIs, button builder, webhooks, API keys — lives in the [API dashboard](https://apidashboard.cabalspy.xyz), tab **CabalSpy ID**.

## What can you build

- **Social trading feed** — every trade of your users live, with their X profile and PnL
- **Leaderboards** — rank your users by PnL, volume, win rate or trades
- **Copy trading** — follow verified wallets of real, identified traders; every trade of a copied trader arrives as a ready-to-execute instruction sized by the user's settings
- **Token theses** — holders-only opinions on a token with the author's real position, as a SocialFi widget or your own UI
- **Trader profiles** — X profile, verified wallets, holdings, PnL calendar
- **KOL badges** — reviewed badges for influential traders, shown wherever they sign in
- **White-label** — keep your own login, import your users and their wallets, run trading competitions between them

## Packages

One codebase, one version line. The focused packages re-export parts of `cabalspy-id`, so they always behave exactly the same.

| Package | npm | PyPI | What it contains |
|---|---|---|---|
| **cabalspy-id** | [`cabalspy-id`](https://www.npmjs.com/package/cabalspy-id) | [`cabalspy-id`](https://pypi.org/project/cabalspy-id/) | everything below |
| **socialfi-api** ([repo](https://github.com/CabalSpy/socialfi-api)) | [`socialfi-api`](https://www.npmjs.com/package/socialfi-api) | [`socialfi-api`](https://pypi.org/project/socialfi-api/) | the SocialFi API: Data API, Login with CabalSpy ID, trade stream, webhooks (= `cabalspy-id/api`, `cabalspy_id.api`) |
| **socialfi-thesis** ([repo](https://github.com/CabalSpy/socialfi-thesis)) | [`socialfi-thesis`](https://www.npmjs.com/package/socialfi-thesis) | [`socialfi-thesis`](https://pypi.org/project/socialfi-thesis/) | token theses: Data API thesis methods, public thesis client, theses stream (= `cabalspy-id/thesis`, `cabalspy_id.thesis`) |
| **socialfi-widget** ([repo](https://github.com/CabalSpy/socialfi-widget)) | [`socialfi-widget`](https://www.npmjs.com/package/socialfi-widget) | – | the browser SocialFi widgets: login button and theses widget, vanilla and React (= `cabalspy-id/widget`) |

### Entry points

| Import | Contents |
|---|---|
| `cabalspy-id` | everything |
| `cabalspy-id/api` | `CabalSpyID` (incl. white-label, competitions, callouts, Trade Feed and copy trading), `CabalSpyIDStream`, `CalloutsStream`, `CopyTradingStream`, `TradeFeedStream`, `CabalSpyIDAuth`, `verifyWebhook`, `isWebhookEvent`, errors and Data API types |
| `cabalspy-id/thesis` | `CabalSpyID` (thesis methods), `ThesisClient`, `ThesisLive`, `ThesesStream`, thesis types |
| `cabalspy-id/widget` | browser only: `mountLoginButton`, `mountTheses`, `setThesisAccessToken`, `setThesisSignInHandler`, `startLogin`, `onWidgetEvents`, `loadCabalSpyIDWidget` |
| `cabalspy-id/react` (= `cabalspy-id/widget/react`) | `<CabalSpyLogin />`, `<CabalSpyTheses />`, `useCabalSpyID()` |

Classes are shared between entry points (`instanceof` works across them, ESM and CommonJS).

```ts
import { mountLoginButton, mountTheses } from 'cabalspy-id/widget';

mountLoginButton('#login', { clientId: 'csid_...', shape: 'pill', onLogin: ({ idToken }) => sendToBackend(idToken) });
const theses = mountTheses('#theses', { chain: 'solana', mint, clientId: 'csid_...', theme: 'dark', compact: true });
theses.update({ theme: 'light' });
```

## Login button

Plain HTML, no build step:

```html
<div data-csid-login data-client-id="csid_..."></div>
<script src="https://id.cabalspy.xyz/widget.js" async></script>
```

React:

```tsx
import { CabalSpyLogin, useCabalSpyID } from 'cabalspy-id/react';

export function Header() {
  const { user, limited } = useCabalSpyID({ clientId: 'csid_...' });
  return (
    <CabalSpyLogin
      clientId="csid_..."
      scope={['openid', 'profile', 'wallets']}
      theme="dark"
      shape="pill"
      onLogin={({ idToken }) => fetch('/api/session', { method: 'POST', body: JSON.stringify({ idToken }) })}
      onLogout={() => fetch('/api/session', { method: 'DELETE' })}
    />
  );
}
```

`<CabalSpyLogin>` loads `widget.js` once and maps its props to the widget's `data-*` attributes:

| Prop | Attribute | |
|---|---|---|
| `clientId` | `data-client-id` | your instance's client_id (required) |
| `theme`, `color`, `textColor`, `shape`, `size`, `label`, `fullWidth`, `showLogo` | `data-theme` … `data-show-logo` | override the design from the dashboard's button builder |
| `href` | `data-href` | **server apps:** your login route (you run the OIDC flow with your secret) |
| `redirectUri`, `scope` | `data-redirect-uri`, `data-scope` | **browser apps:** the widget runs PKCE itself |
| `user`, `logoutHref` | `data-user`, `data-logout-href` | **server apps:** show the signed-in person's avatar menu |
| `onLogin`, `onLogout`, `onError` | events `csid:login`, `csid:logout`, `csid:error` | |

Browser apps (public clients) get `{ user, idToken, accessToken, expiresIn }` in `onLogin`. **Always send `idToken` to your backend and verify it there** before you trust it:

```ts
import { CabalSpyIDAuth } from 'cabalspy-id';

const auth = new CabalSpyIDAuth({ clientId: 'csid_...' });
const claims = await auth.verifyIdToken(idToken); // ES256 via JWKS: iss, aud, azp, exp
```

`useCabalSpyID({ clientId })` returns `{ user, idToken, accessToken, limited, ready, login(), signOut() }`.

## Server-side login (OpenID Connect)

Authorization code flow with PKCE S256 (required for every client), state and nonce.

```ts
import { CabalSpyIDAuth, isLimited } from 'cabalspy-id';

const auth = new CabalSpyIDAuth({
  clientId: process.env.CSID_CLIENT_ID!,         // csid_...
  clientSecret: process.env.CSID_CLIENT_SECRET,  // csid_sk_... (omit for public clients)
  redirectUri: 'https://your.app/callback',      // registered in the dashboard
});

// GET /login
const login = await auth.createAuthorizationUrl({ scope: ['openid', 'profile', 'wallets', 'offline_access'] });
// keep login.state, login.nonce and login.codeVerifier (session or signed http-only cookie)
redirect(login.url);

// GET /callback
const { tokens, claims } = await auth.handleCallback(request.url, stored);
// checks error, state and iss, exchanges the code, verifies the ID token and its nonce

if (isLimited(claims)) {
  // over your plan's user limit: anonymous sub "anon_...", no profile or wallet data
} else {
  const user = await auth.userinfo(tokens.access_token); // x profile, wallets, onchain
}
```

| Method | |
|---|---|
| `discover()` | the discovery document (cached) |
| `createAuthorizationUrl({ scope?, prompt?, redirectUri?, state?, nonce? })` | returns `{ url, state, nonce, codeVerifier, redirectUri }` |
| `handleCallback(url, { state, nonce, codeVerifier })` | full callback handling, returns `{ tokens, claims }` |
| `exchangeCode({ code, codeVerifier, redirectUri? })` | `POST /oauth/token`, authorization_code |
| `refresh(refreshToken)` | `POST /oauth/token`, refresh_token. Tokens rotate: store the new one; reusing an old one revokes the chain |
| `revoke(token)` | `POST /oauth/revoke` |
| `userinfo(accessToken)` | `GET /oauth/userinfo` |
| `verifyIdToken(idToken, { nonce?, maxAge? })` | ES256 signature via JWKS, iss, aud, azp, exp, nonce |
| `verifyAccessToken(accessToken)` | for access tokens your frontend sends to your API (`typ: at+jwt`) |

Scopes: `openid` `profile` `wallets` `onchain` `thesis` `offline_access` (`thesis`: post theses and replies, react and report in the user's name). Client authentication: `client_secret_basic` (default with a secret), `client_secret_post`, `none` (public clients). Access and ID tokens live 15 minutes; refresh tokens 30 days of inactivity, 90 days absolute.

**Users over the plan's limit can always sign in.** Their token carries an anonymous `sub` (`anon_...`), `limited: true` and `reason: "plan_user_limit"`, and no profile or wallet data, until the platform upgrades. `isLimited(claims)` checks both.

A runnable server is in [examples/login-server.mjs](examples/login-server.mjs).

## Users without X

People can sign in to CabalSpy ID with **X, Telegram or Google**. Accounts without X can do everything except earn the KOL badge, and connecting X later fills in their profile. For them:

| Field | With X | Without X |
|---|---|---|
| `preferred_username` (claims) / `username` | X handle, e.g. `alice` | `tg.<telegram name>` (Telegram) or `id.<hex>` (Google) — always contains a dot |
| `x` (userinfo, `/v1/profile`) | X profile / stats | `null` |
| `twitter` (profiles, trading profile blocks, leaderboards) | `https://x.com/<handle>` | `null` |
| `telegram` (profiles, trading profile blocks, leaderboards) | `https://t.me/<name>` or `""` | `https://t.me/<name>` or `""` |
| `name`, `picture` / `image_url` | from X | from Telegram or Google |

`profile_url` (`https://id.cabalspy.xyz/u/<handle>`) works for everyone. Thesis authors use the same handles.

```ts
import { hasX, handleKind } from 'cabalspy-id';

hasX(claims);              // false for Telegram/Google sign-ins
handleKind('tg.alice');    // 'telegram'
const xLink = profile.twitter ?? null; // never build x.com links from tg./id. handles
```

## Data API

```ts
import { CabalSpyID } from 'cabalspy-id';

const csid = new CabalSpyID({ apiKey: process.env.CABALSPY_API_KEY });

const me = await csid.me(); // instance, plan, rate limit, users with data

// The person who just signed in: look them up by the `sub` of their ID token
const profile = await csid.profile({ csid_id: claims.sub });
const wallet = profile.wallets.find((w) => w.chains.includes('solana'))!;

// Full trading profile for a period, same numbers as the CabalSpy API
const t = await csid.tracker({ blockchain: 'solana', address: wallet.address, period: '7d' });
console.log(t.period_stats.realized_pnl_usd, t.period_win_rate_distribution.win_rate_percentage);

// Your users ranked by PnL
const board = await csid.leaderboard({ blockchain: 'solana', period: '7d', sort: 'pnl_usd', limit: 25 });
```

The API key is the **same key as the CabalSpy API**, with the per-key toggle "CabalSpy ID" enabled on the API keys page. A key sees **its instance only**: users that signed in to its apps, within the plan's user limit. `scope: 'global'` (every CabalSpy ID user) is Enterprise only.

| Method | Endpoint |
|---|---|
| `health()` | `GET /v1/health` (no key needed) |
| `me()` | `GET /v1/me` |
| `users({ limit?, kol?, cursor?, scope? })` | `GET /v1/users` |
| `profile({ username } \| { csid_id } \| { address })` | `GET /v1/profile` |
| `walletLookup(address)` | `GET /v1/wallets/lookup` |
| `tracker({ blockchain, address, period? })` | `GET /v1/wallets/tracker` |
| `history({ blockchain, address, limit?, cursor?, mint? })` | `GET /v1/wallets/history` |
| `holdings({ blockchain, address })` | `GET /v1/wallets/holdings` |
| `pnlCalendar({ blockchain, address })` | `GET /v1/wallets/pnl_calendar` |
| `leaderboard({ blockchain, period?, sort?, limit?, cursor?, scope? })` | `GET /v1/wallets/leaderboard` |
| `latestTransactions({ blockchain?, limit? })` | `GET /v1/transactions/latest` |

Chains: `solana`, `bnb`, `base`, `eth`, `rh`, `elysium`. Periods: `6h`, `1d`, `7d`, `30d`. Leaderboard sorts: `volume`, `pnl`, `pnl_usd`, `win_rate`, `trades`. Every response is fully typed.

If your account has several CabalSpy ID instances, pass `instance: 'csid_...'` (the client_id) to the constructor.

### Pagination

Async iterators follow `next_cursor` for you:

```ts
for await (const user of csid.iterUsers({ kol: true })) console.log(user.username);
for await (const trade of csid.iterHistory({ blockchain: 'solana', address })) console.log(trade.tx_signature);
for await (const entry of csid.iterLeaderboard({ blockchain: 'base', period: '30d' })) console.log(entry.rank);
```

For whole pages with metadata, use the `*Raw` methods (`usersRaw`, `historyRaw`, `leaderboardRaw`) with `csid.pages()`.

### Errors

Every failure is a typed subclass of `CabalSpyIDError` carrying `.code`, `.status`, `.requestId`, `.docs` (a link to the error's documentation), and for validation errors `.parameter` and `.allowed`.

```ts
import { NotFoundError, PlanUserLimitError, RateLimitError } from 'cabalspy-id';

try {
  await csid.profile({ csid_id: claims.sub });
} catch (err) {
  if (err instanceof PlanUserLimitError) return showUpgradeNotice(); // anon_ sub: no data until you upgrade
  if (err instanceof NotFoundError) return null;                     // not one of your users
  if (err instanceof RateLimitError) console.log(err.retryAfter);
  throw err;
}
```

| Class | Status | Codes |
|---|---|---|
| `BadRequestError` | 400 | `missing_parameter`, `invalid_parameter`, `instance_required`; Trade Feed: `cannot_add_self` |
| `AuthenticationError` | 401 | `missing_api_key` |
| `PermissionError` | 403 | `invalid_api_key`, `product_not_enabled`, `no_instance`, `scope_not_allowed`; Trade Feed and copy trading: `consent_required`, `trading_private` |
| `PlanUserLimitError` | 403 | `plan_user_limit` |
| `FeatureNotEnabledError` | 403 | `feature_not_enabled` (an extra such as callouts is not switched on) |
| `NotFoundError` | 404 | `profile_not_found`, `wallet_not_found`, `instance_not_found`, `platform_user_not_found`, …; copy trading: `trader_not_found`, `not_in_trade_feed`, `not_found`; Trade Feed: `trader_not_found` |
| `ConflictError` | 409 | white-label and competitions: `self_managed`, `already_linked`, `last_wallet`, `competition_full`, …; callouts: `already_called`; copy trading: `copy_managed_elsewhere`, `already_reported`, `trade_feed_full`; Trade Feed: `trade_feed_full` |
| `UnprocessableError` | 422 | `no_price` (callouts) |
| `RateLimitError` | 429 | `rate_limit_exceeded`, `rate_limited` (also the Trade Feed's 120 changes per hour; not retried) |
| `CalloutCooldownError` | 429 | `callout_cooldown` (a `RateLimitError`; not retried) |
| `ServerError` | 5xx | `internal_error`, `service_unavailable` |
| `ConnectionError` | – | network failure, timeout |
| `OAuthError` | 4xx | OAuth errors from the login endpoints (`invalid_grant`, `invalid_client`, …) |
| `TokenVerificationError` | – | ID / access token failed verification |
| `WebhookVerificationError` | – | webhook signature or timestamp invalid |
| `PlatformImportError` | – | `importAllPlatformUsers()` stopped; carries `result` and `pending` |

`429`, `5xx` and network errors are retried with exponential backoff (default 2 retries); `Retry-After` wins. POSTs are only retried after the API's own rate limit (`rate_limit_exceeded`), never after `callout_cooldown`. The rate limit of the last call is in `csid.lastRateLimit` (`X-RateLimit-Limit/Remaining/Reset`).

## White-label (platform users)

Keep your own login. Your platform imports its users — by **your own user id** (`external_id`) — together with the wallets they already have (Privy, Dynamic, any provider), and uses their trades, PnL, leaderboards and trading competitions through the Data API. No CabalSpy ID sign-in for your users, no wallet connect. The same API key, errors and rate limit as the rest of the Data API; a key only reaches the users of its own instance.

```ts
import { CabalSpyID, PlatformImportError } from 'cabalspy-id';

const csid = new CabalSpyID({ apiKey: process.env.CABALSPY_API_KEY });

// One user, created or updated (every new user needs at least one wallet)
const user = await csid.createPlatformUser({
  external_id: 'user_1001',
  display_name: 'Alice',
  wallets: [{ address: '7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU', source: 'privy' }],
});

// Any number of users: chunks of 1,000, 429s retried, one aggregated result
const { summary, results } = await csid.importAllPlatformUsers(allMyUsers, {
  onProgress: ({ done, total }) => console.log(`${done}/${total}`),
});

// A profile page in one call, a leaderboard of your users with your ids
const profile = await csid.platformUserProfile({ external_id: 'user_1001', period: '30d' });
const board = await csid.platformLeaderboard({ blockchain: 'solana', period: '7d', sort: 'pnl_usd' });
board.leaderboard.forEach((e) => console.log(e.rank, e.external_id, e.period_stats.realized_pnl_usd));

// A trading competition between your users
const comp = await csid.createCompetition({ name: 'Weekly PnL', chain: 'solana', metric: 'pnl_usd', duration_hours: 168 });
await csid.joinCompetition({ id: comp.id, external_id: 'user_1001' });
const { standings, final } = await csid.competitionStandings({ id: comp.id });
```

Everywhere else in the Data API, `external_id` works in place of `csid_id`. A runnable tour is in [examples/white-label.mjs](examples/white-label.mjs).

**Wallets.** Imported wallets are not payment-verified, but they count (tracking, data, leaderboards) unless you set `wallet_trust: 'verified_only'`. Each wallet carries a `status`: `verified`, `active`, `needs_verification`, `verified_elsewhere` (another account verified the address: whoever verifies an address owns it) or `pending`. The payment verification stays available as a badge (`startWalletVerification`). At most 10 wallets per request, 5 Solana and 5 EVM wallets per user; an EVM address without `chains` is added on every EVM chain.

**Import.** `importPlatformUsers(users)` is one call (max 1,000 users). `importAllPlatformUsers(users, options?)` takes any number: it splits them into chunks of at most 1,000 users and under 1 MB, retries a chunk after HTTP 429 (honouring `Retry-After`), sends items the server rejected with `rate_limited` (more than 2,000 new users per minute) again after `rateLimitedItemDelayMs` (60 s), and never sends a chunk again that succeeded. Each user is handled on its own; `results` (in input order) say `created`, `updated`, `unchanged` or `rejected` with an `error` (`plan_user_limit`, `wallet_required`, `invalid_address`, …). Any other error stops the import with a `PlatformImportError` carrying `result` (so far) and `pending` (the users still to import); importing them again is safe.

| Method | Endpoint |
|---|---|
| `createPlatformUser({ external_id, wallets, display_name?, avatar_url? })` | `POST /v1/platform-users` (201 created / 200 updated) |
| `importPlatformUsers(users)` / `importAllPlatformUsers(users, options?)` | `POST /v1/platform-users/import` |
| `platformUser(externalId \| { csid_id })` | `GET /v1/platform-users` |
| `updatePlatformUser({ external_id, display_name?, avatar_url? })` | `POST /v1/platform-users/update` |
| `platformUsers({ limit?, cursor? })` / `iterPlatformUsers()` | `GET /v1/platform-users/list` |
| `deletePlatformUser(externalId)` | `POST /v1/platform-users/delete` |
| `addPlatformUserWallets({ external_id, wallets })` | `POST /v1/platform-users/wallets/add` |
| `deletePlatformUserWallet({ external_id, address })` | `POST /v1/platform-users/wallets/delete` |
| `startWalletVerification({ external_id, chain, address })` | `POST /v1/platform-users/wallets/verify` |
| `walletVerification(id)` / `walletVerificationQr(id)` (SVG) / `cancelWalletVerification(id)` | `GET .../wallets/verification`, `GET .../verification/qr`, `POST .../verification/cancel` |
| `platformUserProfile({ external_id, period? })` | `GET /v1/platform-users/profile` |
| `platformLeaderboard({ blockchain, period?, sort?, limit?, cursor?, trust? })` / `iterPlatformLeaderboard()` | `GET /v1/platform-users/leaderboard` |
| `platformSettings()` / `updatePlatformSettings({ white_label?, data_scope?, wallet_trust?, leaderboard_trust?, claim_links?, telegram_alerts? })` | `GET` / `POST /v1/platform-users/settings` |
| `inboundStatus()` / `enableInbound()` / `disableInbound()` | `GET /v1/platform-users/inbound`, `POST .../inbound/enable`, `POST .../inbound/disable` |
| `platformUserSession(externalId)` | `POST /v1/platform-users/session` (15-minute token for the verify widget) |
| ~~`platformUserClaimLink()`~~ | removed: 410 `claim_removed` (one CabalSpy ID per person, see below) |
| `connectPlatformUserX({ external_id, return_url })` / `disconnectPlatformUserX(externalId)` | `POST /v1/platform-users/x/connect`, `.../x/disconnect` |
| `linkPlatformUserTelegram(externalId)` / `platformUserTelegram(externalId)` / `unlinkPlatformUserTelegram(externalId)` | `POST .../telegram/link`, `GET .../telegram`, `POST .../telegram/unlink` |
| `platformUserKol(externalId)` / `requestPlatformUserVolumeCheck(externalId)` / `applyPlatformUserKol(externalId)` | `GET .../kol`, `POST .../kol/volume-check`, `POST .../kol/apply` |

Every method that takes one user accepts the `external_id` as a string or `{ external_id }` / `{ csid_id }`.

**Inbound URL.** `enableInbound()` returns a secret URL (shown once) that your platform or auth provider calls on sign-up, with no API key. It understands the SDK's own format (`InboundEvent`: `{ event: 'user.created' | 'user.updated' | 'wallet.added' | 'user.deleted', external_id, wallets, display_name?, avatar_url? }`) and Privy, Dynamic and generic payloads (user id from `user.id` / `data.userId` / `userId` / `data.id`, wallets from every address field). Business errors come back as `{ accepted: false, error }` (`InboundEventResult`), so providers do not retry them forever.

**Claim.** With claim links on (`claim_links`, default off for `white_label` instances), `platformUserClaimLink()` gives a 24-hour link that takes the account into the person's own CabalSpy ID. After that they manage it themselves (`account_claimed`, 409) and `deletePlatformUser()` only removes the link.

### Trading competitions

Competitions between your platform users: at most 5 scheduled + running per account. A competition starts at `starts_at` (or at once) once `min_participants` joined, then runs for `duration_hours`. Every participant competes with all wallets that count on the competition's chains (`wallet_trust: 'verified_only'`: payment-verified ones only); traders below `min_trades` / `min_volume_usd` are listed but not ranked. Standings update every 5 minutes and freeze at the end. Rules can change at any time, also while running; every change is recorded (`changes`, `rules_version`).

| Method | Endpoint |
|---|---|
| `createCompetition({ name, chain \| chains, metric, duration_hours, starts_at?, min_participants?, max_participants?, min_trades?, min_volume_usd?, wallet_trust?, enrollment?, late_join?, qualification?, prize_pool?, prizes?, description? })` | `POST /v1/competitions` |
| `competitions({ status?, limit?, offset? })` / `iterCompetitions()` | `GET /v1/competitions` |
| `competition(id)` | `GET /v1/competitions/detail` |
| `updateCompetition({ id, ...fields, note? })` / `cancelCompetition(id)` | `POST /v1/competitions/update`, `.../cancel` |
| `joinCompetition({ id, external_id })` / `leaveCompetition({ id, external_id })` | `POST /v1/competitions/join`, `.../leave` |
| `competitionParticipants({ id, limit?, offset? })` / `iterCompetitionParticipants()` | `GET /v1/competitions/participants` |
| `excludeCompetitionParticipant({ id, external_id, reason? })` / `includeCompetitionParticipant({ id, external_id })` | `POST /v1/competitions/exclude`, `.../include` |
| `competitionStandings({ id, only?, limit?, offset? })` / `iterCompetitionStandings()` | `GET /v1/competitions/standings` |
| `previewCompetitionPrizes({ prize_pool, traders? })` | `POST /v1/competitions/prizes/preview` |

Metrics: `pnl_usd`, `pnl`, `volume_usd`, `volume`, `trades`, `win_rate` (callout competitions: see [Callouts](#callouts-on-request)). Status: `scheduled`, `waiting` (start time passed, not enough participants), `running`, `ended`, `cancelled`. `enrollment: 'all_users'` enters every platform user.

**Chains.** `chain: 'solana'` for one chain, `chains: ['solana', 'bnb']` for several, `chain: 'all'` for every chain. Trades on several chains are added up in USD, so `pnl` and `volume` (native currency) need a competition on one chain.

**Requirements and prizes.** `qualification` sets what a trader needs to receive a prize, while everybody still ranks. `prize_pool` splits a pool over as many places as you want. The standings then carry `qualified`, `prize` (of the place) and `payout` (what the trader gets as things stand). CabalSpy ID computes the prizes, it does not pay them out.

```ts
const prize_pool = {
  amount: 10_000,
  currency: 'USDC',
  winners: { percent: 20, min: 3 },
  split: [{ from: 1, percent: 30 }, { from: 2, percent: 20 }, { from: 3, to: null, percent: 50 }],
};
const { previews } = await csid.previewCompetitionPrizes({ prize_pool, traders: [100, 1000] });

const cup = await csid.createCompetition({
  name: 'Volume cup', chains: ['solana', 'bnb', 'elysium'], metric: 'volume_usd', duration_hours: 168,
  qualification: { min_tokens: 10, min_trading_days: 5, min_trade_usd: 10 },
  prize_pool,
});
const { standings: winners } = await csid.competitionStandings({ id: cup.id, only: 'winners' });
```

**Linked accounts and wash trading.** Each standings entry has `flags`, for example `shared_wallet`, `shared_funding` or `round_trips`. They are hints and never change the ranking. You decide: `excludeCompetitionParticipant()` takes somebody out, also after the end, and everybody below moves up.

### Webhooks and errors

**One person, one CabalSpy ID.** You may create an account for your user, but the person owns it: when they connect X or Telegram, or verify a wallet, that their own CabalSpy ID already holds, your link moves there (`platform_user.merged` with the new `csid_id`; your `external_id` stays), and once they sign in themselves they manage profile, X and Telegram (`platform_user.self_managed`, `self_managed: true`). Wallets you report stay yours: other platforms do not see them.

New webhook events: `platform_user.created`, `platform_user.merged`, `platform_user.self_managed`, `platform_user.x_connected`, `platform_user.telegram_linked`, `wallet.added`, `verification.expired`, and at instance level (no `sub`) `competition.started`, `competition.updated`, `competition.standings`, `competition.ended`. `isWebhookEvent(event, type)` narrows a verified event to its typed `data`; `verifyTypedWebhook()` returns a union you can `switch` on:

```ts
import { isWebhookEvent, verifyWebhook } from 'cabalspy-id';

const event = await verifyWebhook({ payload: rawBody, headers: req.headers, secret: process.env.CSID_WEBHOOK_SECRET! });
if (isWebhookEvent(event, 'platform_user.created')) console.log(event.data.sub, event.data.wallets);
if (isWebhookEvent(event, 'competition.ended')) console.log(event.data.cancelled ? 'cancelled' : event.data.results);
```

White-label error codes use the existing classes, plus `ConflictError` (409): `account_claimed`, `too_many_wallets`, `wallet_already_verified`, `last_wallet`, `kol_badge`, `x_required`, `kol_not_eligible`, `volume_check_unavailable`, `competition_limit`, `competition_closed`, `competition_full`, `late_join_closed`. Also `platform_user_not_found`, `verification_not_found`, `competition_not_found` (404, `NotFoundError`), `wallet_required`, `invalid_address`, `invalid_return_url` (400, `BadRequestError`), `claim_disabled` (403, `PermissionError`), `plan_user_limit` (403, `PlanUserLimitError`: no new user fits in your plan; sandbox and development instances hold 25 platform users) and `rate_limited` (429, `RateLimitError`).

## Callouts (on request)

Callouts are an extra: **CabalSpy switches them on per instance on request** (callout competitions come with them). Without it, every callout call throws `FeatureNotEnabledError` (403 `feature_not_enabled`); `(await csid.me()).features` lists the extras that are on.

A user calls a token: its price and market cap are stamped at that moment and tracked.

- **First 24 hours:** read every minute; then that day is scored on price candles (`callout.scored`, `first_day`).
- **After that:** read every 5 minutes while the token is active, and each day's 5-minute candles are added to the peak. Tracking stops after 24 hours in a row below a $10k market cap (`tracking.below_10k_since` shows the clock; `callout.final`).
- **Score:** `score_x` is the peak multiple since the call (highest price against the entry). `at_call`, `now` and `peak` carry price, market cap and multiple.

```ts
import { CabalSpyID, CalloutCooldownError } from 'cabalspy-id';

const csid = new CabalSpyID({ apiKey: process.env.CABALSPY_API_KEY });

try {
  const c = await csid.createCallout({ external_id: 'user_1001', chain: 'solana', mint, note: 'Breakout incoming' });
  console.log(c.at_call.market_cap_usd, c.tracking.phase); // 'first_day'
} catch (err) {
  if (err instanceof CalloutCooldownError) console.log(`next callout in ${err.retryAfter} s`); // never auto-retried
  else throw err;
}

const markers = await csid.callouts({ chain: 'solana', mint, limit: 50 });          // newest first
const stats = await csid.calloutStats({ external_id: 'user_1001' });               // per 6h / 1d / 7d / 30d
const board = await csid.calloutLeaderboard({ period: '7d', sort: 'avg_peak_x' });  // your callers ranked

const live = csid.calloutsStream({ chain: 'solana' });
live.on('callout.milestone', (c) => console.log(c.token.symbol, `${c.milestone_x}x`));
await live.connect();
```

| Method | Endpoint |
|---|---|
| `createCallout({ external_id \| csid_id, chain, mint, note? })` | `POST /v1/callouts` (201) |
| `removeCallout(id \| { id, reason? })` | `POST /v1/callouts/remove` (moderation; leaves every list and statistic) |
| `callouts({ chain?, mint?, external_id? \| csid_id?, since?, until?, limit?, cursor? })` / `calloutsRaw()` / `iterCallouts()` | `GET /v1/callouts` (newest first; `mint` needs `chain`) |
| `callout(id)` | `GET /v1/callouts/item` |
| `calloutStats(externalId \| { external_id \| csid_id, hit_x? })` | `GET /v1/callouts/stats` |
| `calloutLeaderboard({ period?, chain?, sort?, min_callouts?, hit_x?, limit?, cursor? })` / `calloutLeaderboardRaw()` / `iterCalloutLeaderboard()` | `GET /v1/callouts/leaderboard` |
| `calloutSettings()` / `updateCalloutSettings({ who?, require_holding?, cooldown_minutes? })` | `GET` / `POST /v1/callouts/settings` |
| `calloutsStream({ chain?, mint? })` | `WSS /v1/callouts/stream` |

**Stats and leaderboard.** Per period (`6h`, `1d`, `7d`, `30d`: callouts made in that period): `callouts`, `avg_peak_x`, `median_peak_x`, `best_peak_x`, `sum_peak_x`, `hits` and `hit_rate` (percent reaching `hit_x`, default 2); stats add `avg_now_x` and `tracking`. Leaderboard sorts: `avg_peak_x` (default), `best_peak_x`, `sum_peak_x`, `hit_rate`, `callouts`, `median_peak_x`; each entry carries the caller (`author`) and their `best_call`.

**Settings.** `who`: `all` (default) or `kol_only`; `require_holding` (default `true`: only holders of the token can call it); `cooldown_minutes` between two callouts of one user (0-10080, default 360).

**Stream.** `calloutsStream()` (at most 5 connections per key) emits `callout.created`, `callout.update` (a new read: `price_usd`, `market_cap_usd`, `x`, `peak_x`), `callout.milestone` (the callout plus `milestone_x`: 2, 3, 5, 10, 20, 50, 100), `callout.scored`, `callout.final` and `callout.removed`; it reconnects like the other streams and works with `for await (const { event, data } of stream)`.

**Webhooks** (instance level, no `sub`): `callout.created`, `callout.milestone` (`data.milestone_x`), `callout.scored` (`data.callout.first_day`) and `callout.final`, each with `data.callout`. They are typed in `WebhookEventDataMap`, so `isWebhookEvent(event, 'callout.milestone')` narrows `event.data`.

**Errors.** `CalloutCooldownError` (429 `callout_cooldown`, a `RateLimitError` with `retryAfter`; never retried automatically), `ConflictError` `already_called` (the user called this token less than 24 hours ago), `PermissionError` `not_a_holder`, `kol_only`, `invalid_account`, `posting_paused`, `NotFoundError` `callout_not_found`, `UnprocessableError` (422 `no_price`: the token has no market price yet), `ServerError` `service_unavailable` (the price could not be read; try again), `FeatureNotEnabledError` (403 `feature_not_enabled`).

**Callout competitions.** `createCompetition({ kind: 'callouts', … })` ranks the callouts each participant makes during the competition by their peak multiple. Metrics: `avg_peak_x`, `best_peak_x`, `sum_peak_x`, `hit_rate`, `callouts`; `chain` may be `'all'`; `min_callouts` replaces `min_trades` / `min_volume_usd` and `hit_x` sets the hit multiple (default 2). The kind cannot change later. Standings rows carry the callout stats and `best_call`.

```ts
const comp = await csid.createCompetition({
  kind: 'callouts', name: 'Caller of the week', chain: 'all', metric: 'avg_peak_x', duration_hours: 72, min_callouts: 3,
});
```

A runnable tour is in [examples/callouts.mjs](examples/callouts.mjs).

## Trade Feed

A user's **Trade Feed** is the traders they follow: every trade and thesis of those traders, alerts filtered per trader, and the [copy settings](#copy-trading). Read and manage it from your backend in the user's name: a person who signed in to your app with the scope `trade_feed` (else `PermissionError` `consent_required`), or one of your platform users, within your plan's user limit. Every method takes the user as an `external_id` string or `{ external_id | csid_id }`; a trader is a handle (with or without @) or a csid_id, or `trader_external_id` for one of your platform users.

```ts
import { CabalSpyID, ConflictError, PermissionError } from 'cabalspy-id';

const csid = new CabalSpyID();

// Add @MazeCCC to user_1001's Trade Feed: alerts for buys from 0.5 SOL, no sells
try {
  const r = await csid.addTradeFeedTrader({ external_id: 'user_1001', trader: '@MazeCCC', min_sol: 0.5, notify_sells: false });
  console.log(r.created, r.settings.min_native);                      // true on HTTP 201, false when already there
} catch (err) {
  if (err instanceof PermissionError) console.log(err.code);         // consent_required, trading_private
  else if (err instanceof ConflictError) console.log(err.code);      // trade_feed_full: 300 traders
  else throw err;
}

for await (const item of csid.iterTradeFeed({ external_id: 'user_1001', filter: 'buys' })) {
  if (item.type === 'trade') console.log(item.trader.username, item.trade.side, item.trade.symbol, item.trade.label);
}

const { data: traders, pagination } = await csid.tradeFeedTradersRaw('user_1001');  // pagination.total / .max
await csid.removeTradeFeedTrader({ external_id: 'user_1001', trader: 'MazeCCC' });   // also ends copying
```

| Method | Endpoint |
|---|---|
| `tradeFeed(externalId \| { external_id \| csid_id, filter?, limit?, cursor? })` / `tradeFeedRaw()` / `iterTradeFeed()` | `GET /v1/trade-feed` |
| `tradeFeedTraders(externalId \| { external_id \| csid_id, limit?, cursor? })` / `tradeFeedTradersRaw()` / `iterTradeFeedTraders()` | `GET /v1/trade-feed/traders` |
| `addTradeFeedTrader({ external_id \| csid_id, trader \| trader_external_id, notify_buys?, notify_sells?, notify_theses?, min_sol?, min_bnb?, min_eth?, muted? })` | `POST /v1/trade-feed/traders` |
| `removeTradeFeedTrader({ external_id \| csid_id, trader \| trader_external_id })` | `POST /v1/trade-feed/traders/delete` |
| `tradeFeedNotifications(externalId \| { external_id \| csid_id, limit?, cursor? })` / `tradeFeedNotificationsRaw()` / `iterTradeFeedNotifications()` | `GET /v1/trade-feed/notifications` |
| `tradeFeedStream()` | `WSS /v1/trade-feed/stream` |

**The feed** (`TradeFeedItem`, newest first; `filter` `all`, `buys`, `sells` or `theses`; `limit` 1-100, default 30): trade items (`type: 'trade'`: `trader`, `trade` with `side`, `label` (`new`, `add`, `partial`, `close`, `sell`), `sold_percent`, `amount_native` in `currency`, `amount_usd`, `price_usd`, `pnl_usd` / `pnl_percent` for sells with a known entry, `wallet`, `tx_signature` and explorer links) and thesis items (`type: 'thesis'`, `id` `h` + the thesis id). An item's `id` is the same in the feed, the webhook, the stream and the notifications. Traders who keep their trading private are left out.

**Traders** (`TradeFeedTrader`, most recently added first; `limit` 1-300, default 100): `trader`, `trading_public`, `added_at`, `in_trade_feeds` and `settings` (`notify_buys`, `notify_sells`, `notify_theses`, `min_native` `{ SOL, BNB, ETH }`, `muted`, and `copy`, the `CopySettings`). `addTradeFeedTrader` uses the user's default alert settings unless you pass others; for a trader already there it updates what you pass. `min_*` are 0 to 1,000,000 (0 = every trade).

**Notifications** (`TradeFeedNotification`, `limit` 1-100, default 50): every alert that passed the user's filters, with `id`, `event` (`trade_feed.trade` / `trade_feed.thesis`), a ready-made `text`, `created_at` and the item as `data`. Useful as an inbox when you do not use webhooks.

**Errors.** `BadRequestError` `cannot_add_self`; `PermissionError` `consent_required`, `trading_private`; `PlanUserLimitError` `plan_user_limit` (an `anon_` id); `NotFoundError` `trader_not_found`, `platform_user_not_found`; `ConflictError` `trade_feed_full` (300 traders); `RateLimitError` `rate_limited` (more than 120 changes of a user's Trade Feed in an hour; not retried).

**Stream and webhooks.** `tradeFeedStream()` (at most 5 connections per key) emits `trade_feed.trade` and `trade_feed.thesis` once per event (not per user): the item plus `recipients` (csid_ids of your users whose filters let it through) and `recipients_external` (your own ids of those who are platform users), typed as `TradeFeedTradeEvent` / `TradeFeedThesisEvent`. It reconnects like the other streams and works with `for await (const { event, id, data } of stream)` (`id` is the event id). Events made while disconnected are not replayed: read the notifications or the feed to catch up. The webhooks `trade_feed.trade` / `trade_feed.thesis` carry the same `data` and are typed in `WebhookEventDataMap`.

```ts
const tf = csid.tradeFeedStream();
tf.on('trade_feed.trade', (item) => {
  for (const user of item.recipients_external) notify(user, `${item.trader.username} ${item.trade.side} ${item.trade.symbol}`);
});
await tf.connect();
```

A runnable tour is in [examples/trade-feed.mjs](examples/trade-feed.mjs).

## Copy trading

Every trade of a trader one of your users copies becomes a **ready-to-execute instruction** for that user, sized by their copy settings for that trader. CabalSpy ID never holds keys and never executes: your app executes the instruction with the user's wallet and reports what happened. It needs the user's consent with the scope `trade_feed` (else `PermissionError` `consent_required`); a copied trader is in the user's Trade Feed.

```ts
import { CabalSpyID, ConflictError } from 'cabalspy-id';

const csid = new CabalSpyID();

// Copy @ctkol for user_1001: $25 per buy, at most $20, buys and sells, 1.5 % price limit
try {
  await csid.updateCopyTradingSettings({
    external_id: 'user_1001', trader: 'ctkol',
    enabled: true, mode: 'fixed_usd', amount_usd: 25, max_usd: 20, sides: 'both', slippage_bps: 150,
  });
} catch (err) {
  if (err instanceof ConflictError) console.log(err.code); // copy_managed_elsewhere: another platform copies this trader
}

const settings = await csid.copyTradingSettings('user_1001');                    // every trader in the Trade Feed
const one = await csid.copyTradingSettings({ external_id: 'user_1001', trader: 'ctkol' });

const live = csid.copyTradingStream();                                            // or the webhook copy_trade.instruction
live.on('copy_trade.instruction', async (i) => {
  const sig = await execute(i.external_id ?? i.csid_id, i.action);               // your swap, before i.expires_at
  await csid.reportCopyInstruction(sig
    ? { id: i.id, status: 'executed', tx_signature: sig, executed_amount_usd: i.action.amount_usd ?? undefined }
    : { id: i.id, status: 'failed', note: 'insufficient balance' });
});
await live.connect();
```

| Method | Endpoint |
|---|---|
| `copyTradingSettings(externalId \| { external_id \| csid_id, trader? \| trader_external_id? })` | `GET /v1/copy-trading/settings` (a list, or one setting with a trader) |
| `updateCopyTradingSettings({ external_id \| csid_id, trader \| trader_external_id, enabled?, mode?, amount_usd?, percent?, max_usd?, sides?, slippage_bps? })` | `POST /v1/copy-trading/settings` |
| `copyInstructions({ external_id? \| csid_id?, status?, limit?, cursor? })` / `copyInstructionsRaw()` / `iterCopyInstructions()` | `GET /v1/copy-trading/instructions` (newest first) |
| `copyInstruction(id)` | `GET /v1/copy-trading/instructions/item` |
| `reportCopyInstruction({ id, status, tx_signature?, executed_amount_usd?, note? })` | `POST /v1/copy-trading/instructions/status` |
| `copyTradingStream()` | `WSS /v1/copy-trading/stream` |

**Settings** (`CopySettings`, per user and trader): `enabled`, `mode` (`fixed_usd`: every buy is `amount_usd`, default 50; `percent`: `percent` % of the trader's buy in USD, default 100, at most 1000), `max_usd` (cap per buy; `null` removes it), `sides` (`buys` or `both`, default `both`), `slippage_bps` (1-5000, default 300). Only what you pass changes; the trader (handle or csid_id, or `trader_external_id` for one of your platform users) is added to the Trade Feed if needed (HTTP 201). Copying a trader is switched on by **one platform at a time**: only its apps get the instructions, so a user on two platforms is never copied twice (`managed_by_other_platform`, `copy_managed_elsewhere`).

**An instruction** (`CopyInstruction`): `id`, `status`, `created_at`, `expires_at` (120 seconds later), `csid_id`, `trader`, `action` (`blockchain`, `mint`, `symbol`, `side`; buys: `amount_usd`, `amount_native` in `currency` and `max_price_usd`; sells: `sell_percent` of the copied position and `min_price_usd`; `price_usd`, `slippage_bps`), `source_trade` (the trader's trade), `settings` (as they were), `links`, and via REST `tx_signature`, `executed_amount_usd`, `note`, `updated_at`. Buys under $1 are not sent. A sell is only sent after a copied buy of that token that was not reported failed or skipped; a closing sell is `sell_percent` 100. A pending instruction past `expires_at` reads as `expired` (it may still be reported executed).

**Reporting.** `status` is `executed`, `failed` or `skipped` and final: the same report twice is fine, another one is a `ConflictError` `already_reported`. Reports are never retried after a server or network error.

**Stream and webhook.** `copyTradingStream()` (at most 5 connections per key) emits `copy_trade.instruction` with the instruction plus `external_id` (`CopyInstructionEvent`); it reconnects like the other streams and works with `for await (const { id, data } of stream)`. The webhook `copy_trade.instruction` carries the same `data` and is typed in `WebhookEventDataMap` (`isWebhookEvent(event, 'copy_trade.instruction')`).

A runnable tour is in [examples/copy-trading.mjs](examples/copy-trading.mjs).

## Token theses

A thesis is a short opinion on a token (up to 1000 characters), optionally tagged bull or bear. **Only holders post theses**: one of the author's verified wallets bought the token and still holds it. Every thesis shows the author's real position — what they bought when posting and their live PnL now (or "sold"); authors who keep their trading private show only that they hold. Anyone signed in can reply and react (`like` plus 🔥 🚀 💎 👀 😂 🤝 💀 🐂 🐻). The same theses appear in the widget, through the Data API and on every platform.

Writing needs the scope **`thesis`** in your login (`scope: ['openid', 'profile', 'thesis']`).

**Scope of reads.** Theses are shared across platforms. Every read (Data API `listTheses`, `thesisSummary`, `latestTheses`; `ThesisClient`; the widget; the live sockets) takes `scope`: `global` (default, every platform) or `instance` (only theses written on your instance). In the Data API your key decides the instance; the public API and widget use your `clientId`.

**Your public `clientId` is required** for everything that talks to the public thesis API (`ThesisClient`, `ThesisLive`, the theses widget). It is your instance's client_id (`csid_...`), shown in the dashboard next to the API key. It is public, not a secret and **not the API key** (the API key must never reach a browser). The SDK sends it as the `X-CSID-Client-Id` header on every call to `https://id.cabalspy.xyz/thesis/v1/...` and as `client_id` on the live socket URL (`wss://id.cabalspy.xyz/thesis/v1/ws/{chain}/{mint}?client_id=...`). Without it `new ThesisClient()` and `mountTheses()` / `<CabalSpyTheses>` throw an `AuthenticationError` with `code: 'client_id_required'`. Browser calls must come from one of the instance's allowed origins or verified domains (instances in dev mode also allow `http://localhost:*`). The Data API (`CabalSpyID`, API key) is unchanged.

### Widget

```tsx
import { CabalSpyTheses, useCabalSpyID } from 'cabalspy-id/react';

const { accessToken } = useCabalSpyID({ clientId: 'csid_...' });
<CabalSpyTheses chain="solana" mint={mint} clientId="csid_..." theme="dark" accessToken={accessToken} />
```

`clientId` (required) identifies your instance: the widget loads the design saved in the dashboard and credits posts to your app. Every design setting can be overridden by a prop (mapped to the widget's `data-*` attribute): `theme`, `scope`, `sort`, `font`, `radius`, `bg`, `card`, `text`, `muted`, `border`, `accent`, `accentText`, `bull`, `bear`, `showHeader`, `showSentiment`, `compact`, `height`.

Plain HTML: `<div data-csid-thesis data-chain="solana" data-mint="..." data-client-id="csid_..." data-theme="dark"></div>` with `widget.js`; `CSID.thesis.setAccessToken(token)` lets the signed-in person write without signing in again inside the widget (after a browser login through the widget this happens automatically).

**Your own sign-in.** If people sign in to your platform with CabalSpy ID already, let the widget's "Sign in to write" use it instead of the page's login button / popup: `setThesisSignInHandler(fn)` (from `cabalspy-id/widget`, or `CSID.thesis.setSignInHandler(fn)` in plain HTML) or the `onSignIn` prop of `<CabalSpyTheses>`. `fn` gets a thesis-capable access token for the person (for example your platform's CabalSpy ID access token with the scope `thesis`, from your backend), passes it on with `setThesisAccessToken(token)` and resolves `true`; it resolves `false` when the person is not signed in. While a handler is set, the widget treats your page as the source of truth for sign-in (signed out on the page = signed out in the widget). `setThesisSignInHandler(null)` removes it; `<CabalSpyTheses>` removes it on unmount.

```tsx
<CabalSpyTheses
  chain="solana"
  mint={mint}
  clientId="csid_..."
  onSignIn={async () => {
    const token = await fetch('/api/csid-thesis-token').then((r) => (r.ok ? r.text() : null));
    if (!token) return false;
    await setThesisAccessToken(token);
    return true;
  }}
/>
```

### Your own UI in the browser: `ThesisClient`

The public thesis API (`https://id.cabalspy.xyz/thesis/v1`) needs no API key, only your public `clientId` (required). Reading needs nothing else; writing uses the signed-in user's access token (scope `thesis`).

```ts
import { ThesisClient } from 'cabalspy-id';

// clientId: your instance's PUBLIC client_id from the dashboard (not the API key)
const theses = new ThesisClient({ clientId: 'csid_...', accessToken }); // token from csid:login / useCabalSpyID()
// add scope: 'instance' to show only theses written on your platform

const { items, token, summary } = await theses.list('solana', mint, { sort: 'top' });
const me = await theses.me('solana', mint);       // { can_post, can_reply, holder, paused, user }
if (me.can_post) await theses.post('solana', mint, { body: 'Strong community, still early.', stance: 'bull' });
await theses.reply(items[0].id, 'Agree, chart looks good');
await theses.react(items[0].id, '🚀');

const live = theses.live('solana', mint);         // public websocket for one token, ?client_id=... (also takes { scope })
live.on('thesis', (t) => prepend(t)).on('reply', addReply).on('reaction', updateCounts).on('removed', ({ id }) => drop(id));
await live.connect();
```

Methods: `list`, `iterate`, `summary`, `get`, `replies`, `byUser`, `me`, `post`, `reply`, `react`, `report`, `delete`, `notifications`, `markNotificationsRead`, `appeal`, `live`, `setAccessToken`.

client_id errors use the SDK's error classes, so check `err.code` (docs: `https://docs.cabalspy.xyz/cabalspy-id/errors#<code>`):

| Code | HTTP | Live socket close | Error class | Meaning |
|---|---|---|---|---|
| `client_id_required` | 401 | 4401 | `AuthenticationError` | no client_id sent |
| `invalid_client` | 401 | 4401 | `AuthenticationError` | unknown or inactive client_id |
| `origin_not_allowed` | 403 | 4403 | `PermissionError` | the browser's Origin is not one of the instance's allowed origins / verified domains |
| `rate_limited` | 429 | 4429 | `RateLimitError` (`retryAfter: 60`) | too many requests per client or per IP |

`ThesisLive` does not reconnect after 4401 or 4403 (it emits `error` and stays closed); after 4429 it waits 60 s before reconnecting.

### Data API (server to server)

Reading works with any key, for every token and user. Writing happens **in the name of one of your users**: pass their `csid_id` (the `sub` of their ID token); they must have signed in to your app with the scope `thesis` and be within your plan's user limit.

```ts
const list = await csid.listTheses({ blockchain: 'solana', mint, sort: 'new' });
const counts = await csid.thesisSummary({ blockchain: 'solana', mint });  // theses, bull, bear, authors, token

const { can_post, reason } = await csid.thesisEligibility({ blockchain: 'solana', mint, csid_id: claims.sub });
if (can_post) {
  const t = await csid.postThesis({ blockchain: 'solana', mint, body: 'Accumulating here.', stance: 'bull', csid_id: claims.sub });
}
```

| Method | Endpoint |
|---|---|
| `listTheses({ blockchain, mint, sort?, stance?, limit?, cursor?, csid_id? })` / `iterTheses()` | `GET /v1/theses` |
| `thesisSummary({ blockchain, mint })` | `GET /v1/theses/summary` |
| `thesis(id, { csid_id? })` | `GET /v1/theses/item` |
| `thesisReplies({ id, limit?, cursor? })` / `iterThesisReplies()` | `GET /v1/theses/replies` |
| `latestTheses({ blockchain?, users?: 'all' \| 'instance', limit?, cursor? })` | `GET /v1/theses/latest` |
| `userTheses({ csid_id } \| { username })` | `GET /v1/theses/user` |
| `thesisEligibility({ blockchain, mint, csid_id \| external_id })` | `GET /v1/theses/eligibility` |
| `postThesis({ blockchain, mint, body, stance?, csid_id \| external_id })` | `POST /v1/theses` |
| `replyToThesis({ thesis_id, body, csid_id \| external_id })` | `POST /v1/theses/replies` |
| `reactToThesis({ thesis_id, emoji, on?, csid_id \| external_id })` | `POST /v1/theses/reactions` |
| `reportThesis({ thesis_id, reason, note?, csid_id \| external_id })` | `POST /v1/theses/report` |
| `deleteThesis({ thesis_id, csid_id \| external_id })` | `POST /v1/theses/delete` |

| `thesisNotifications(csidId \| { external_id })` | `GET /v1/theses/notifications` |
| `appealThesisDecision(csidId \| { external_id }, notificationId, message)` | `POST /v1/theses/appeal` |

Every thesis carries `reacted_by` (the latest reactions with who reacted) and, for theses, `latest_replies` (a preview of the newest replies).

**Moderation.** Posts hidden after reports, pauses and moderator decisions reach the author as notifications (`{ id, kind, text, data, created_at, read, appealable, appeal }`); `appealable` ones can be appealed within 30 days with 10-1000 characters. Through the Data API in your user's name: `thesisNotifications(csidId)` / `appealThesisDecision(...)`; in the browser: `ThesisClient.notifications()`, `markNotificationsRead()`, `appeal(id, message)`. `ThesisClient.me()` also returns `notices: { unread, latest, url }` so your UI can show a badge.

Thesis error codes: `not_a_holder`, `consent_required`, `scope_missing`, `plan_user_limit` (`PlanUserLimitError`), `posting_paused`, `reporting_paused`, `sandbox_user` (403, `PermissionError`); `invalid_body`, `duplicate` (400); `not_found` (404); `rate_limited` (429). Writes are never retried after a server or network error, so a post can't be duplicated; only the API's own rate limit is retried.

### Theses stream (every plan)

Live theses for the tokens you choose, e.g. to put markers on a chart. Up to 200 tokens per connection (or all), available on every plan; subscriptions are sent again after every reconnect.

```ts
const ts = csid.thesesStream({ scope: 'global' });  // or 'instance'
ts.on('thesis', (t) => addMarker(t.blockchain, t.mint, t));
ts.on('thesis.removed', ({ id }) => removeMarker(id));
await ts.connect();                                  // resolves on `ready`
ts.subscribe([{ blockchain: 'solana', mint: MINT_A }, { blockchain: 'base', mint: TOKEN_B }]);
ts.unsubscribe([{ blockchain: 'base', mint: TOKEN_B }]);
// ts.subscribeAll() / ts.unsubscribeAll()

for await (const { event, data } of csid.thesesStream()) { … }  // or iterate
```

Events: `ready`, `subscribed`, `thesis`, `thesis.reply`, `thesis.reaction`, `thesis.removed`, `heartbeat`, `reconnecting`, `close`, `error`. A refused connection (`invalid_api_key`, …) is fatal; a bad frame (`too_many_tokens`, an invalid address) is reported as `error` and the connection stays.

Also over the trade stream (Pro plan): `csid.stream({ events: ['theses'], blockchain: 'solana', mint })` emits `thesis`, `thesis.reply`, `thesis.reaction` and `thesis.removed` (or iterate `stream.theses()`). Your users' activity also arrives as webhooks: `thesis.created` (`event.data.thesis`), `thesis.reply` (`event.data.reply`) and `thesis.reaction` (`event.data`: `thesis_id`, `chain`, `mint`, `emoji`, `on`, `reactions`).

## Live stream

Every trade of your users the moment it is indexed, with the trader's profile (Pro plan and up).

```ts
const stream = csid.stream({ blockchain: 'solana' }); // omit blockchain for every chain
// events: ['trades'] (default), ['theses'] or both; mint: theses of one token

stream.on('trade', (t) => console.log(t.trader?.username, t.transaction_type, t.token_symbol, t.value_usd));
stream.on('error', (e) => console.error(e.code, e.message));
await stream.connect(); // resolves once the server confirmed the subscription

// or
for await (const trade of csid.stream()) console.log(trade);
```

The server sends a heartbeat every 30 seconds. The client reconnects with exponential backoff after a dropped connection or when heartbeats stop; configuration errors (`invalid_api_key`, `plan_required`, `scope_not_allowed`) are fatal and stop reconnecting. Events: `trade`, `thesis`, `thesis.reply`, `thesis.reaction`, `thesis.removed`, `subscribed`, `heartbeat`, `open`, `close`, `reconnecting`, `error`.

Browsers, Deno, Bun and Node 22+ have a global `WebSocket`. On Node 18–21 install `ws` and pass it:

```ts
import { WebSocket } from 'ws';
const stream = csid.stream({ WebSocketImpl: WebSocket });
```

## Webhooks

Deliveries follow the [Standard Webhooks](https://www.standardwebhooks.com) spec (`webhook-id`, `webhook-timestamp`, `webhook-signature`, secret `whsec_...`) and are retried for about 2 days. Events: `wallet.verified`, `wallet.removed`, `profile.updated`, `kol.granted`, `kol.rejected`, `consent.revoked`, `thesis.created`, `thesis.reply`, `thesis.reaction` — only for users within the plan's limit. White-label: `platform_user.created`, `platform_user.claimed`, `platform_user.x_connected`, `wallet.added`, `verification.expired`, `competition.started`, `competition.updated`, `competition.standings`, `competition.ended` (see [White-label](#white-label-platform-users)). Callouts: `callout.created`, `callout.milestone`, `callout.scored`, `callout.final`. Copy trading: `copy_trade.instruction` (one per user and copied trade; see [Copy trading](#copy-trading)). Trade Feed: `trade_feed.trade`, `trade_feed.thesis` (one per trade or thesis, with `recipients` and `recipients_external`; see [Trade Feed](#trade-feed)).

```ts
import { verifyWebhook } from 'cabalspy-id';

// pass the RAW body, exactly as received
const event = await verifyWebhook({ payload: rawBody, headers: req.headers, secret: process.env.CSID_WEBHOOK_SECRET! });

switch (event.type) {
  case 'wallet.verified': /* event.data.sub, … */ break;
  case 'consent.revoked': /* delete the user's data */ break;
}
```

`isWebhookEvent(event, 'competition.ended')` narrows `event.data` to its type; `verifyTypedWebhook()` returns a union of the known events for `switch (event.type)`. Timestamps older than 5 minutes are rejected (`toleranceSeconds`). During a secret roll several signatures are sent; any match is accepted. Dedupe on `event.id`, it is the same on every retry. `signWebhook()` builds test requests for your receiver.

## Configuration

```ts
new CabalSpyID({
  apiKey: process.env.CABALSPY_API_KEY, // env fallback: CABALSPY_ID_API_KEY, then CABALSPY_API_KEY
  instance: undefined,                  // client_id, when the account has several instances
  baseUrl: 'https://api-id.cabalspy.xyz/v1',
  streamUrl: 'wss://api-id.cabalspy.xyz/v1/stream',
  calloutsStreamUrl: 'wss://api-id.cabalspy.xyz/v1/callouts/stream',
  copyTradingStreamUrl: 'wss://api-id.cabalspy.xyz/v1/copy-trading/stream',
  tradeFeedStreamUrl: 'wss://api-id.cabalspy.xyz/v1/trade-feed/stream',
  timeout: 30_000,
  maxRetries: 2,
  headers: {},
  fetch: undefined,                     // custom fetch (proxies, tests)
});

new CabalSpyIDAuth({
  clientId: 'csid_...',
  clientSecret: undefined,              // csid_sk_..., server apps only
  redirectUri: undefined,
  issuer: 'https://id.cabalspy.xyz',
  tokenEndpointAuthMethod: undefined,   // client_secret_basic | client_secret_post | none
  clockTolerance: 60,
  timeout: 15_000,
  fetch: undefined,
});
```

Never ship the API key or the client secret to a browser. The Data API key and `CabalSpyIDAuth` with a secret belong on your server.

## Pricing

Per month and registrable domain. Everyone can always sign in; above the limit the platform receives no data for the extra users until it upgrades.

| Plan | Price / month | Users with data | API rate | |
|---|---|---|---|---|
| Free | $0 | 50 | 1 req/s | |
| Starter | $49 | 200 | 5 req/s | |
| Pro | $149 | 500 | 10 req/s | + live stream |
| Business | $499 | 1,000 | 25 req/s | |
| Enterprise | custom | unlimited | custom + SLA | `scope=global` |

Yearly billing is 20% off. Card or crypto at [apidashboard.cabalspy.xyz/billing/csid](https://apidashboard.cabalspy.xyz/billing/csid).

## Docs

[docs.cabalspy.xyz/cabalspy-id](https://docs.cabalspy.xyz/cabalspy-id) · Discovery: [id.cabalspy.xyz/.well-known/openid-configuration](https://id.cabalspy.xyz/.well-known/openid-configuration)

## Related

- [CabalSpy ID](https://id.cabalspy.xyz) · [leaderboard](https://id.cabalspy.xyz/leaderboard) · [API dashboard](https://apidashboard.cabalspy.xyz)
- CabalSpy ID SDKs: [TypeScript](https://www.npmjs.com/package/cabalspy-id) · [Python](https://pypi.org/project/cabalspy-id/)
- CabalSpy API SDKs (KOL and smart money wallet tracking): [TypeScript](https://www.npmjs.com/package/cabalspy) · [Python](https://pypi.org/project/cabalspy/) · [Rust](https://crates.io/crates/cabalspy)
- [SDK overview](https://www.cabalspy.xyz/sdks/) · [MCP server](https://www.cabalspy.xyz/mcp/) · [CabalSpy Terminal](https://app.cabalspy.xyz/)

## License

MIT
