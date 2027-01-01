# 10 · Publier une version

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../10-releases.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Une release est une version de ton jeu. Le launcher compare la liste des fichiers avec ce que le joueur a déjà, puis télécharge seulement ce qui manque.

## 1. Préparer le dossier

À la racine du dossier du jeu, crée `pedbeq-launch.json`. Il dit quoi démarrer sur chaque système :

```json
{
  "version": 1,
  "platforms": {
    "windows": { "kind": "native", "program": "MonJeu.exe" },
    "linux": { "kind": "web", "entry": "dist/index.html", "content": "content" }
  }
}
```

| Champ | Sens |
|---|---|
| `kind: "native"` | Un programme : `program` est son chemin |
| `kind: "web"` | Une page ouverte par le launcher : `entry` est la page, `content` le dossier qu'elle peut lire |
| `files` | Facultatif, à côté de `version` : `["dist", "content"]` publie seulement ces dossiers, et cette fiche |
| `languages`, `defaultLanguage` | Facultatif, à côté de `version` : [les langues du jeu](#les-langues-du-jeu) |

Un système absent ne peut pas lancer le jeu. Tous les chemins sont relatifs et restent dans le dossier.

### Les langues du jeu

Le launcher existe en six langues : `fr`, `en`, `es`, `pt`, `de` et `ar`. Ton jeu en a peut-être moins. Dis lesquelles il a, sinon un joueur pourrait voir des textes vides :

```json
{
  "version": 1,
  "languages": ["fr", "en", "de"],
  "defaultLanguage": "fr",
  "platforms": { "windows": { "kind": "native", "program": "MonJeu.exe" } }
}
```

Le launcher prend la première langue qui est dans ta liste :

1. celle du joueur ;
2. ta `defaultLanguage` ;
3. l'anglais ;
4. la première de la liste.

| Le launcher du joueur est en | Avec la fiche ci-dessus, le jeu s'ouvre en |
|---|---|
| Allemand | Allemand |
| Arabe | Français, ta langue par défaut |

- **Sans `languages`**, le launcher suppose `fr`, `en` et `es`. S'il manque l'une d'elles à ton jeu, écris la liste.
- **Ton jeu doit lire la langue reçue** : `{language}` dans les [arguments](09-lancer-le-jeu.md#les-arguments), ou `launch.language` dans un [client web](11-client-web.md). Le launcher ne traduit rien.
- **`defaultLanguage` demande le launcher 1.41.0 ou plus récent.** Elle doit aussi être dans `languages`.
- **L'arabe se lit de droite à gauche.** Ajoute `ar` seulement si ton interface et ta police savent l'afficher.

### Laisser des fichiers de côté

Un fichier `.beq-ignore` à la racine fonctionne comme un `.gitignore` :

```gitignore
# Rien de tout ça ne part chez les joueurs
*.log
*.pdb
.git/
sources/
/notes.txt
!important.log
```

- La dernière ligne qui correspond décide.
- `!` reprend un fichier, sauf si son dossier entier est exclu.
- Rien n'est exclu tout seul : vérifie la liste avant d'envoyer. Un mot de passe ou une clé dans le dossier serait publié.

## 2. Envoyer depuis le launcher

Avec un Gateway qui propose les routes `devices/`, tout se fait dans **Mes serveurs → Releases**.

1. **Lie ce PC**, une seule fois, avec un compte de jeu Administrator.

<img src="../../images/creator-link-pc.webp" alt="La liaison d'un PC dans Mes serveurs" width="900">

2. Choisis le dossier du jeu, puis clique sur **Chercher les changements**.
3. Lis la liste : ajoutés, modifiés, supprimés.
4. Écris ce qui change, puis **Envoyer**. La version arrive en **brouillon**.
5. **Publie** quand tu es prêt. **Retirer** remet la version précédente.

<img src="../../images/creator-releases.webp" alt="Les changements trouvés avant l'envoi d'une version" width="900">

Si la connexion coupe pendant l'envoi, le launcher réessaie tout seul et reprend ce qui était déjà arrivé.

Le manager du Gateway montre les mêmes versions et permet aussi de les publier.

<img src="../../images/gateway-releases.webp" alt="Les versions du client dans le manager" width="900">

Ces routes sont décrites dans la [référence](19-reference-api.md#pc-du-créateur). Si tu ne les écris pas, fabrique la version directement sur le serveur, comme ci-dessous.

## 3. Ce que le launcher télécharge

| Route | Contenu |
|---|---|
| `GET releases/latest` | Un résumé : `{ releaseId, version, size }` |
| `GET releases/current` | La liste signée, compressée en gzip |
| `GET bundles/{sha256}` | Un paquet d'octets, avec les demandes partielles (`Range`) |

Trois idées à comprendre :

- **Les paquets.** Un jeu a parfois plus de 100 000 petits fichiers. Les mettre bout à bout dans des paquets d'environ 8 Mo évite autant de téléchargements.
- **Les morceaux.** Un gros fichier est coupé en morceaux. Si 1 Mo change dans un fichier de 500 Mo, le joueur télécharge à peu près 1 Mo.
- **La signature.** La liste est signée avec la clé du Gateway. Le launcher prend la clé publique auprès du **Hub**, pas chez toi : même un serveur piraté sans la clé ne peut pas distribuer d'autres fichiers.

### Pourquoi couper selon le contenu

Couper tous les 64 Ko serait simple, mais un seul octet ajouté au début décalerait tous les morceaux. Ici, un petit calcul sur les octets choisit où couper : après un ajout, les coupures suivantes retombent aux mêmes endroits.

Le launcher découpe l'ancien fichier du joueur de la même façon pour retrouver les morceaux qu'il a déjà. Il faut donc **exactement** ces valeurs :

| Réglage | Valeur |
|---|---|
| Taille minimale, maximale | 16 Ko, 256 Ko |
| Masque | `0xffff` |
| Table | 256 nombres de xorshift32, départ `0x9e3779b9` |

### Le texte signé

Des lignes séparées par `\n`, sans retour à la ligne à la fin. `⇥` est une tabulation :

```text
pedbeq-release-v1
game=<gameId>
release=<releaseId>
channel=main
version=1.0.0
published=2026-12-28T10:00:00.000Z
notes=<sha256 des notes, en hexadécimal>
file⇥<chemin>⇥<taille>⇥<sha256>⇥<sha:taille,sha:taille… ou ->
deleted⇥<chemin>
```

L'emplacement dans les paquets n'est pas signé. Ce n'est pas un oubli : les empreintes le sont, et elles vérifient les octets d'où qu'ils viennent.

## 4. Fabriquer une version

```js
// fichier : release.mjs — node release.mjs <dossier du jeu> <version> [notes]
import crypto from "node:crypto"
import fs from "node:fs"
import path from "node:path"
import zlib from "node:zlib"
import { ecrire, liaison } from "./reglages.mjs"
import { signer } from "./cles.mjs"

const sha256 = (octets) => crypto.createHash("sha256").update(octets).digest("hex")
const MIN = 16 * 1024, MAX = 256 * 1024, GROS = 1024 * 1024, PAQUET = 8 * 1024 * 1024

const TABLE = (() => {
  let x = 0x9e3779b9
  return Uint32Array.from({ length: 256 }, () => { x ^= x << 13; x ^= x >>> 17; x ^= x << 5; return x >>> 0 })
})()

export function couper(octets) {
  const morceaux = []
  let debut = 0, h = 0
  for (let i = 0; i < octets.length; i++) {
    h = ((h << 1) + TABLE[octets[i]]) >>> 0
    const taille = i + 1 - debut
    if ((taille >= MIN && (h & 0xffff) === 0) || taille >= MAX) {
      morceaux.push(octets.subarray(debut, i + 1))
      debut = i + 1
      h = 0
    }
  }
  if (debut < octets.length) morceaux.push(octets.subarray(debut))
  return morceaux
}

export function texteSigne(r) {
  const lignes = [
    "pedbeq-release-v1", "game=" + r.game, "release=" + r.releaseId, "channel=" + r.channel,
    "version=" + r.version, "published=" + r.publishedAt, "notes=" + sha256(Buffer.from(r.notes, "utf8")),
  ]
  for (const f of r.files) {
    const morceaux = f.pieces ? f.pieces.map((p) => `${p.sha256}:${p.size}`).join(",") : "-"
    lignes.push(["file", f.path, f.size, f.sha256, morceaux].join("\t"))
  }
  for (const chemin of r.deleted) lignes.push("deleted\t" + chemin)
  return lignes.join("\n")
}

/** Range les octets dans des paquets ; un même contenu n'est écrit qu'une fois. */
function rangeur(dossier) {
  fs.mkdirSync(dossier, { recursive: true })
  const places = new Map(), paquets = []
  let contenu = [], taille = 0
  const fermer = () => {
    if (!contenu.length) return
    const octets = Buffer.concat(contenu)
    const nom = sha256(octets)
    fs.writeFileSync(path.join(dossier, nom), octets)
    paquets.push(nom)
    contenu = []; taille = 0
  }
  const ajouter = (octets) => {
    const sha = sha256(octets)
    if (!places.has(sha)) {
      places.set(sha, { bundle: paquets.length, offset: taille })
      contenu.push(octets)
      if ((taille += octets.length) >= PAQUET) fermer()
    }
    return { sha256: sha, size: octets.length, ...places.get(sha) }
  }
  return { ajouter, fermer, paquets }
}

export function fabriquer(dossier, version, notes = "") {
  const { gameId } = liaison() ?? {}
  if (!gameId) throw new Error("Relie d'abord le Gateway : node relier.mjs")
  const { ajouter, fermer, paquets } = rangeur(path.join("stockage", "paquets"))
  const files = []
  for (const e of fs.readdirSync(dossier, { recursive: true, withFileTypes: true })) {
    if (!e.isFile()) continue
    const complet = path.join(e.parentPath, e.name)
    const chemin = path.relative(dossier, complet).replaceAll("\\", "/")
    if (/[\t\r\n]/.test(chemin)) throw new Error("Nom de fichier interdit : " + chemin)
    const octets = fs.readFileSync(complet)
    files.push(octets.length < GROS
      ? { path: chemin, ...ajouter(octets) }
      : { path: chemin, size: octets.length, sha256: sha256(octets), pieces: couper(octets).map(ajouter) })
  }
  fermer()

  const release = {
    schema: 2, releaseId: "rel_" + crypto.randomBytes(8).toString("hex"), channel: "main", game: gameId, version,
    files, deleted: [], notes, publishedAt: new Date().toISOString(), number: 1, bundles: paquets,
  }
  release.signature = signer(texteSigne(release), "base64")
  fs.writeFileSync(path.join("stockage", "release.json.gz"), zlib.gzipSync(JSON.stringify(release)))
  ecrire(path.join("stockage", "release-resume.json"), {
    latest: { releaseId: release.releaseId, version, size: files.reduce((t, f) => t + f.size, 0) },
    info: { id: release.releaseId, version, publishedAt: release.publishedAt },
  })
  return release
}

if (process.argv[1]?.endsWith("release.mjs")) {
  const [dossier, version, notes] = process.argv.slice(2)
  if (!dossier || !version) throw new Error("Usage : node release.mjs <dossier du jeu> <version> [notes]")
  const r = fabriquer(dossier, version, notes)
  console.log(`Version ${version} : ${r.files.length} fichiers dans ${r.bundles.length} paquet(s).`)
}
```

Cet exemple prend **tout** le dossier et ne lit pas `.beq-ignore` : donne-lui un dossier propre. Il lit aussi chaque fichier en entier en mémoire, ce qui ne convient pas à un fichier de plusieurs gigaoctets.

Pour une vraie mise à jour, garde les paquets de la version précédente et n'ajoute que les morceaux nouveaux. Augmente `number` à chaque version et liste dans `deleted` les fichiers disparus.

## Règles sur les chemins

Un chemin est refusé s'il est absolu, contient `..`, `\` ou `:`, dépasse 400 caractères, finit par un point ou une espace, ou porte un nom réservé de Windows (`CON`, `NUL`, `COM1`…).

## Plusieurs systèmes

Un jeu natif a souvent un programme différent par système. Le launcher demande alors `releases/current?system=windows`, `mac` ou `linux`. Réponds avec la liste signée de ce système, et annonce les systèmes dans `systems` de `info` et de `releases/latest`. Un jeu web a une seule liste : laisse `systems` vide.

## Quand trop de joueurs téléchargent

Réponds `429` avec un en-tête `Retry-After`. Le launcher attend, puis reprend où il en était. Avant de redémarrer le Gateway, vérifie qu'aucun gros téléchargement n'est en cours.

---

<!-- nav -->
[← 09 · Lancer le jeu](09-lancer-le-jeu.md) · [Sommaire](../../README.fr.md#sommaire) · [11 · Faire un client web →](11-client-web.md)
