# 05 · Linking the Gateway to Pedbeq

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/05-relier-au-hub.md)

Pairing is done only once. It gives the Gateway its identity and creates your game as a **draft**: only you can see it, in "My servers".

```mermaid
sequenceDiagram
  participant T as You
  participant G as Your Gateway
  participant H as Hub
  T->>G: Pedbeq account (e-mail, password, 2FA code)
  G->>H: login, then request for a pairing code
  H-->>G: code (10 minutes, single use)
  G->>G: creates its private key, which never leaves
  G->>H: code + public key + public address
  H-->>G: gatewayId, gameId, Hub public key
  G->>H: closes the Pedbeq session
```

## The Gateway key

This key proves that the server is really yours, and signs the versions of your game. Type: ECDSA P-256.

> **The classic trap.** Pedbeq expects the signature in the raw `r‖s` format (64 bytes, known as IEEE P1363). By default, Node, OpenSSL and Java produce DER, and the signature is refused. In Node, the option is `dsaEncoding: "ieee-p1363"`. In C#, `ECDsa.SignData` already gives the right format.

```js
// file: keys.mjs
import crypto from "node:crypto"
import fs from "node:fs"

const FILE = "gateway-key.pem"

function loadPrivateKey() {
  if (!fs.existsSync(FILE)) {
    const { privateKey } = crypto.generateKeyPairSync("ec", { namedCurve: "P-256" })
    fs.writeFileSync(FILE, privateKey.export({ type: "pkcs8", format: "pem" }), { mode: 0o600 })
  }
  return crypto.createPrivateKey(fs.readFileSync(FILE))
}

/** The public half, in the format the Hub expects: SPKI in base64. */
export const publicKey = () => crypto.createPublicKey(loadPrivateKey()).export({ type: "spki", format: "der" }).toString("base64")

/** Signs a text. encoding: "base64url" for the Hub, "base64" for a release. */
export const signText = (text, encoding) =>
  crypto.sign("sha256", Buffer.from(text, "utf8"), { key: loadPrivateKey(), dsaEncoding: "ieee-p1363" }).toString(encoding)
```

Back up `gateway-key.pem` somewhere safe and never put it on GitHub.

## The pairing program

```js
// file: pair.mjs
import readline from "node:readline/promises"
import { ADDRESS, HUB, VERSION, writeJson } from "./settings.mjs"
import { publicKey } from "./keys.mjs"

async function hub(route, body, token) {
  const r = await fetch(`${HUB}/hub/v1/${route}`, {
    method: "POST",
    headers: { "content-type": "application/json", ...(token && { authorization: `Bearer ${token}` }) },
    body: JSON.stringify(body),
  })
  const answer = await r.json().catch(() => ({}))
  if (!r.ok) throw new Error(answer.message || answer.error || `HTTP ${r.status}`)
  return answer
}

const keyboard = readline.createInterface({ input: process.stdin, output: process.stdout })
const lines = keyboard[Symbol.asyncIterator]()
const ask = async (question) => { process.stdout.write(question); return (await lines.next()).value?.trim() ?? "" }

const email = await ask("Pedbeq e-mail: ")
const password = await ask("Password (visible on screen): ")

let session
try {
  session = await hub("accounts/login", { email, password, device: "My Gateway" })
} catch (e) {
  // Two-factor authentication: the error contains a ticket, to send back with the code.
  if (!e.message.startsWith("totp-required:")) throw e
  const code = await ask("Two-factor code: ")
  session = await hub("accounts/totp", { ticket: e.message.slice("totp-required:".length), code })
}

try {
  const { code } = await hub("pairing/codes", {}, session.accessToken)
  const identity = await hub("pairing/claim", {
    code, gatewayPublicKey: publicKey(), gatewayVersion: VERSION, publicAddress: ADDRESS,
  })
  writeJson("pairing.json", { ...identity, status: "draft" })
  console.log(`\nPaired. Game identifier: ${identity.gameId}`)
} finally {
  await hub("accounts/logout", {}, session.accessToken)
  keyboard.close()
}
```

```sh
node pair.mjs
```

The password is used once and is not written anywhere. An account created with Google or Discord needs a Pedbeq password to use this small program.

| Error | Cause |
|---|---|
| `invalid-code` | Code expired, already used or copied wrong |
| `invalid-public-key` | The key is not SPKI in base64 |
| `too-many-codes`, `too-many-attempts` | Too many attempts: wait a little |
| `too-many-games` | Your account has reached its number of games |

**Pairing again**, at the same public address and with the same account, takes back the same game: the page and the players stay, and the old Gateway is disconnected.

In Pedbeq's manager, the same operation is done with the **Se connecter à Pedbeq** (Connect to Pedbeq) button:

<img src="../images/gateway-not-linked.webp" alt="The overview of a Gateway that is not paired yet" width="900">

<img src="../images/gateway-connect.webp" alt="The manager's Connect to Pedbeq window" width="900">

## The permanent connection

Once paired, the Gateway keeps a WebSocket open to `wss://hub.pedbeq.com/hub/v1/gateway-link`. This is what shows your game as "online". Each message has the shape `{ "type": "…", "data": { … } }`, 64 KB at most.

1. Within 10 seconds, send `hello`, signed. The signed text is `gatewayId|timestamp|nonce`.
2. Wait for `welcome`.
3. Send `profile` (the game's card), then `heartbeat` every 30 seconds.

```js
// file: link.mjs
import crypto from "node:crypto"
import { ADDRESS, HUB, GAME, VERSION, writeJson, pairing } from "./settings.mjs"
import { signText } from "./keys.mjs"
import { card } from "./content.mjs"
import * as game from "./game.mjs"

let socket = null
let delay = 2000

export function send(type, data) {
  if (socket?.readyState === WebSocket.OPEN) socket.send(JSON.stringify({ type, data }))
}

export function startLink() {
  const l = pairing()
  if (!l) return console.log("Not paired yet: run node pair.mjs, then restart.")

  const ws = (socket = new WebSocket(HUB.replace(/^http/, "ws") + "/hub/v1/gateway-link"))
  let timer

  ws.onopen = () => {
    const timestamp = Math.floor(Date.now() / 1000)
    const nonce = crypto.randomBytes(16).toString("base64url")
    const signature = signText(`${l.gatewayId}|${timestamp}|${nonce}`, "base64url")
    send("hello", { gatewayId: l.gatewayId, timestamp, nonce, signature, protocolVersion: 1, gatewayVersion: VERSION })
  }

  ws.onmessage = ({ data: text }) => {
    const { type, data } = JSON.parse(text)
    if (type === "welcome") {
      delay = 2000
      writeJson("pairing.json", { ...pairing(), status: data.status, hubPublicKey: data.hubPublicKey })
      send("profile", {
        name: card.name, slug: card.slug, shortDescription: card.shortDescription, longDescription: card.longDescription,
        gameType: card.gameType, language: card.language, tags: card.tags, themeColor: card.themeColor,
        clientVersion: GAME.clientVersion, publicAddress: ADDRESS, iconUrl: null, coverUrl: null,
      })
      const beat = () => send("heartbeat", {
        online: game.isOnline(), maintenance: false, playersOnline: game.playersOnline(), clientVersion: GAME.clientVersion,
      })
      beat()
      timer = setInterval(beat, 30_000)
      console.log(`Connected to Pedbeq (${data.status}).`)
    }
    if (type === "decision") writeJson("pairing.json", { ...pairing(), status: data.status })
    if (type === "result") console.log(`${data.for}: ${data.ok ? "accepted" : data.error}`)
    if (type === "error") console.error(`Refused by the Hub: ${data.code} ${data.message}`)
    // An unknown type is ignored: the Hub may add some.
  }

  ws.onerror = () => {} // onclose always follows
  ws.onclose = () => {
    clearInterval(timer)
    setTimeout(startLink, delay)
    delay = Math.min(delay * 2, 60_000)
  }
}
```

Good to know:

- The machine's clock must be right: more than 120 seconds off, and `hello` is refused.
- A `nonce` can be used only once.
- One connection per game: the new one replaces the old one. Two Gateways with the same key therefore keep disconnecting each other.
- With no `heartbeat` for 90 seconds, the game goes "offline".
- After a disconnection, wait 2 seconds, then 4, 8… up to 60.

| Refusal code | Cause |
|---|---|
| `clock` | The machine's clock is off |
| `signature` | Wrong format (DER) or wrong key |
| `replay` | The same `nonce` was already used |
| `unknown-gateway` | The game was paired elsewhere: pair again |
| `replaced` | Another Gateway of the same game just connected |
| `blacklisted` | The game is blocked |

## The card sent to the Hub

| Field | Rule |
|---|---|
| `name` | 3 to 40 characters |
| `slug` | 3 to 48 characters: `a-z`, `0-9`, hyphens. Empty: made from the name |
| `shortDescription` | 300 characters at most |
| `longDescription` | Markdown, 8,000 characters at most |
| `tags` | 3 at most among PvM, PvP, Fun, Semi-like, Semi Fun, Cheat, AnkaLike, Héroïque, Temporis (written exactly like this) |
| `themeColor` | `#rrggbb` |
| `texts` | Optional, per language: `{ "en": { "shortDescription": "…", "longDescription": "…" } }` |

The Hub answers with `result` and `for: "profile"`. Possible errors: `invalid-name`, `invalid-slug`, `slug-taken`, `name-blacklisted`, `name-banned-word`.

---

<!-- nav -->
[← 04 · The small example Gateway](04-build-your-gateway.md) · [Contents](../README.md#table-of-contents) · [06 · Recognising players →](06-players-and-sessions.md)
