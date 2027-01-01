# 04 · The small example Gateway

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/04-creer-son-gateway.md)

A Gateway is a web server that answers in JSON. This one fits in a few small files, with no package to install. It is meant for understanding and testing; [what it lacks](#what-is-missing-for-production) is listed at the bottom.

## The files

Create a folder, then copy each block into the file named on its first line.

| File | Role | Page |
|---|---|---|
| `settings.mjs` | Addresses and storage | here |
| `server.mjs` | The HTTP routes | here |
| `keys.mjs`, `pair.mjs`, `link.mjs` | The identity and the connection to the Hub | [05](05-link-to-pedbeq.md) |
| `sessions.mjs` | Tickets and sessions | [06](06-players-and-sessions.md) |
| `content.mjs` | The card and the texts | [07](07-content.md) |
| `game.mjs` | The bridge to your game server | [08](08-accounts.md) |
| `two-step.mjs` | Two-step verification of game accounts | [08](08-accounts.md#two-step-verification) |
| `bans.mjs`, `ban.mjs` | Banning a player | [08](08-accounts.md#banning-a-player) |
| `launch.mjs`, `internal.mjs` | Launch, Zaap and token exchange | [09](09-launching-the-game.md) |
| `release.mjs` | Building a version | [10](10-releases.md) |
| `discord.mjs` | Optional: sharing news on Discord | [07](07-content.md#sharing-on-discord) |
| `lottery.mjs` | Optional: the wheel, the scratch card, the jackpot and the grand draw | [Games & prizes](games-and-prizes.md) |
| `backup.sh` | Automatic backups | [17](17-security.md#backups) |

## The settings

```js
// file: settings.mjs
import fs from "node:fs"

export const HUB = process.env.PEDBEQ_HUB ?? "https://hub.pedbeq.com"
export const ADDRESS = process.env.GATEWAY_ADDRESS ?? "https://gateway.mygame.example"
export const PORT = Number(process.env.GATEWAY_PORT ?? 8080)
export const VERSION = "1.0.0"

export const GAME = { host: "game.mygame.example", port: 5555, clientVersion: "2.68", maxClients: 8 }

/** Reads a JSON file, or returns the fallback if it does not exist yet. */
export function readJson(file, fallback) {
  try { return JSON.parse(fs.readFileSync(file, "utf8")) } catch (e) { if (e.code === "ENOENT") return fallback; throw e }
}

/** Writes next to it, then renames: a power cut never leaves a half-written file. */
export function writeJson(file, value) {
  fs.writeFileSync(file + ".tmp", JSON.stringify(value, null, 2), { mode: 0o600 })
  fs.renameSync(file + ".tmp", file)
}

/** What pairing gave: { gatewayId, gameId, hubPublicKey, status }, or null before it. */
export const pairing = () => readJson("pairing.json", null)
```

## The routes

```js
// file: server.mjs
import fs from "node:fs"
import http from "node:http"
import path from "node:path"
import { ADDRESS, GAME, PORT, VERSION, pairing } from "./settings.mjs"
import { openSession, sessionOf } from "./sessions.mjs"
import * as content from "./content.mjs"
import * as game from "./game.mjs"
import * as launch from "./launch.mjs"
import { banReason } from "./bans.mjs"
import { startLink } from "./link.mjs"
import "./internal.mjs"

class Refusal extends Error {
  constructor(httpStatus, code, message = code) { super(message); this.httpStatus = httpStatus; this.code = code }
}
const PREFIX = "/gateway/v1/"

async function readBody(req) {
  const chunks = []
  let size = 0
  for await (const m of req) {
    if ((size += m.length) > 64 * 1024) throw new Refusal(413, "bad-request", "body-too-large")
    chunks.push(m)
  }
  try { return JSON.parse(Buffer.concat(chunks).toString("utf8") || "{}") } catch { throw new Refusal(400, "bad-request", "body") }
}

function player(req) {
  const s = sessionOf(req.headers.authorization)
  if (!s) throw new Refusal(401, "unauthorized", "session")
  return s
}

/** The same, unless you banned this player: for creating, linking and playing. */
function allowed(req) {
  const s = player(req)
  const reason = banReason(s.pedbeqId)
  if (reason !== null) throw new Refusal(403, "banned-by-creator", reason)
  return s
}

/** A { refused } result becomes an error answer, anything else goes through. */
function check(r) {
  if (r?.refused) throw new Refusal(r.httpStatus ?? 400, r.code ?? "bad-request", r.refused)
  return r
}

function info() {
  const l = pairing()
  return {
    gameId: l?.gameId ?? null, status: l?.status ?? null,
    card: content.card, assets: content.images(),
    online: game.isOnline(), maintenance: false, playersOnline: game.playersOnline(),
    clientVersion: GAME.clientVersion, release: content.release(), systems: [],
    protocol: 1, gatewayVersion: VERSION,
  }
}

/** Sends a file, whole or only the requested bytes (Range). */
function sendFile(req, res, filePath, type) {
  if (!fs.existsSync(filePath)) throw new Refusal(404, "not-found")
  const total = fs.statSync(filePath).size
  const m = /^bytes=(\d+)-(\d*)$/.exec(req.headers.range ?? "")
  const start = m ? Number(m[1]) : 0
  const end = m && m[2] ? Math.min(Number(m[2]), total - 1) : total - 1
  if (m && start > end) return res.writeHead(416, { "content-range": `bytes */${total}` }).end()
  res.writeHead(m ? 206 : 200, {
    "content-type": type, "content-length": end - start + 1, "accept-ranges": "bytes",
    ...(m && { "content-range": `bytes ${start}-${end}/${total}` }),
  })
  fs.createReadStream(filePath, { start, end }).pipe(res)
}

async function respond(req, res) {
  const url = new URL(req.url, "http://gateway")
  if (!url.pathname.startsWith(PREFIX)) throw new Refusal(404, "not-found", "route")
  const route = req.method + " " + url.pathname.slice(PREFIX.length)
  const json = (value, httpStatus = 200) =>
    res.writeHead(httpStatus, { "content-type": "application/json; charset=utf-8" }).end(JSON.stringify(value))
  let m

  // Public
  if (route === "GET health") return json({ ok: true, version: VERSION, protocol: 1 })
  if (route === "GET info") return json(info())
  if (route === "GET news") return json(content.news(url.searchParams))
  if (route === "GET patch-notes") return json(content.notes)
  if (route === "GET help") return json(content.help)
  if (route === "GET spaces") return json(content.spaces)
  if (route === "GET docs") return json(content.docsMenu(url.searchParams.get("space")))
  if ((m = /^GET docs\/([a-z0-9-]+)$/.exec(route))) return json(check(content.docPage(m[1])))
  if ((m = /^GET assets\/([0-9a-f]{64})$/.exec(route))) return sendFile(req, res, path.join("storage", "images", m[1]), "image/webp")

  // Game versions
  if (route === "GET releases/latest") return json(check(content.latestRelease()))
  if (route === "GET releases/current") {
    const list = path.join("storage", "release.json.gz")
    if (!fs.existsSync(list)) throw new Refusal(404, "not-found", "no-release")
    return res.writeHead(200, { "content-type": "application/json", "content-encoding": "gzip" }).end(fs.readFileSync(list))
  }
  if ((m = /^GET bundles\/([0-9a-f]{64})$/.exec(route))) return sendFile(req, res, path.join("storage", "bundles", m[1]), "application/octet-stream")

  // Players
  if (route === "POST session") return json(check(openSession((await readBody(req)).ticket)))
  if (route === "GET accounts") return json(game.accountsOf(player(req).pedbeqId))
  if (route === "POST accounts/create") { const s = allowed(req); return json(check(game.createAccount(s.pedbeqId, await readBody(req))), 201) }
  if (route === "POST accounts/link") { const s = allowed(req); return json(check(game.linkAccount(s.pedbeqId, await readBody(req)))) }
  if (route === "POST accounts/password") { const s = player(req); return json(check(game.changePassword(s.pedbeqId, await readBody(req)))) }
  if (route === "POST accounts/delete") { const s = player(req); return json(check(game.deleteAccount(s.pedbeqId, await readBody(req)))) }
  if ((m = /^GET accounts\/(\d+)\/characters$/.exec(route))) return json(check(game.characters(player(req).pedbeqId, Number(m[1]))))
  if ((m = /^GET accounts\/(\d+)\/totp$/.exec(route))) return json(check(game.twoStepState(player(req).pedbeqId, Number(m[1]))))
  if ((m = /^POST accounts\/totp\/(begin|enable|disable)$/.exec(route))) { const s = player(req); return json(check(game.twoStepAction(s.pedbeqId, m[1], await readBody(req)))) }
  if (route === "POST launch") { const s = allowed(req); return json(check(launch.start(s.pedbeqId, await readBody(req)))) }
  if (route === "POST launch/end") { const s = player(req); return json(launch.finish(s.pedbeqId, await readBody(req))) }
  if ((m = /^POST zaap\/(\w+)$/.exec(route))) { const s = player(req); return json(check(launch.zaap(s.pedbeqId, m[1], (await readBody(req)).arguments ?? []))) }

  throw new Refusal(404, "not-found", "route")
}

http.createServer((req, res) => {
  respond(req, res).catch((e) => {
    if (!(e instanceof Refusal)) console.error(e)
    if (res.headersSent) return res.destroy()
    const { httpStatus, code, message } = e instanceof Refusal ? e : { httpStatus: 500, code: "internal", message: "internal" }
    res.writeHead(httpStatus, { "content-type": "application/json" }).end(JSON.stringify({ error: code, message }))
  })
}).listen(PORT, "127.0.0.1", () => console.log(`Gateway ready: http://127.0.0.1:${PORT}${PREFIX}info (public: ${ADDRESS})`))

startLink()
```

## Try it

Once all the files are copied:

```sh
node server.mjs
```

Open `http://127.0.0.1:8080/gateway/v1/info`. `gameId` is `null`: that is normal, the Gateway is not paired yet.

## The two most important answers

**`GET info`** is the launcher's first request. If it receives a different `gameId` from the expected one, it stops: no ticket is sent to the wrong server.

**`GET releases/current`** gives the signed list of the game's files. Without it, the install button can do nothing.

## What is missing for production

- a real database instead of JSON files and memory;
- a limit on attempts per IP address and per account ([page 17](17-security.md));
- an administration page: here, bans are typed on the command line;
- the shop and the votes, if you want them;
- [automatic backups](17-security.md#backups), above all of `gateway-key.pem` and `pairing.json`.

---

<!-- nav -->
[← 03 · Putting your Gateway online](03-hosting.md) · [Contents](../README.md#table-of-contents) · [05 · Linking the Gateway to Pedbeq →](05-link-to-pedbeq.md)
