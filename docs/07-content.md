# 07 · Filling the game page

**English** · [Français](fr/07-contenu.md)

Everything on your game's page comes from your Gateway: change a text, and the launcher shows it.

<img src="../images/gateway-card.webp" alt="The manager's card and images page" width="900">

## The example's content

```js
// file: content.mjs
import fs from "node:fs"
import path from "node:path"
import { readJson } from "./settings.mjs"

export const card = {
  name: "My Server", slug: "my-server",
  shortDescription: "A tactical server among friends.",
  longDescription: "## Welcome\n\nA world to explore.",
  gameType: "Dofus 2", language: "en", tags: ["PvM", "Fun"],
  effectsTheme: "particles", themeColor: "#2f9e44",
}

/** images.json: { "icon": "<sha256>", "cover": "<sha256>" }; the files are in storage/images/<sha256>. */
export const images = () =>
  Object.fromEntries(Object.entries(readJson("images.json", {})).map(([role, sha]) => [role, "/gateway/v1/assets/" + sha]))

const all = [
  {
    id: 1, title: "Server opening", summary: "Join us!", body: "The server opens on **Friday** at 6 pm.",
    category: "Server", imageSha256: "", featured: true, publishedAt: 1800000000, commentsEnabled: false, reactionsEnabled: false,
  },
]

export function news(query) {
  const featuredOnly = query.get("featured")
  const start = Math.max(0, Number(query.get("offset")) || 0)
  const count = Math.min(200, Number(query.get("limit")) || 50)
  return all.filter((n) => featuredOnly === null || n.featured === (featuredOnly === "1")).slice(start, start + count)
}

export const notes = [{ id: 1, version: "1.0.0", title: "First version", body: "- The world opens", publishedAt: 1800000000 }]

export const help = {
  links: [{ id: 1, kind: "website", label: "Our website", url: "https://mygame.example", icon: "" }],
  faq: [{ id: 1, question: "How do I create an account?", answer: "**Accounts** tab, then **Create an account**.", docSlug: "getting-started" }],
  faqSearch: false,
}

export const spaces = [{
  id: 1, slug: "guide", title: "Documentation", description: "Everything you need to play well.", kind: "pages", icon: "book-open",
  menu: true, next: "scroll", search: false, suggest: false, listed: true,
}]
const pages = [{ id: 1, spaceId: 1, slug: "getting-started", title: "Getting started", icon: "rocket", parentId: 0, sortOrder: 0, body: "# Getting started\n\nCreate your character." }]

export const docsMenu = (space) =>
  space && space !== "guide" ? [] : pages.map(({ body, spaceId, ...menu }) => menu)
export const docPage = (slug) => pages.find((p) => p.slug === slug) ?? { httpStatus: 404, code: "not-found", refused: "route" }

// These two answers come from the version built by release.mjs (page 10).
const summary = () => readJson(path.join("storage", "release-summary.json"), null)
export const latestRelease = () => summary()?.latest ?? { httpStatus: 404, code: "not-found", refused: "no-release" }
export const release = () => summary()?.info ?? null

fs.mkdirSync(path.join("storage", "images"), { recursive: true })
```

## The card

| Field | What it is for |
|---|---|
| `shortDescription` | Under the game's name and in the directory |
| `longDescription` | Markdown, on the game's page |
| `themeColor` | The colour of your page's buttons and links |
| `effectsTheme` | The mood of the background: `none`, `particles`, `mist` or `embers` |

## The images

`assets` links a role to an address:

| Role | Where it is seen |
|---|---|
| `icon` | Left bar, tabs, directory |
| `cover` | Directory card |
| `background` | The page's large background |
| `background_video` | Animated background (MP4 or WebM) |
| `logo` | In place of the written name |
| `layer1` to `layer3` | Layers that move with the mouse |

A file's name is its SHA-256. A modified image therefore gets a new address, and the launcher never keeps the old one by mistake. To add one:

```js
// file: add-image.mjs — node add-image.mjs cover my-cover.webp
import crypto from "node:crypto"
import fs from "node:fs"
import path from "node:path"
import { writeJson, readJson } from "./settings.mjs"

const [role, source] = process.argv.slice(2)
const bytes = fs.readFileSync(source)
const sha = crypto.createHash("sha256").update(bytes).digest("hex")
fs.mkdirSync(path.join("storage", "images"), { recursive: true })
fs.writeFileSync(path.join("storage", "images", sha), bytes)
writeJson("images.json", { ...readJson("images.json", {}), [role]: sha })
console.log(`${role} → ${sha}`)
```

The example sends every image as WebP. A real Gateway keeps each file's type and checks the content, not just the extension. Suggested limits: 25 MB per image, 300 MB per video.

For the directory, the Hub receives `iconUrl` and `coverUrl` in [`profile`](05-link-to-pedbeq.md#the-card-sent-to-the-hub): use full HTTPS addresses there.

## News and patch notes

`GET news` accepts `offset`, `limit` and `featured` (`1`: only the carousel, `0`: only the others). The body is Markdown.

<img src="../images/gateway-news.webp" alt="The list of news in the manager" width="900">

If `commentsEnabled` or `reactionsEnabled` is `true`, also add the `news/{id}/social`, `reaction` and `comments` routes ([reference](19-api-reference.md#public-content)).

## Documentation and help

- A **space** is a complete documentation. `spaces` gives the list, `docs?space=guide` its menu, `docs/{slug}` one page.
- `next` chooses how to move to the next page: `scroll`, `button` or `none`.
- `parentId` puts a page under another one. Two levels at most.
- An image in a page is written `![Caption](asset:<sha256>)`.
- `help` gives the links and the FAQ. `docSlug` links a question to a page.

Recognised link types: `discord`, `website`, `support`, `doc`, `facebook`, `x`, `youtube`, `twitch`, `tiktok`, `instagram`, `reddit`, `telegram`, `whatsapp`, `github`, `kick`, `bluesky`, `threads`, `other`.

## Languages

The launcher adds `?lang=en` (or `fr`, `es`…) to its requests. Answer in that language if you have the translation, otherwise in your main language: a page in another language is better than an empty page.

---

<!-- nav -->
[← 06 · Recognising players](06-players-and-sessions.md) · [Contents](../README.md#table-of-contents) · [08 · Game accounts →](08-accounts.md)
