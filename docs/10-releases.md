# 10 · Publishing a version

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/10-releases.md)

A release is a version of your game. The launcher compares the list of files with what the player already has, then downloads only what is missing.

## 1. Prepare the folder

At the root of the game folder, create `pedbeq-launch.json`. It says what to start on each system:

```json
{
  "version": 1,
  "platforms": {
    "windows": { "kind": "native", "program": "MyGame.exe" },
    "linux": { "kind": "web", "entry": "dist/index.html", "content": "content" }
  }
}
```

| Field | Meaning |
|---|---|
| `kind: "native"` | A program: `program` is its path |
| `kind: "web"` | A page opened by the launcher: `entry` is the page, `content` the folder it may read |
| `files` | Optional, next to `version`: `["dist", "content"]` publishes only these folders, plus this sheet |
| `languages`, `defaultLanguage` | Optional, next to `version`: [the game's languages](#the-games-languages) |

A system that is not listed cannot launch the game. All paths are relative and stay inside the folder.

### The game's languages

The launcher exists in six languages: `fr`, `en`, `es`, `pt`, `de` and `ar`. Your game may have fewer. Say which ones it has, otherwise a player could see empty texts:

```json
{
  "version": 1,
  "languages": ["en", "fr", "de"],
  "defaultLanguage": "en",
  "platforms": { "windows": { "kind": "native", "program": "MyGame.exe" } }
}
```

The launcher takes the first language that is in your list:

1. the player's;
2. your `defaultLanguage`;
3. English;
4. the first one in the list.

| The player's launcher is in | With the sheet above, the game opens in |
|---|---|
| German | German |
| Arabic | English, your default language |

- **Without `languages`**, the launcher assumes `fr`, `en` and `es`. If your game lacks one of them, write the list.
- **Your game must read the language it is given**: `{language}` in the [arguments](09-launching-the-game.md#the-arguments), or `launch.language` in a [web client](11-web-client.md). The launcher does not translate anything.
- **`defaultLanguage` needs launcher 1.41.0 or newer.** It must also be in `languages`.
- **Arabic is read from right to left.** Add `ar` only if your interface and your font can show it.

### Leaving files out

A `.beq-ignore` file at the root works like a `.gitignore`:

```gitignore
# None of this reaches the players
*.log
*.pdb
.git/
sources/
/notes.txt
!important.log
```

- The last matching line decides.
- `!` takes a file back, unless its whole folder is excluded.
- Nothing is excluded automatically: check the list before sending. A password or a key in the folder would be published.

## 2. Send it from the launcher

With a Gateway that offers the `devices/` routes, everything happens in **My servers → Releases**.

1. **Link this PC**, once, with an Administrator game account.

<img src="../images/creator-link-pc.webp" alt="Linking a PC in My servers" width="900">

2. Choose the game folder, then click **Look for changes**.
3. Read the list: added, modified, deleted.
4. Write what changes, then **Send**. The version arrives as a **draft**.
5. **Publish** when you are ready. **Withdraw** brings the previous version back.

<img src="../images/creator-releases.webp" alt="The changes found before sending a version" width="900">

If the connection drops while sending, the launcher tries again by itself and keeps what had already arrived.

The Gateway manager shows the same versions and can publish them too.

<img src="../images/gateway-releases.webp" alt="The client versions in the manager" width="900">

These routes are described in the [reference](19-api-reference.md#the-creators-pc). If you do not write them, build the version directly on the server, as below.

## 3. What the launcher downloads

| Route | Content |
|---|---|
| `GET releases/latest` | A summary: `{ releaseId, version, size }` |
| `GET releases/current` | The signed list, compressed with gzip |
| `GET bundles/{sha256}` | A bundle of bytes, with partial requests (`Range`) |

Three ideas to understand:

- **Bundles.** A game sometimes has more than 100,000 small files. Putting them end to end in bundles of about 8 MB avoids as many downloads.
- **Pieces.** A large file is cut into pieces. If 1 MB changes in a 500 MB file, the player downloads about 1 MB.
- **The signature.** The list is signed with the Gateway's key. The launcher gets the public key from the **Hub**, not from you: even a hacked server without the key cannot distribute other files.

### Why cut according to the content

Cutting every 64 KB would be simple, but a single byte added at the start would shift every piece. Here, a small calculation on the bytes chooses where to cut: after an addition, the following cuts fall back in the same places.

The launcher splits the player's old file the same way to find the pieces they already have. So you need **exactly** these values:

| Setting | Value |
|---|---|
| Minimum, maximum size | 16 KB, 256 KB |
| Mask | `0xffff` |
| Table | 256 xorshift32 numbers, starting from `0x9e3779b9` |

### The signed text

Lines separated by `\n`, with no line break at the end. `⇥` is a tab:

```text
pedbeq-release-v1
game=<gameId>
release=<releaseId>
channel=main
version=1.0.0
published=2026-12-28T10:00:00.000Z
notes=<sha256 of the notes, in hexadecimal>
file⇥<path>⇥<size>⇥<sha256>⇥<sha:size,sha:size… or ->
deleted⇥<path>
```

The position inside the bundles is not signed. This is not an oversight: the hashes are, and they verify the bytes wherever they come from.

## 4. Build a version

```js
// file: release.mjs — node release.mjs <game folder> <version> [notes]
import crypto from "node:crypto"
import fs from "node:fs"
import path from "node:path"
import zlib from "node:zlib"
import { writeJson, pairing } from "./settings.mjs"
import { signText } from "./keys.mjs"

const sha256 = (bytes) => crypto.createHash("sha256").update(bytes).digest("hex")
const MIN = 16 * 1024, MAX = 256 * 1024, LARGE = 1024 * 1024, BUNDLE_SIZE = 8 * 1024 * 1024

const TABLE = (() => {
  let x = 0x9e3779b9
  return Uint32Array.from({ length: 256 }, () => { x ^= x << 13; x ^= x >>> 17; x ^= x << 5; return x >>> 0 })
})()

export function splitBytes(bytes) {
  const pieces = []
  let start = 0, h = 0
  for (let i = 0; i < bytes.length; i++) {
    h = ((h << 1) + TABLE[bytes[i]]) >>> 0
    const size = i + 1 - start
    if ((size >= MIN && (h & 0xffff) === 0) || size >= MAX) {
      pieces.push(bytes.subarray(start, i + 1))
      start = i + 1
      h = 0
    }
  }
  if (start < bytes.length) pieces.push(bytes.subarray(start))
  return pieces
}

export function signedText(r) {
  const lines = [
    "pedbeq-release-v1", "game=" + r.game, "release=" + r.releaseId, "channel=" + r.channel,
    "version=" + r.version, "published=" + r.publishedAt, "notes=" + sha256(Buffer.from(r.notes, "utf8")),
  ]
  for (const f of r.files) {
    const pieces = f.pieces ? f.pieces.map((p) => `${p.sha256}:${p.size}`).join(",") : "-"
    lines.push(["file", f.path, f.size, f.sha256, pieces].join("\t"))
  }
  for (const filePath of r.deleted) lines.push("deleted\t" + filePath)
  return lines.join("\n")
}

/** Packs the bytes into bundles; identical content is written only once. */
function makePacker(folder) {
  fs.mkdirSync(folder, { recursive: true })
  const places = new Map(), bundles = []
  let content = [], size = 0
  const flush = () => {
    if (!content.length) return
    const bytes = Buffer.concat(content)
    const name = sha256(bytes)
    fs.writeFileSync(path.join(folder, name), bytes)
    bundles.push(name)
    content = []; size = 0
  }
  const add = (bytes) => {
    const sha = sha256(bytes)
    if (!places.has(sha)) {
      places.set(sha, { bundle: bundles.length, offset: size })
      content.push(bytes)
      if ((size += bytes.length) >= BUNDLE_SIZE) flush()
    }
    return { sha256: sha, size: bytes.length, ...places.get(sha) }
  }
  return { add, flush, bundles }
}

export function build(folder, version, notes = "") {
  const { gameId } = pairing() ?? {}
  if (!gameId) throw new Error("Pair the Gateway first: node pair.mjs")
  const { add, flush, bundles } = makePacker(path.join("storage", "bundles"))
  const files = []
  for (const e of fs.readdirSync(folder, { recursive: true, withFileTypes: true })) {
    if (!e.isFile()) continue
    const fullPath = path.join(e.parentPath, e.name)
    const filePath = path.relative(folder, fullPath).replaceAll("\\", "/")
    if (/[\t\r\n]/.test(filePath)) throw new Error("Forbidden file name: " + filePath)
    const bytes = fs.readFileSync(fullPath)
    files.push(bytes.length < LARGE
      ? { path: filePath, ...add(bytes) }
      : { path: filePath, size: bytes.length, sha256: sha256(bytes), pieces: splitBytes(bytes).map(add) })
  }
  flush()

  const release = {
    schema: 2, releaseId: "rel_" + crypto.randomBytes(8).toString("hex"), channel: "main", game: gameId, version,
    files, deleted: [], notes, publishedAt: new Date().toISOString(), number: 1, bundles: bundles,
  }
  release.signature = signText(signedText(release), "base64")
  fs.writeFileSync(path.join("storage", "release.json.gz"), zlib.gzipSync(JSON.stringify(release)))
  writeJson(path.join("storage", "release-summary.json"), {
    latest: { releaseId: release.releaseId, version, size: files.reduce((t, f) => t + f.size, 0) },
    info: { id: release.releaseId, version, publishedAt: release.publishedAt },
  })
  return release
}

if (process.argv[1]?.endsWith("release.mjs")) {
  const [folder, version, notes] = process.argv.slice(2)
  if (!folder || !version) throw new Error("Usage: node release.mjs <game folder> <version> [notes]")
  const r = build(folder, version, notes)
  console.log(`Version ${version}: ${r.files.length} files in ${r.bundles.length} bundle(s).`)
}
```

This example takes the **whole** folder and does not read `.beq-ignore`: give it a clean folder. It also reads each file entirely into memory, which does not suit a file of several gigabytes.

For a real update, keep the previous version's bundles and add only the new pieces. Increase `number` with each version and list the files that disappeared in `deleted`.

## Rules for paths

A path is refused if it is absolute, contains `..`, `\` or `:`, is longer than 400 characters, ends with a dot or a space, or uses a name reserved by Windows (`CON`, `NUL`, `COM1`…).

## Several systems

A native game often has a different program per system. The launcher then asks for `releases/current?system=windows`, `mac` or `linux`. Answer with that system's signed list, and announce the systems in `systems` of `info` and of `releases/latest`. A web game has a single list: leave `systems` empty.

## When too many players download

Answer `429` with a `Retry-After` header. The launcher waits, then resumes where it was. Before restarting the Gateway, check that no large download is in progress.

---

<!-- nav -->
[← 09 · Launching the game](09-launching-the-game.md) · [Contents](../README.md#table-of-contents) · [11 · Making a web client →](11-web-client.md)
