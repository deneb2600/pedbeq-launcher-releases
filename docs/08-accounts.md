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
import * as twoStep from "./two-step.mjs"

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

/** The password, then the code if this account asks for one: null when all is well. */
function refusal(c, password, code) {
  if (!c || !passwordMatches(c, password)) return { refused: "wrong-credentials" }
  return twoStep.checkCode(c.accountId, code)
}

/** Adds an account that already existed: the password proves it belongs to the player. */
export function linkAccount(pedbeqId, { login, password, code }) {
  const c = byLogin(login)
  const no = refusal(c, password, code)
  if (no) return no
  if (c.owner && c.owner !== pedbeqId) return { httpStatus: 409, code: "already-linked", refused: "already-linked" }
  c.owner = pedbeqId
  c.linkedAt = Math.floor(Date.now() / 1000)
  return publicView(c)
}

export const twoStepState = (pedbeqId, accountId) => (owned(pedbeqId, accountId) ? twoStep.state(accountId) : NOT_YOURS)

export function twoStepAction(pedbeqId, action, { accountId, password, code }) {
  const c = owned(pedbeqId, accountId)
  if (!c) return NOT_YOURS
  if (action === "begin") return twoStep.begin(accountId, c.login)
  if (action === "enable") return twoStep.enable(accountId, code)
  return refusal(c, password, code) ?? twoStep.disable(accountId)
}

export function characters(pedbeqId, accountId) {
  if (!owned(pedbeqId, accountId)) return NOT_YOURS
  return [] // { id, name, level, breed, sex, look } for each character
}
```

## The rule you must never forget

A session says **who** the player is, not what they own. Every route that receives an `accountId` must check that it belongs to them. Without that, changing a number is enough to play with someone else's account.

## Two-step verification

Each game account has **its own**: its secret, its codes, its recovery codes. There is no global switch for all of a player's accounts, and it stays optional. The launcher already has the screens (**Account settings → Security**); your Gateway answers a few routes and makes one check.

<img src="../images/launcher-two-step.webp" alt="Turning on two-step verification in a game account's settings" width="900">

### When to ask for the code

| Situation | Code? |
|---|---|
| `POST accounts/link`, `accounts/password`, `accounts/delete`, `accounts/totp/disable` | Yes, every time |
| Signing in to your administration with a game account | Yes |
| `POST launch` (the **Play** button) | No: no password is used, the session already proves who the player is |
| The password typed in the game itself | Refuse the entry: the game's form cannot ask for the code |

The simple rule: **wherever the password is accepted, the code is checked right after it.** One forgotten door makes all the others useless.

The launcher first sends the password alone. If you answer `totp-required`, it shows the code field and sends the same request again with `code`.

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Your Gateway
  L->>G: accounts/link { login, password }
  G-->>L: 403 totp-required
  Note over L: the player types the code
  L->>G: accounts/link { login, password, code }
  G-->>L: the account
```

### The code

```js
// file: two-step.mjs
import crypto from "node:crypto"

const states = new Map() // accountId → { secret, on, recovery, lastStep }
const wrongCodes = new Map() // accountId → times of the wrong codes
const LETTERS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567"
const now = () => Math.floor(Date.now() / 1000)
const digest = (t) => crypto.createHash("sha256").update(t).digest("hex")
const refuse = (httpStatus, code) => ({ httpStatus, code, refused: code })

/** Base32: the way authenticator apps read a secret. */
function base32(bytes) {
  const bits = [...bytes].map((b) => b.toString(2).padStart(8, "0")).join("")
  return bits.match(/.{1,5}/g).map((b) => LETTERS[parseInt(b.padEnd(5, "0"), 2)]).join("")
}

/** The 6 digits of one 30-second step (RFC 6238). */
function codeAt(secret, step) {
  const counter = Buffer.alloc(8)
  counter.writeBigUInt64BE(BigInt(step))
  const h = crypto.createHmac("sha1", secret).update(counter).digest()
  return String((h.readUInt32BE(h[19] & 15) & 0x7fffffff) % 1_000_000).padStart(6, "0")
}

/** The step this code belongs to, one step before or after included (clocks drift), or null. */
function stepOf(secret, code) {
  const digits = String(code ?? "").replace(/\D/g, "")
  const current = Math.floor(now() / 30)
  return [current - 1, current, current + 1].find((p) => codeAt(secret, p) === digits) ?? null
}

export function state(accountId) {
  const s = states.get(accountId)
  return { on: !!s?.on, recoveryLeft: s?.on ? s.recovery.length : 0 }
}

/** Step 1: a new secret. Nothing is asked yet: the player must first prove their app has it. */
export function begin(accountId, login) {
  if (states.get(accountId)?.on) return refuse(409, "totp-already-on")
  const secret = crypto.randomBytes(20)
  states.set(accountId, { secret, on: false, recovery: [], lastStep: 0 })
  const text = base32(secret)
  return { secret: text, uri: `otpauth://totp/MyGame:${encodeURIComponent(login)}?secret=${text}&issuer=MyGame&digits=6&period=30` }
}

/** Step 2: the first right code turns it on. The recovery codes are shown only here. */
export function enable(accountId, code) {
  const s = states.get(accountId)
  if (!s) return refuse(409, "totp-not-started")
  if (s.on) return refuse(409, "totp-already-on")
  const step = stepOf(s.secret, code)
  if (step === null) return refuse(403, "wrong-code")
  const recoveryCodes = Array.from({ length: 8 }, () => crypto.randomBytes(4).toString("hex").replace(/^(.{4})/, "$1-"))
  Object.assign(s, { on: true, lastStep: step, recovery: recoveryCodes.map(digest) })
  return { recoveryCodes }
}

/** To call after EVERY right password: null when all is well, otherwise the refusal. */
export function checkCode(accountId, code) {
  const s = states.get(accountId)
  if (!s?.on) return null
  if (!String(code ?? "").trim()) return refuse(403, "totp-required")
  const recent = (wrongCodes.get(accountId) ?? []).filter((t) => t > now() - 600)
  if (recent.length >= 5) return refuse(429, "too-many-attempts")

  const step = stepOf(s.secret, code)
  if (step !== null && step > s.lastStep) { s.lastStep = step; return null } // a code works only once
  const place = s.recovery.indexOf(digest(String(code).trim().toLowerCase()))
  if (step === null && place >= 0) { s.recovery.splice(place, 1); return null } // so does a recovery code
  wrongCodes.set(accountId, [...recent, now()])
  return refuse(403, "wrong-code")
}

export function disable(accountId) {
  states.delete(accountId)
  return { ok: true }
}
```

### The points that are easy to miss

- **Password first, code second.** Answer `totp-required` only after a right password. Otherwise anyone can find out which accounts are protected.
- **A code works once.** It stays valid for about a minute: without `lastStep`, someone who sees it can use it again.
- **Limit wrong codes per account.** Six digits are quickly guessed without a limit.
- **Turn it on only after a first right code.** A badly scanned QR code would otherwise lock the player out.
- **Keep the secret encrypted** in your database, and only the digest of the recovery codes. This example keeps everything in memory: replace `states` with a table.
- **Close the game's own door.** If a password also opens the game without the launcher, your login server must refuse it for a protected account. The [single-use token](09-launching-the-game.md) keeps working.
- **Plan for a lost phone.** Your administration must be able to turn it off for a player, once you are sure it is really them.

> A player's PC with the launcher signed in can start the game without a code. Two-step verification protects the account's password, not an open session.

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
