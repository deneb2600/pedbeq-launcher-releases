# 19 · API reference

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/19-reference-api.md)

Protocol version: **1**. Everything is JSON in `camelCase`. Empty fields may be missing.

## Errors

```json
{ "error": "unauthorized", "message": "session" }
```

General codes: `bad-request`, `unauthorized`, `forbidden`, `not-found`, `conflict`, `rate-limited`, `banned`, `internal`. `message` gives the precise reason.

## Hub

Base: `https://hub.pedbeq.com/hub/v1/`

| Route | Body | Answer |
|---|---|---|
| `GET health` | — | The Hub answers |
| `POST accounts/login` | `{ email, password, device }` | `{ userId, nickname, accessToken, accessExpires, … }` |
| `POST accounts/totp` | `{ ticket, code }` | The same |
| `POST accounts/logout` | `{}` + Bearer | — |
| `POST pairing/codes` | `{}` + Bearer | `{ code, expires }` |
| `POST pairing/claim` | `{ code, gatewayPublicKey, gatewayVersion, publicAddress }` | `{ gatewayId, gameId, hubPublicKey }` |

## Permanent connection

`wss://hub.pedbeq.com/hub/v1/gateway-link`, messages `{ "type", "data" }`, 64 KB at most.

**From the Gateway to the Hub**

| Type | `data` |
|---|---|
| `hello` | `{ gatewayId, timestamp, nonce, signature, protocolVersion, gatewayVersion }` |
| `heartbeat` | `{ online, maintenance, playersOnline, clientVersion }` |
| `profile` | [The card](05-link-to-pedbeq.md#the-card-sent-to-the-hub) |
| `submit`, `withdraw` | `{}` |
| `account-count` | `{ pedbeqUserId, count }`: the player's number of game accounts |
| `notify` | `{ pedbeqUserId, title, text }`: a notification in the launcher |
| `transaction` | Copy of an order, see below |
| `alert-watch` | `{ gatewayOffline }`: be warned if the Gateway disappears |
| `server-alert` | `{ kind, resolved, value }` |

`kind`: `diskLow`, `memoryHigh`, `cpuHigh`, `gameStopped`, `gatewayOffline`, `releaseReady`, `releaseFailed`.

A `transaction` contains `id`, `pedbeqUserId`, `gameAccountId`, `characterName`, `productId`, `productName`, `paymentKind`, `paymentMethod`, `amountMinor`, `currency`, `tokenItemId`, `tokenQuantity`, `provider`, `providerReference`, `status`, `deliveries`, `createdAt`, `updatedAt`. The Hub confirms with `result` and `for: "transaction:<id>"`. Without a confirmation, send it again later.

**From the Hub to the Gateway**

| Type | `data` |
|---|---|
| `welcome` | `{ gameId, status, statusMessage, hubPublicKey, protocolVersion }` |
| `decision` | `{ status, message, at }`: the game's status changed |
| `result` | `{ for, ok, error }`: answer to one of your messages |
| `forget-players` | `{ players: [{ pedbeqUserId, at }] }`: close their sessions and delete their PC keys |
| `error` | `{ code, message }` |

## Gateway: general

Base: `https://your-gateway/gateway/v1/`

| Route | Access | Answer |
|---|---|---|
| `GET health` | Public | `{ ok, version, protocol }` |
| `GET info` | Public | `{ gameId, status, card, assets, online, maintenance, playersOnline, clientVersion, release, systems, protocol, gatewayVersion }` |

## Public content

Add `?lang=` for the language.

| Route | Parameters or body |
|---|---|
| `GET news` | `offset`, `limit`, `featured=1\|0` |
| `GET news/{id}` | — |
| `GET news/{id}/social` | Returns `{ commentsEnabled, reactionsEnabled, comments, reactions, mine }` |
| `POST news/{id}/reaction` | `{ kind }`: `love`, `like`, `haha`, `wow`, `sad`, `angry`. Session required |
| `POST news/{id}/comments` | `{ body }`. Session required |
| `DELETE news/{id}/comments/{commentId}` | Only your own |
| `GET patch-notes`, `GET patch-notes/{id}` | `offset`, `limit` |
| `GET spaces` | The documentations |
| `GET docs` | `space` |
| `GET docs/{slug}` | One page |
| `GET search` | `space`, `q`. Returns `[{ slug, title, extract }]` |
| `GET help` | Returns `{ links, faq, faqSearch }` |
| `GET assets/{sha256}` | An image or a video |

## Sessions and accounts

| Route | Body | Answer |
|---|---|---|
| `POST session` | `{ ticket, remember, name }` | `{ token, expires, banned, pcKey, limited }` |
| `POST session/key` | `{ key }` | The same, or `401` |
| `POST session/key/forget` | `{ key }` | `{ ok }` |
| `POST session/account` | `{ login, password, code }` | Fallback entry, limited to this account (`limited: true`) |

The following routes require `Authorization: Bearer <token>`.

| Route | Body |
|---|---|
| `GET accounts` | — |
| `POST accounts/create` | `{ login, password, nickname }`, answers `201` |
| `POST accounts/link` | `{ login, password, code }` |
| `POST accounts/unlink` | `{ accountId }` |
| `POST accounts/delete` | `{ accountId, password, code }` |
| `POST accounts/password` | `{ accountId, currentPassword, newPassword, code }` |
| `POST accounts/order` | `{ accountIds }` |
| `POST accounts/look` | `{ accountId, avatar, characterOrder }` |
| `GET accounts/{id}/totp` | Returns `{ on, recoveryLeft }` |
| `POST accounts/totp/begin` | `{ accountId }`. Returns `{ secret, uri }` |
| `POST accounts/totp/enable` | `{ accountId, code }`. Returns `{ recoveryCodes }`, shown once |
| `POST accounts/totp/disable` | `{ accountId, password, code }` |
| `GET accounts/{id}/characters` | Returns `[{ id, name, level, breed, sex, look }]` |

| Error | HTTP code |
|---|---|
| `not-your-account`, `totp-required`, `wrong-code` | 403 |
| `banned-by-creator`, with your reason in `message` | 403 |
| `already-linked`, `totp-already-on`, `totp-not-started` | 409 |
| `too-many-attempts` | 429 |
| `bad-request` + `invalid-login`, `invalid-password`, `invalid-nickname`, `login-taken`, `nickname-taken`, `wrong-credentials`, `too-many-accounts`, `account-in-game`, `account-has-characters` | 400 |

## Launch

| Route | Body | Answer |
|---|---|---|
| `POST launch` | `{ accountId, language }` | `{ instanceId, hash, role, language, gameHost, gamePort, chatPort, publicAddress, gameName, release, accountName, arguments, ticket }` |
| `POST launch/end` | `{ accountId }` | `{ ok }` |
| `POST zaap/{method}` | `{ arguments: ["…"] }` | `{ result: "text" }` |

## Game versions

| Route | Answer |
|---|---|
| `GET releases/latest` | `{ releaseId, version, size, systems }`, or `404` with `no-release` |
| `GET releases/current?system=` | The signed list, in gzip |
| `GET bundles/{sha256}` | Bytes. `Range` is required in practice |

## Shop

| Route | Body or answer |
|---|---|
| `GET shop/catalogue` | `{ categories, products, banners, search }` |
| `GET shop/items/{id}` | An item's sheet: name, level, description, effects |
| `GET shop/icons/{id}` | Its PNG image |
| `POST shop/orders` | `{ productId, accountId, characterId, pay, provider }` → `{ order, error }` |
| `GET shop/orders`, `GET shop/orders/{id}` | The player's orders |
| `GET shop/game-carts/{cartId}` | A purchase started in the game → `{ productId, accountId }` |
| `GET shop/return?order=` | Return page after the payment |
| `POST shop/webhooks/{provider}` | Called by PayPal or Stripe |

## Votes and leaderboards

| Route | Body or answer |
|---|---|
| `GET votes` | `{ sites, rewards, monthVotes, streak, goal, podiumWaiting, now }` ([details](14-votes-and-leaderboards.md#the-rewards)) |
| `POST votes/start` | `{ accountId, site }` |
| `POST votes/check` | `{ claimId }` |
| `POST votes/{id}/open` | Opens a chest |
| `GET votes/history` | The player's votes |
| `GET lottery` | [Games & prizes](games-and-prizes.md#the-fields), or `{ open: false }` |
| `POST lottery/play` | `{ accountId, game, version }` → `{ tickets, turns, play }` |
| `POST lottery/turns` | `{ accountId, tickets }` |
| `POST lottery/draw` | `{ accountId, version }` |
| `POST lottery/gift` | `{ accountId, giftId }` |
| `GET lottery/history` | The player's latest prizes and gifts taken |
| `GET ladders`, `GET ladders/{id}` | Leaderboards |
| `GET ladders/votes?period=current\|previous` | Best voters |

The errors of Games & prizes are on [its page](games-and-prizes.md#the-fields).

## The creator's PC

Optional: these routes are for "My servers" in the launcher. Once the PC is linked, each request carries `Authorization: Device <key>`.

| Route | Role |
|---|---|
| `POST devices/link` | `{ login, password, ticket, name, code }` → `{ key, device }` |
| `GET devices/me`, `DELETE devices/{id}` | See and remove linked PCs |
| `GET devices/server` | The machine: `{ online, playersOnline, playersToday, downloadsToday, downloadsNow, machine, gateway }` |
| `GET devices/server/cpu` | `{ cpu }`, in percent |
| `GET devices/alerts`, `POST devices/alerts` | The alerts: `{ alerts: [{ kind, on, threshold }] }` |
| `GET devices/game/systems`, `POST devices/game/systems` | The game's systems |
| `GET devices/source/files` | What the Gateway already has, in gzip |
| `POST devices/source/plan` | `{ files }` → `{ missing }`: what must be sent |
| `POST devices/source/packed` | A bundle of small contents |
| `GET devices/source/pieces/{sha}` | `{ received }`: to resume an upload |
| `PUT devices/source/pieces/{sha}?offset=&size=` | One part of a large file |
| `POST devices/source/apply` | `{ files }`: puts the folder in place |
| `GET devices/releases`, `POST devices/releases` | List, create a draft with `{ notes }` |
| `POST devices/releases/{id}/publish`, `/withdraw`, `/delete` | Publish, withdraw, delete |

`devices/link` requires **two** proofs: an Administrator game account and a Hub ticket with `scp: "publish"`, reserved for the game's owner. A `play` ticket must be refused.

## Game statuses

`draft`, `pending`, `approved`, `rejected`, `removed`, `banned`, `blacklisted`. Their meaning is on [page 16](16-publishing.md#the-statuses).

---

<!-- nav -->
[← 18 · Troubleshooting and questions](18-troubleshooting.md) · [Contents](../README.md#table-of-contents)
