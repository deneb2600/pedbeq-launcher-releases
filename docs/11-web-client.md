# 11 · Making a web client

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/11-client-web.md)

A web client is a game written in HTML, JavaScript and WebGL. The launcher opens it itself in a tab, so a single client is enough for Windows, Mac and Linux.

## Why not a simple website?

A normal web page cannot open a TCP connection to a Dofus server, nor read thousands of files from the disk. So the launcher adds a **bridge**, `window.pedbeqHost`, with just what is needed.

```mermaid
flowchart LR
  subgraph Launcher tab
    P[Your web page] --> B[window.pedbeqHost]
  end
  B -- TCP --> S[Game server]
  B -- local TCP --> Z[Launcher Zaap]
  B -- read --> C[content/ of the game]
  B -- read and write --> D[Player settings]
```

Your page has no access to Node. Through this bridge it can reach the game server given by your Gateway and the launcher's Zaap, nothing else.

## A complete page

```html
<!-- file: dist/index.html -->
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>My game</title>
<style>html, body { margin: 0; height: 100%; background: #0b0b0f; color: #fff; font: 16px system-ui }</style>
<pre id="log"></pre>
<script src="./game.js"></script>
</html>
```

```js
// file: dist/game.js
const bridge = window.pedbeqHost
const log = (text) => { document.getElementById("log").textContent += text + "\n" }

function startGame() {
  if (!bridge) return log("Open this game from Pedbeq.")
  const { "game.host": host, "game.port": port, "account.name": account, language } = bridge.launch

  // 1. Read a game file, shipped in content/
  bridge.loading(20)
  const raw = bridge.fs.read(`app:/texts-${language}.json`) ?? bridge.fs.read("app:/texts-en.json")
  const texts = raw ? JSON.parse(new TextDecoder().decode(raw)) : { hello: "Hello" }
  log(`${texts.hello} ${account}`)

  // 2. Remember a setting, separate for each account
  const settings = "app-storage:/settings.json"
  const visits = (bridge.fs.exists(settings) ? JSON.parse(new TextDecoder().decode(bridge.fs.read(settings))).visits : 0) + 1
  bridge.fs.write(settings, new TextEncoder().encode(JSON.stringify({ visits })))
  bridge.loading(60)

  // 3. Connect to the game server
  const connection = bridge.tcpConnect(host, Number(port), {
    onConnect: () => { log("Connected."); bridge.loading(100) },
    onData: receive,
    onClose: () => log("Connection closed."),
    onError: (message) => { log("Error: " + message); bridge.loading(100) },
  })
  window.addEventListener("beforeunload", () => connection.close())
}

// The network cuts wherever it likes: keep the rest until there is a whole message.
let rest = new Uint8Array(0)
function receive(bytes) {
  const all = new Uint8Array(rest.length + bytes.length)
  all.set(rest)
  all.set(bytes, rest.length)
  let o = 0
  for (;;) {
    const m = readMessage(all, o)
    if (!m) break
    log(`Message ${m.id}, ${m.body.length} bytes`)
    o = m.end
  }
  rest = all.slice(o)
}

/** A Dofus 2 message from the server: 2 bytes (14-bit number, 2-bit size of the length), length, body. */
function readMessage(b, o) {
  if (b.length - o < 2) return null
  const header = (b[o] << 8) | b[o + 1]
  const n = header & 3
  if (b.length - o < 2 + n) return null
  let bodyLength = 0
  for (let i = 0; i < n; i++) bodyLength = bodyLength * 256 + b[o + 2 + i]
  const start = o + 2 + n
  if (b.length < start + bodyLength) return null
  return { id: header >> 2, body: b.slice(start, start + bodyLength), end: start + bodyLength }
}

startGame()
```

In the other direction, a client message has 4 more bytes after the header: a counter that goes up with each message sent.

The `receive` function fixes the most common mistake: believing that one `onData` call equals one message. It can contain half of one, or three.

## The bridge in detail

### Connection

`tcpConnect(host, port, { onConnect, onData, onClose, onError })` returns `{ write(bytes), close() }`.

- `onData` receives a `Uint8Array` and `write` expects one.
- Only the `gameHost` given by your Gateway (its name or its IP addresses) and the Zaap are allowed. Any other address gives a "connection refused by Pedbeq" error.
- If your login server sends the player to a second server (the world), that one must be **on the same machine**, on another port if you like.

### Files

| Path | Content | Rights |
|---|---|---|
| `app:/…` | The launch sheet's `content` folder | Read |
| `app-storage:/…` | One folder per game and per account | Read and write |

Functions of `pedbeqHost.fs`: `read`, `exists`, `isDirectory`, `list`, `write(path, bytes, append?)`, `remove`, `mkdir`, `size`, `modified`. They are **synchronous**: read large files during a loading screen, not during a fight. `read` returns `null` if the file does not exist.

### The rest

| Item | Role |
|---|---|
| `launch` | The launch values: `game.host`, `game.port`, `language`, `account.name`, `account.id`, `ticket`, `zaap.port`, `graphics.quality`… Always text |
| `args` | The arguments, as for a program: useful for a Dofus client ported to the web |
| `loading(percent?)` | The launcher's loading screen, up to 100. Without a number: loading with no percentage |
| `notify()` | A dot on the tab, for example "your turn" |
| `exit(code)` | Closes the tab |
| `openUrl(url)` | Opens an address in the player's browser |
| `hash("md5" \| "sha1" \| "sha256", bytes)` | Immediate hash |
| `decodeImage(bytes)` | `{ width, height, rgba }`, or `null` |
| `runtime` | System, architecture and browser version |

`graphics.quality` is the player's choice in the launcher: `low`, `medium`, `high`, or empty if they have not chosen. Use it to set your effects at the first start. If the player then changes a setting in your game, keep theirs until the launcher's value changes.

If you never call `loading`, the game is shown as soon as the page is loaded. If you start calling it, go all the way to 100, **even after an error**, so that the player sees the message.

## Connecting to the right server

`pedbeqHost.launch["game.host"]` comes from your Gateway. Always use it, and keep the address of your `config.xml` only for a launch without Pedbeq. If the original client checks a signature of `config.xml`, leave the file untouched and replace the address when opening the connection.

For logging in, there are two choices, as for a program ([page 09](09-launching-the-game.md)):

- send `launch.ticket` to your game server;
- or talk to the Zaap with `tcpConnect("127.0.0.1", Number(launch["zaap.port"]), …)`. For the Zaap to start, your launch arguments must use a `zaap.` placeholder.

## Building with Vite

```js
// vite.config.js
export default { base: "./", build: { outDir: "dist" } }
```

`base: "./"` is essential: the page is opened from a folder on the player's PC, not from the root of a site. With `/assets/…`, you would get a black page.

The launch sheet:

```json
{
  "version": 1,
  "files": ["dist", "content"],
  "platforms": {
    "windows": { "kind": "web", "entry": "dist/index.html", "content": "content" },
    "mac": { "kind": "web", "entry": "dist/index.html", "content": "content" },
    "linux": { "kind": "web", "entry": "dist/index.html", "content": "content" }
  }
}
```

## What the page cannot do

- navigate to another page: reload your content in the same one;
- open a window: an `https://` link goes to the player's browser;
- use the microphone, the camera or the location;
- write to `app:/`, or leave its two folders.

## Working without Pedbeq

To develop in a browser, make a fake bridge before loading the game. It is enough for the interface; for the network, use **My servers → Local game**.

```js
window.pedbeqHost ??= {
  launch: { "game.host": "127.0.0.1", "game.port": "5555", "account.name": "test", language: "en" },
  args: [],
  loading() {}, notify() {}, exit() {}, openUrl: (u) => window.open(u),
  fs: { read: () => null, exists: () => false, write() {}, list: () => [] },
  tcpConnect: (h, p, e) => (setTimeout(() => e.onError("no network in the browser")), { write() {}, close() {} }),
}
```

Next: [converting the game's content](12-converting-content.md) to formats a web page can read.

---

<!-- nav -->
[← 10 · Publishing a version](10-releases.md) · [Contents](../README.md#table-of-contents) · [12 · Converting your content →](12-converting-content.md)
