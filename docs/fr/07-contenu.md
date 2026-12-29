# 07 · Remplir la page du jeu

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../07-content.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Tout ce que montre la page de ton jeu vient de ton Gateway : tu changes un texte, le launcher l'affiche.

<img src="../../images/gateway-card.webp" alt="La page Fiche et images du manager" width="900">

## Le contenu de l'exemple

```js
// fichier : contenu.mjs
import fs from "node:fs"
import path from "node:path"
import { lire } from "./reglages.mjs"

export const fiche = {
  name: "Mon Serveur", slug: "mon-serveur",
  shortDescription: "Un serveur tactique entre amis.",
  longDescription: "## Bienvenue\n\nUn monde à explorer.",
  gameType: "Dofus 2", language: "fr", tags: ["PvM", "Fun"],
  effectsTheme: "particles", themeColor: "#2f9e44",
}

/** images.json : { "icon": "<sha256>", "cover": "<sha256>" } ; les fichiers sont dans stockage/images/<sha256>. */
export const images = () =>
  Object.fromEntries(Object.entries(lire("images.json", {})).map(([role, sha]) => [role, "/gateway/v1/assets/" + sha]))

const toutes = [
  {
    id: 1, title: "Ouverture du serveur", summary: "Rejoins-nous !", body: "Le serveur ouvre **vendredi** à 18 h.",
    category: "Serveur", imageSha256: "", featured: true, publishedAt: 1800000000, commentsEnabled: false, reactionsEnabled: false,
  },
]

export function actualites(demande) {
  const une = demande.get("featured")
  const debut = Math.max(0, Number(demande.get("offset")) || 0)
  const nombre = Math.min(200, Number(demande.get("limit")) || 50)
  return toutes.filter((n) => une === null || n.featured === (une === "1")).slice(debut, debut + nombre)
}

export const notes = [{ id: 1, version: "1.0.0", title: "Première version", body: "- Ouverture du monde", publishedAt: 1800000000 }]

export const aide = {
  links: [{ id: 1, kind: "website", label: "Notre site", url: "https://monjeu.example", icon: "" }],
  faq: [{ id: 1, question: "Comment créer un compte ?", answer: "Onglet **Comptes**, puis **Créer un compte**.", docSlug: "debuter" }],
  faqSearch: false,
}

export const espaces = [{
  id: 1, slug: "guide", title: "Documentation", description: "Tout pour bien jouer.", kind: "pages", icon: "book-open",
  menu: true, next: "scroll", search: false, suggest: false, listed: true,
}]
const pages = [{ id: 1, spaceId: 1, slug: "debuter", title: "Bien débuter", icon: "rocket", parentId: 0, sortOrder: 0, body: "# Bien débuter\n\nCrée ton personnage." }]

export const menuDocs = (espace) =>
  espace && espace !== "guide" ? [] : pages.map(({ body, spaceId, ...menu }) => menu)
export const pageDoc = (slug) => pages.find((p) => p.slug === slug) ?? { statut: 404, code: "not-found", erreur: "route" }

// Ces deux réponses viennent de la version fabriquée par release.mjs (page 10).
const resume = () => lire(path.join("stockage", "release-resume.json"), null)
export const derniereRelease = () => resume()?.latest ?? { statut: 404, code: "not-found", erreur: "no-release" }
export const release = () => resume()?.info ?? null

fs.mkdirSync(path.join("stockage", "images"), { recursive: true })
```

## La fiche

| Champ | À quoi il sert |
|---|---|
| `shortDescription` | Sous le nom du jeu et dans l'annuaire |
| `longDescription` | Markdown, sur la page du jeu |
| `themeColor` | La couleur des boutons et des liens de ta page |
| `effectsTheme` | L'ambiance du fond : `none`, `particles`, `mist` ou `embers` |

## Les images

`assets` relie un rôle à une adresse :

| Rôle | Où on la voit |
|---|---|
| `icon` | Barre de gauche, onglets, annuaire |
| `cover` | Carte de l'annuaire |
| `background` | Grand fond de la page |
| `background_video` | Fond animé (MP4 ou WebM) |
| `logo` | À la place du nom écrit |
| `layer1` à `layer3` | Couches qui bougent avec la souris |

Le nom d'un fichier est son SHA-256. Une image modifiée change donc d'adresse, et le launcher ne garde jamais l'ancienne par erreur. Pour en ajouter une :

```js
// fichier : ajouter-image.mjs — node ajouter-image.mjs cover ma-couverture.webp
import crypto from "node:crypto"
import fs from "node:fs"
import path from "node:path"
import { ecrire, lire } from "./reglages.mjs"

const [role, source] = process.argv.slice(2)
const octets = fs.readFileSync(source)
const sha = crypto.createHash("sha256").update(octets).digest("hex")
fs.mkdirSync(path.join("stockage", "images"), { recursive: true })
fs.writeFileSync(path.join("stockage", "images", sha), octets)
ecrire("images.json", { ...lire("images.json", {}), [role]: sha })
console.log(`${role} → ${sha}`)
```

L'exemple envoie toutes les images comme du WebP. Un vrai Gateway garde le type de chaque fichier et vérifie le contenu, pas seulement l'extension. Limites conseillées : 25 Mo par image, 300 Mo par vidéo.

Pour l'annuaire, le Hub reçoit `iconUrl` et `coverUrl` dans [`profile`](05-relier-au-hub.md#la-fiche-envoyée-au-hub) : mets-y des adresses HTTPS complètes.

## Actualités et notes de version

`GET news` accepte `offset`, `limit` et `featured` (`1` : seulement le carrousel, `0` : seulement les autres). Le corps est en Markdown.

<img src="../../images/gateway-news.webp" alt="La liste des actualités dans le manager" width="900">

Si `commentsEnabled` ou `reactionsEnabled` vaut `true`, ajoute aussi les routes `news/{id}/social`, `reaction` et `comments` ([référence](19-reference-api.md#contenu-public)).

## Partager sur Discord

Une petite commande poste une actualité ou un patch note dans un salon de ton Discord. Pas besoin de bot : dans les paramètres du salon, ouvre **Intégrations → Webhooks**, crées-en un et copie son adresse.

```js
// fichier : discord.mjs — node discord.mjs news 1 | node discord.mjs patch 1
import { actualites, fiche, notes } from "./contenu.mjs"
import { ADRESSE, ecrire, lire } from "./reglages.mjs"

const WEBHOOK = process.env.DISCORD_WEBHOOK // un secret : jamais dans le code
const [genre, id] = process.argv.slice(2)
const liste = { news: actualites(new URLSearchParams("limit=200")), patch: notes }[genre] ?? []
const article = liste.find((p) => p.id === Number(id))
if (!WEBHOOK || !article) throw new Error("DISCORD_WEBHOOK manque, ou cet article n'existe pas")

const message = {
  embeds: [{
    title: article.title.slice(0, 256),
    description: (article.summary || article.body).slice(0, 4000),
    url: `https://pedbeq.com/g/${fiche.slug}/${genre === "news" ? "n" : "p"}/${article.id}`, // ouvre l'article dans le launcher
    color: parseInt(fiche.themeColor.slice(1), 16),
    timestamp: new Date(article.publishedAt * 1000).toISOString(),
    ...(article.imageSha256 && { image: { url: `${ADRESSE}/gateway/v1/assets/${article.imageSha256}` } }),
  }],
  allowed_mentions: { parse: [] }, // un « @everyone » dans le texte ne prévient personne
}
const envoyer = (method, adresse) =>
  fetch(adresse, { method, headers: { "content-type": "application/json" }, body: JSON.stringify(message) })

const envoyes = lire("discord.json", {}) // "news-1" → le numéro du message
const cle = `${genre}-${article.id}`
let reponse = envoyes[cle] && (await envoyer("PATCH", `${WEBHOOK}/messages/${envoyes[cle]}`))
if (!reponse || reponse.status === 404) reponse = await envoyer("POST", WEBHOOK + "?wait=true") // nouveau, ou supprimé sur Discord
if (!reponse.ok) throw new Error("Discord a répondu " + reponse.status)
ecrire("discord.json", { ...envoyes, [cle]: (await reponse.json()).id })
console.log("Partagé : " + article.title)
```

- Relancée pour le même article, elle **corrige** le message au lieu d'en poster un deuxième.
- Celui qui a l'adresse du webhook peut écrire dans ton salon. Si elle fuite, supprime-le dans Discord et crées-en un autre.
- Un salon par langue ? Un webhook pour chacun, et le texte dans sa langue.
- Réponse `429` : tu envoies trop vite. Attends le temps donné dans `retry-after`.

## Documentation et aide

- Un **espace** est une documentation complète. `spaces` donne la liste, `docs?space=guide` son menu, `docs/{slug}` une page.
- `next` choisit comment passer à la page suivante : `scroll`, `button` ou `none`.
- `parentId` range une page sous une autre. Deux niveaux au plus.
- Une image dans une page s'écrit `![Légende](asset:<sha256>)`.
- `help` donne les liens et la FAQ. `docSlug` relie une question à une page.

Types de lien reconnus : `discord`, `website`, `support`, `doc`, `facebook`, `x`, `youtube`, `twitch`, `tiktok`, `instagram`, `reddit`, `telegram`, `whatsapp`, `github`, `kick`, `bluesky`, `threads`, `other`.

## Les langues

Le launcher ajoute `?lang=fr` (ou `en`, `es`…) à ses demandes. Réponds dans cette langue si tu as la traduction, sinon dans ta langue principale : une page dans une autre langue vaut mieux qu'une page vide.

Cela concerne la page de ton jeu. Pour la langue **dans** le jeu, vois [la fiche de lancement](10-releases.md#les-langues-du-jeu).

---

<!-- nav -->
[← 06 · Reconnaître les joueurs](06-joueurs-et-sessions.md) · [Sommaire](../../README.fr.md#sommaire) · [08 · Les comptes de jeu →](08-comptes.md)
