# 08 · Game accounts

**English** · [Français](fr/08-comptes.md)

A Pedbeq player can have several accounts on your server. Your Gateway keeps the link "this Pedbeq player owns these game accounts"; your game server keeps the accounts themselves.

<img src="../images/launcher-accounts.webp" alt="A player's game accounts in the launcher" width="900">

## The bridge to your game server

Put everything that depends on your emulator in **a single file**. The rest of the Gateway then knows neither your tables nor your emulator, and you can change emulators without rewriting everything.

This example keeps accounts in memory. Replace the content of each function with a call to your database or your server.

```js
// file: game.mjs
import crypto from "node:crypto"

const accounts = new Map() // accountId → account
let nextId = 1

const hashPassword = (password, salt = crypto.randomBytes(16)) => ({ salt, hash: crypto.scryptSync(password, salt, 32) })
const passwordMatches = (c, attempt) => crypto.timingSafeEqual(hashPassword(String(attempt ?? ""), c.secret.salt).hash, c.secret.hash)
const byLogin = (login) => [...accounts.values()].find((c) => c.login.toLowerCase() === String(login ?? "").toLowerCase())

/** What the launcher may see: never the password or its hash. */
const publicView = (c) => ({
  accountId: c.accountId, login: c.login, nickname: c.nickname, role: c.role,
  playing: c.playing, createdHere: c.createdHere, linkedAt: c.linkedAt,
})

export const isOnline = () => true
export const playersOnline = () => [...accounts.values()].filter((c) => c.playing).length
export const accountsOf = (pedbeqId) => [...accounts.values()].filter((c) => c.owner === pedbeqId).map(publicView)

/** The account, only if it belongs to this player. Call it in EVERY route that receives an accountId. */
export function owned(pedbeqId, accountId) {
  const c = accounts.get(accountId)
  return c && c.owner === pedbeqId ? c : null
}
export const NOT_YOURS = { httpStatus: 403, code: "not-your-account", refused: "not-your-account" }

export function createAccount(pedbeqId, { login, password, nickname }) {
  if (!/^[A-Za-z0-9_-]{3,20}$/.test(login ?? "")) return { refused: "invalid-login" }
  if (String(password ?? "").length < 8) return { refused: "invalid-password" }
  if (!/^[A-Za-z0-9_-]{3,20}$/.test(nickname ?? "")) return { refused: "invalid-nickname" }
  if (byLogin(login)) return { refused: "login-taken" }
  if (accountsOf(pedbeqId).length >= 8) return { refused: "too-many-accounts" }
  const c = {
    accountId: nextId++, login, nickname, role: 1, playing: false, createdHere: true,
    linkedAt: Math.floor(Date.now() / 1000), owner: pedbeqId, secret: hashPassword(password),
  }
  accounts.set(c.accountId, c)
  return publicView(c)
}

/** Adds an account that already existed: the password proves it belongs to the player. */
export function linkAccount(pedbeqId, { login, password }) {
  const c = byLogin(login)
  if (!c || !passwordMatches(c, password)) return { refused: "wrong-credentials" }
  if (c.owner && c.owner !== pedbeqId) return { httpStatus: 409, code: "already-linked", refused: "already-linked" }
  c.owner = pedbeqId
  c.linkedAt = Math.floor(Date.now() / 1000)
  return publicView(c)
}

export function characters(pedbeqId, accountId) {
  if (!owned(pedbeqId, accountId)) return NOT_YOURS
  return [] // { id, name, level, breed, sex, look } for each character
}
```

## The rule you must never forget

A session says **who** the player is, not what they own. Every route that receives an `accountId` must check that it belongs to them. Without that, changing a number is enough to play with someone else's account.

## What your bridge must be able to do

| Need | Required? | Used by |
|---|---|---|
| Server online, number of players | Yes | Game page, directory |
| Create an account, check a password | Yes | Accounts tab |
| Exchange a game token for an account | Yes | [Launch](09-launching-the-game.md) |
| List characters | Recommended | Accounts tab, leaderboards |
| Give an item, add currency | For the shop and the votes | [13](13-shop.md), [14](14-votes-and-leaderboards.md) |
| Ban, disconnect, send a message | Recommended | Your administration |

## Two pieces of advice

**Use your emulator's password hashing.** The account created here must work in the game, so both programs must write the password the same way. If your emulator stores passwords in plain text or MD5, fix that first.

**Do not write directly to the database of a running world.** The game server often keeps characters in memory and would erase your change at the next save. Go through a small internal API of your game server, listening only on `127.0.0.1`.

---

<!-- nav -->
[← 07 · Filling the game page](07-content.md) · [Contents](../README.md#table-of-contents) · [09 · Launching the game →](09-launching-the-game.md)
