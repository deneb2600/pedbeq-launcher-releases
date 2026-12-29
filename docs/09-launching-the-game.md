# 09 · Launching the game

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/09-lancer-le-jeu.md)

When the player clicks **Play**, the launcher sends `POST launch` with the chosen account. Your answer says where to connect and which arguments to start with.

## Two ways to log the player in

| | `{ticket}` | Zaap |
|---|---|---|
| For whom | Your own client | A Dofus 2 client that already talks to the Zaap |
| How | The token arrives in the arguments | The client asks a local service of the launcher for the token |
| Work in the client | Read one argument | None |

In both cases, the client sends your game server a **single-use token**, never the password.

<img src="../images/gateway-settings-game.webp" alt="The game type and connection address in the manager" width="900">

## The arguments

Write them once per system. The words between braces are replaced by the launcher:

| Placeholder | Value |
|---|---|
| `{game.host}`, `{game.port}` | Game server address and port |
| `{language}` | The language to open in: the player's if your game has it ([how it is chosen](10-releases.md#the-games-languages)) |
| `{account.name}`, `{account.id}` | Game account |
| `{ticket}` | Single-use login token (10 minutes) |
| `{folder}` | Installation folder |
| `{zaap.port}`, `{zaap.instanceId}`, `{zaap.hash}` | For the Zaap |

For your own client:

```text
--host={game.host} --port={game.port} --user={account.name} --ticket={ticket}
```

For a Dofus 2 client with Zaap (the default value):

```text
--port={zaap.port} --gameName=dofus --gameRelease=main --instanceId={zaap.instanceId} --hash={zaap.hash} --canLogin=true
```

Good to know:

- The line is split **before** the replacement: a value with spaces stays a single argument.
- Quotes keep spaces: `--title="My game"`. For a real quote, write `\"`.
- There is no shell: `&&`, `|` and `%VAR%` mean nothing.
- An unknown placeholder cancels the launch.
- The Zaap starts only if the line uses a `zaap.` placeholder.

<img src="../images/gateway-launch.webp" alt="The launch arguments per system in the manager" width="900">

## The code

```js
// file: launch.mjs
import crypto from "node:crypto"
import { ADDRESS, GAME } from "./settings.mjs"
import { NOT_YOURS, owned } from "./game.mjs"

const ARGUMENTS = "--host={game.host} --port={game.port} --user={account.name} --ticket={ticket}"
const runs = new Map() // accountId → the current run
const tokens = new Map() // token → { accountId, login, expires }
const now = () => Math.floor(Date.now() / 1000)
let instance = crypto.randomInt(1000, 100_000)

function newToken(run, seconds) {
  for (const [j, v] of tokens) if (v.expires < now()) tokens.delete(j)
  const token = crypto.randomBytes(24).toString("hex")
  tokens.set(token, { accountId: run.accountId, login: run.login, expires: now() + seconds })
  return token
}

export function start(pedbeqId, { accountId, language }) {
  const account = owned(pedbeqId, accountId)
  if (!account) return NOT_YOURS
  const running = [...runs.values()].filter((p) => p.pedbeqId === pedbeqId && p.accountId !== accountId).length
  if (running >= GAME.maxClients) return { refused: "too-many-clients" }

  const run = {
    pedbeqId, accountId, login: account.login, language: language ?? "en",
    instanceId: ++instance, hash: crypto.randomUUID(), session: null, startedAt: now(),
  }
  runs.set(accountId, run)
  return {
    instanceId: run.instanceId, hash: run.hash, role: account.role, language: run.language,
    gameHost: GAME.host, gamePort: GAME.port, chatPort: 0, publicAddress: ADDRESS,
    gameName: "dofus", release: "main", accountName: account.login,
    arguments: { windows: ARGUMENTS, mac: ARGUMENTS, linux: ARGUMENTS },
    ticket: newToken(run, 600),
  }
}

export function finish(pedbeqId, { accountId }) {
  if (runs.get(accountId)?.pedbeqId === pedbeqId) runs.delete(accountId)
  return { ok: true }
}

/** For the game server: the account of this token, or null. A token works only once. */
export function redeemToken(login, token) {
  const j = tokens.get(token)
  tokens.delete(token)
  const valid = j && j.expires >= now() && j.login.toLowerCase() === String(login ?? "").toLowerCase()
  return valid ? j.accountId : null
}

/** A call from the client to the Zaap, passed on by the launcher. The answer is always text. */
export function zaap(pedbeqId, method, a) {
  const mine = [...runs.values()].filter((p) => p.pedbeqId === pedbeqId)
  if (method === "connect") { // gameName, release, instanceId, hash
    const p = mine.find((x) => x.instanceId === Number(a[2]) && x.hash === a[3])
    if (!p || (!p.session && now() - p.startedAt > 600)) return { refused: "unknown-instance" }
    p.session ??= crypto.randomBytes(16).toString("hex")
    return { result: p.session }
  }
  const p = mine.find((x) => x.session && x.session === a[0])
  if (!p) return { refused: "unknown-session" }
  if (method === "userInfo_get") return { result: JSON.stringify({ login: p.login }) }
  if (method === "auth_getGameToken") return { result: newToken(p, 120) }
  if (method === "updater_isUpdateAvailable") return { result: "false" }
  if (method === "settings_get") {
    const values = { autoConnectType: "2", language: p.language, connectionPort: String(GAME.port) }
    return { result: JSON.stringify([values[a[1]] ?? null]) }
  }
  return { refused: "unknown-method" }
}
```

## On the game server's side

Your server receives an account name and a token. It asks the Gateway whether the token is valid, through a small internal door that listens only on the machine:

```js
// file: internal.mjs
import crypto from "node:crypto"
import http from "node:http"
import { redeemToken } from "./launch.mjs"

const SECRET = process.env.INTERNAL_SECRET
const PORT = Number(process.env.INTERNAL_PORT ?? 8081)
const fingerprint = (t) => crypto.createHash("sha256").update(String(t ?? "")).digest()

// POST /token { "login": "…", "token": "…" } → { "accountId": 12 } or { "accountId": null }
if (SECRET) http.createServer(async (req, res) => {
  const valid = crypto.timingSafeEqual(fingerprint(req.headers["x-secret"]), fingerprint(SECRET))
  if (!valid || req.method !== "POST" || req.url !== "/token") return res.writeHead(404).end()
  let text = ""
  for await (const m of req) if ((text += m).length > 4096) return res.destroy()
  try {
    const { login, token } = JSON.parse(text)
    res.writeHead(200, { "content-type": "application/json" }).end(JSON.stringify({ accountId: redeemToken(login, token) }))
  } catch { res.writeHead(400).end() }
}).listen(PORT, "127.0.0.1")
```

`INTERNAL_SECRET` is a long random text known only to these two programs. Without it, the door stays closed.

## How the launcher's Zaap works

The launcher opens a service on `127.0.0.1`, starting at port 26200. It speaks binary Thrift, like the one Dofus 2 clients expect, and passes each call on to your Gateway with `POST zaap/{method}`.

```mermaid
sequenceDiagram
  participant C as Game client
  participant Z as Launcher Zaap
  participant G as Your Gateway
  participant S as Game server
  C->>Z: connect(gameName, release, instanceId, hash)
  Z->>G: POST zaap/connect
  G-->>C: session
  C->>Z: userInfo_get, settings_get
  C->>Z: auth_getGameToken
  G-->>C: token valid for 2 minutes
  C->>S: account name + token
  S->>G: is this token valid?
  G-->>S: accountId
```

Two answers often surprise people:

- `settings_get` returns a **JSON array written as text**: `["fr"]`, not `"fr"`;
- `userInfo_get` returns a **JSON object written as text**: `{"login":"kerubim"}`.

## The end of a run

When the game closes, the launcher sends `POST launch/end`. A PC that is suddenly switched off does not send it, so launching the same account again replaces the old run, as in the example.

---

<!-- nav -->
[← 08 · Game accounts](08-accounts.md) · [Contents](../README.md#table-of-contents) · [10 · Publishing a version →](10-releases.md)
