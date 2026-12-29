# 06 · Recognising players

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/06-joueurs-et-sessions.md)

Players have no password to give to your Gateway. The launcher brings a **ticket** signed by the Hub; you check it and open a session.

## What a ticket contains

A ticket is a JWT signed with ES256, valid for 60 seconds:

```json
{ "sub": "usr_abc", "aud": "game_xyz", "name": "Kerubim", "iat": 1800000000, "exp": 1800000060, "jti": "unique-identifier", "scp": "play" }
```

## The six checks

You need **all** of them. Forgetting one opens a door.

| | Check | Otherwise |
|---|---|---|
| 1 | The header is exactly the expected one | An unsigned ticket (`alg: none`) could get through |
| 2 | The signature, with the Hub's public key | Anyone can make a ticket |
| 3 | `aud` is your `gameId` | Another game's ticket opens yours |
| 4 | `scp` is `play` or missing | A publishing ticket would open a session |
| 5 | `iat` and `exp`, with 60 seconds of tolerance | An old ticket would stay valid |
| 6 | `jti` has never been used | A stolen ticket could be replayed |

```js
// file: sessions.mjs
import crypto from "node:crypto"
import { banReason, remember } from "./bans.mjs"
import { pairing } from "./settings.mjs"

const HEADER = Buffer.from('{"alg":"ES256","typ":"JWT"}').toString("base64url")
const TOLERANCE = 60
const LIFETIME = 12 * 3600
const seen = new Map() // jti → expiry
const sessions = new Map() // token fingerprint → session
const now = () => Math.floor(Date.now() / 1000)
const fingerprint = (text) => crypto.createHash("sha256").update(text).digest("hex")

export function checkTicket(ticket, hubPublicKey, gameId, scope = "play", time = now()) {
  const parts = String(ticket ?? "").split(".")
  if (parts.length !== 3 || parts[0] !== HEADER) return { refused: "malformed" }

  const key = crypto.createPublicKey({ key: Buffer.from(hubPublicKey, "base64"), format: "der", type: "spki" })
  const valid = crypto.verify("sha256", Buffer.from(parts[0] + "." + parts[1]),
    { key: key, dsaEncoding: "ieee-p1363" }, Buffer.from(parts[2], "base64url"))
  if (!valid) return { refused: "signature" }

  const t = JSON.parse(Buffer.from(parts[1], "base64url").toString("utf8"))
  if (t.aud !== gameId) return { refused: "audience" }
  if ((t.scp ?? "play") !== scope) return { refused: "scope" }
  if (t.exp + TOLERANCE < time) return { refused: "expired" }
  if (t.iat - TOLERANCE > time) return { refused: "not-yet-valid" }

  for (const [id, end] of seen) if (end < time) seen.delete(id)
  if (seen.has(t.jti)) return { refused: "replayed" }
  seen.set(t.jti, t.exp + TOLERANCE)
  return { ticket: t }
}

export function openSession(ticket) {
  const l = pairing()
  if (!l) return { httpStatus: 503, code: "gateway-not-paired", refused: "gateway-not-paired" }
  const r = checkTicket(ticket, l.hubPublicKey, l.gameId)
  if (r.refused) return { httpStatus: 401, code: "unauthorized", refused: r.refused }

  const token = crypto.randomBytes(32).toString("base64url")
  const expires = now() + LIFETIME
  sessions.set(fingerprint(token), { pedbeqId: r.ticket.sub, name: r.ticket.name, expires })
  remember(r.ticket.sub, r.ticket.name)
  const reason = banReason(r.ticket.sub)
  return { token: token, expires, banned: reason === null ? null : { reason }, pcKey: null, limited: false }
}

/** The session of an "Authorization: Bearer …" header, or null. */
export function sessionOf(authorization) {
  const token = /^Bearer (.+)$/i.exec(authorization ?? "")?.[1]
  const s = token && sessions.get(fingerprint(token))
  return s && s.expires > now() ? s : null
}
```

The launcher then sends `Authorization: Bearer <token>`. If it gets a `401`, it asks for a new ticket and tries once more, so a Gateway restart goes unnoticed.

## The answer to `POST session`

| Field | Meaning |
|---|---|
| `token`, `expires` | The token and its end, in Unix seconds |
| `banned` | `null`, or `{ "reason": "…" }` if you [banned this player](08-accounts.md#banning-a-player). The launcher shows the reason |
| `pcKey` | Optional, see below |
| `limited` | `true` if the session gives access to a single game account |

Always remember the player by `sub`, their identifier. Their name can change.

## The PC key

It lets people play even when the Hub does not answer.

1. The launcher sends `POST session` with `"remember": true` and the PC's name.
2. You answer with `pcKey`, a random secret. Keep only its SHA-256 hash.
3. Next time, the launcher sends `POST session/key` with `{ "key": "…" }`. Same answer as `session`.
4. Unknown or expired key: answer `401`, the launcher will go back to a ticket.
5. `POST session/key/forget`: the player logged out, delete the key.

Seven days after the last use is a good lifetime. If the Hub sends you `forget-players` over the [permanent connection](05-link-to-pedbeq.md#the-permanent-connection), close the sessions and delete the keys of the players listed.

---

<!-- nav -->
[← 05 · Linking the Gateway to Pedbeq](05-link-to-pedbeq.md) · [Contents](../README.md#table-of-contents) · [07 · Filling the game page →](07-content.md)
