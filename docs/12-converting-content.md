# 12 · Converting your content

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/12-convertir-le-contenu.md)

Browsers no longer read Flash. To make a [web client](11-web-client.md), the original client's archives and images must move to current formats. The conversion is done **once, on your PC**; players only receive the result.

> Only convert content you have the rights to. You are responsible for what your Gateway distributes. This page explains a method; it provides no game file.

## The plan

| Original format | What it is | Result | Difficulty |
|---|---|---|---|
| `.d2p` | File archive | Normal folders | Easy |
| `.png`, `.jpg`, `.mp3` | Images and sounds | Kept as they are | — |
| `.d2o`, `.d2i`, `.dlm`, `.ele` | Data, texts, maps, scenery | Kept, read by your client | Medium |
| `.swf` of one image | Icon, interface element | `.svg` or `.png` | Medium |
| `.swf` with several symbols | Interface library | A folder of `.svg` and a JSON sheet | Medium |
| Font `.swl` | Font inside a SWF | `.ttf` | Medium |
| Character `.swl` | Vector animation | Your own format, in compressed JSON | **Hard** |
| `.flv` | Video | `.mp4` | Easy |

Useful tools: [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler) (needs Java) for SWF files, and [ffmpeg](https://ffmpeg.org) for videos.

## 1. Unpacking D2P files

A D2P is an archive: the files end to end, an index, then 24 closing bytes that say where the index is. Numbers are big-endian.

```text
[02 01] [data…] [properties and index, in either order] [end: 6 integers of 4 bytes]
end = start of the data, size of the data, start of the index, number of entries,
      start of the properties, number of properties
entry = name (2-byte length + UTF-8), position (4 bytes), length (4 bytes)
```

The trap: an entry's position is counted **from the start of the data**, not from the start of the file.

```js
// file: unpack-d2p.mjs — node unpack-d2p.mjs archive.d2p output-folder
import fs from "node:fs"
import path from "node:path"

export function* readD2p(file) {
  const b = fs.readFileSync(file)
  if (b[0] !== 2 || b[1] !== 1) throw new Error("This is not a D2P: " + file)
  const dataStart = b.readUInt32BE(b.length - 24)
  let o = b.readUInt32BE(b.length - 16)
  const count = b.readUInt32BE(b.length - 12)
  for (let i = 0; i < count; i++) {
    const l = b.readUInt16BE(o)
    const name = b.toString("utf8", o + 2, o + 2 + l)
    o += 2 + l
    const position = dataStart + b.readUInt32BE(o)
    const length = b.readUInt32BE(o + 4)
    o += 8
    yield { name, bytes: b.subarray(position, position + length) }
  }
}

if (process.argv[1]?.endsWith("unpack-d2p.mjs")) {
  const [archive, output] = process.argv.slice(2)
  const root = path.resolve(output)
  let count = 0
  for (const { name, bytes } of readD2p(archive)) {
    const target = path.resolve(root, name)
    // A name like "../../file" must never leave the chosen folder.
    if (!target.startsWith(root + path.sep)) throw new Error("Path refused: " + name)
    fs.mkdirSync(path.dirname(target), { recursive: true })
    fs.writeFileSync(target, bytes)
    count++
  }
  console.log(`${count} files in ${root}`)
}
```

A series `bitmap0.d2p`, `bitmap0_1.d2p`… forms one large archive: unpack them all into the same folder. In the properties, the `link` key gives the name of the next one.

## 2. Opening a SWL

A SWL is a SWF with a small header in front:

```text
4C | version (1 byte) | frames per second (4 bytes) | number of classes (4 bytes)
   | class names (2-byte length + UTF-8 each) | a complete SWF
```

```js
// file: swl.mjs
import zlib from "node:zlib"

/** The decompressed SWF hidden in a SWF or a SWL. */
export function openSwl(b) {
  const classes = []
  let o = 0
  if (b[0] === 0x4c) {
    const count = b.readInt32BE(6)
    o = 10
    for (let i = 0; i < count; i++) {
      const l = b.readUInt16BE(o)
      classes.push(b.toString("utf8", o + 2, o + 2 + l))
      o += 2 + l
    }
  }
  const swf = b.subarray(o)
  const signature = swf.toString("latin1", 0, 3)
  if (signature === "FWS") return { classes, swf }
  if (signature === "CWS") // compressed after the first 8 bytes
    return { classes, swf: Buffer.concat([Buffer.from("FWS"), swf.subarray(3, 8), zlib.inflateSync(swf.subarray(8))]) }
  throw new Error("Unsupported format: " + signature)
}
```

Write `swf` to a `.swf` file: JPEXS and the other tools can then read it.

## 3. Images and interface

With JPEXS on the command line:

```sh
java -jar ffdec.jar -format frame:svg -export frame output/ icon.swf
java -jar ffdec.jar -format sprite:svg,shape:svg -export sprite,shape output/ theme.swf
```

The drawing is not enough. Also note, in a small JSON next to it, what Flash knew:

```json
{
  "kind": "library",
  "symbols": {
    "btnOk": {
      "labels": { "1": "normal", "2": "over", "3": "pressed", "4": "disabled" },
      "scale9": { "x": 8, "y": 8, "width": 64, "height": 16 },
      "files": [{ "file": "btnOk/1.svg", "x": -4, "y": -4, "w": 80, "h": 32 }]
    }
  }
}
```

| Data | Why keep it |
|---|---|
| `x`, `y` | Flash's origin point is not always the corner of the image. Without it, everything is shifted |
| `labels` | A button's states: normal, hovered, pressed, disabled |
| `scale9` | The edges that must not stretch when a frame grows |

Compare a few results with the original game. Shadows, glows and masks are what gets lost most often.

## 4. Fonts

```sh
java -jar ffdec.jar -format font:ttf -export font output/ font.swf
```

If a browser refuses the font while Windows accepts it, its `cmap` table (character → glyph) is often badly sorted. Open it and save it again with an editor such as FontForge, which rebuilds it.

## 5. Videos

```sh
ffmpeg -i intro.flv -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 160k -movflags +faststart intro.mp4
```

`yuv420p` and `+faststart` are not details: without them, some videos stay black or wait until they are fully loaded.

## 6. Animated characters

This is the longest part. Exporting every frame of every animation would give millions of files. Keep Flash's structure instead:

1. open the SWL and read the SWF's blocks ("tags");
2. convert each **shape** once, into SVG paths (`M`, `L`, `Q`);
3. for each animation, keep the **list of changes** frame by frame: which drawing, at which depth, in which position;
4. compress it all, and replay the list in a `canvas` or in WebGL.

```json
{
  "frameRate": 25,
  "shapes": { "12": { "box": [0, 0, 640, 900], "paths": [["#8a5a2b", "M0 0L640 0Q700 450 0 900"]] } },
  "animations": {
    "AnimWalk_1": [
      [{ "depth": 1, "shape": 12, "matrix": [1, 0, 0, 1, 0, 0] }],
      [{ "depth": 1, "matrix": [1, 0, 0, 1, 2, -1] }]
    ]
  }
}
```

Three traps:

- Flash counts in **twips**: 20 twips make 1 pixel.
- A Flash fill is described by scattered edges, with one colour on the left and one on the right. You must join them end to end to rebuild a closed outline.
- Some shapes change between two drawings ("morph"): keep the start drawing and the end one.

Start with **a single** character standing still, then its walk. Convert the rest only once those two are right.

## 7. Organising the result

Keep the game's original paths, so your client finds each file without a complicated table:

```text
my-game/
├─ pedbeq-launch.json
├─ dist/                  the built web client
└─ content/
   ├─ manifest.json
   ├─ data/common/*.d2o
   ├─ data/i18n/*.d2i
   ├─ gfx/items/bitmap/1001.png
   ├─ maps/0/12345.dlm
   ├─ fonts/
   └─ audio/
```

`manifest.json` answers three questions:

```json
{
  "paks": { "content/gfx/items/bitmap0.d2p": "gfx/items/bitmap/" },
  "converted": { "gfx/intro.flv": "gfx/intro.mp4", "ui/icon.swf": "ui/icon.svg" },
  "aliases": { "gfx/items/bitmap/1002.png": "gfx/items/bitmap/1001.png" }
}
```

| Key | Question |
|---|---|
| `paks` | Where did this archive's content go? |
| `converted` | Which file replaces this one? |
| `aliases` | Which identical file should be read instead? Many games have duplicates |

The requested path is then resolved like this:

```js
const resolve = (m, filePath) => {
  const converted = m.converted[filePath] ?? filePath
  return m.aliases[converted] ?? converted
}
```

The launcher does not require this manifest: your client is the one reading it. The launcher only needs `pedbeq-launch.json`.

## 8. Before publishing

- Publish only `dist/` and `content/`: tools, sources and temporary files stay with you (`files` in the [launch sheet](10-releases.md#1-prepare-the-folder)).
- Linux is case-sensitive: `Icon.png` and `icon.png` are two different files there.
- Run a full conversion into an empty folder from time to time, to be sure it works without leftovers.

---

<!-- nav -->
[← 11 · Making a web client](11-web-client.md) · [Contents](../README.md#table-of-contents) · [13 · The shop →](13-shop.md)
