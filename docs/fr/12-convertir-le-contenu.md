# 12 · Convertir son contenu

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../12-converting-content.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Un navigateur ne lit plus Flash. Pour faire un [client web](11-client-web.md), les archives et les images du client d'origine doivent passer dans des formats actuels. La conversion se fait **une fois, sur ton PC** ; les joueurs reçoivent seulement le résultat.

> Convertis uniquement du contenu dont tu as les droits. Tu es responsable de ce que ton Gateway distribue. Cette page explique une méthode ; elle ne fournit aucun fichier de jeu.

## Le plan

| Format d'origine | Ce que c'est | Résultat | Difficulté |
|---|---|---|---|
| `.d2p` | Archive de fichiers | Dossiers normaux | Facile |
| `.png`, `.jpg`, `.mp3` | Images et sons | Gardés tels quels | — |
| `.d2o`, `.d2i`, `.dlm`, `.ele` | Données, textes, cartes, décors | Gardés, lus par ton client | Moyenne |
| `.swf` d'une image | Icône, élément d'interface | `.svg` ou `.png` | Moyenne |
| `.swf` avec plusieurs symboles | Bibliothèque d'interface | Un dossier de `.svg` et une fiche JSON | Moyenne |
| `.swl` de police | Police dans un SWF | `.ttf` | Moyenne |
| `.swl` de personnage | Animation vectorielle | Un format à toi, en JSON compressé | **Difficile** |
| `.flv` | Vidéo | `.mp4` | Facile |

Outils utiles : [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler) (demande Java) pour les SWF, et [ffmpeg](https://ffmpeg.org) pour les vidéos.

## 1. Déballer les D2P

Un D2P est une archive : les fichiers bout à bout, un index, puis 24 octets de fin qui disent où est l'index. Les nombres sont en gros-boutiste (big-endian).

```text
[02 01] [données…] [propriétés et index, dans un ordre variable] [fin : 6 entiers de 4 octets]
fin = début des données, taille des données, début de l'index, nombre d'entrées,
      début des propriétés, nombre de propriétés
entrée = nom (2 octets de longueur + UTF-8), position (4 octets), longueur (4 octets)
```

Le piège : la position d'une entrée se compte **depuis le début des données**, pas depuis le début du fichier.

```js
// fichier : deballer-d2p.mjs — node deballer-d2p.mjs archive.d2p dossier-de-sortie
import fs from "node:fs"
import path from "node:path"

export function* lireD2p(fichier) {
  const b = fs.readFileSync(fichier)
  if (b[0] !== 2 || b[1] !== 1) throw new Error("Ce n'est pas un D2P : " + fichier)
  const debutDonnees = b.readUInt32BE(b.length - 24)
  let o = b.readUInt32BE(b.length - 16)
  const nombre = b.readUInt32BE(b.length - 12)
  for (let i = 0; i < nombre; i++) {
    const l = b.readUInt16BE(o)
    const nom = b.toString("utf8", o + 2, o + 2 + l)
    o += 2 + l
    const position = debutDonnees + b.readUInt32BE(o)
    const longueur = b.readUInt32BE(o + 4)
    o += 8
    yield { nom, octets: b.subarray(position, position + longueur) }
  }
}

if (process.argv[1]?.endsWith("deballer-d2p.mjs")) {
  const [archive, sortie] = process.argv.slice(2)
  const racine = path.resolve(sortie)
  let nombre = 0
  for (const { nom, octets } of lireD2p(archive)) {
    const cible = path.resolve(racine, nom)
    // Un nom comme « ../../fichier » ne doit jamais sortir du dossier choisi.
    if (!cible.startsWith(racine + path.sep)) throw new Error("Chemin refusé : " + nom)
    fs.mkdirSync(path.dirname(cible), { recursive: true })
    fs.writeFileSync(cible, octets)
    nombre++
  }
  console.log(`${nombre} fichiers dans ${racine}`)
}
```

Une série `bitmap0.d2p`, `bitmap0_1.d2p`… forme une seule grande archive : déballe-les toutes dans le même dossier. Dans les propriétés, la clé `link` donne le nom de la suivante.

## 2. Ouvrir un SWL

Un SWL est un SWF avec un petit en-tête devant :

```text
4C | version (1 octet) | images par seconde (4 octets) | nombre de classes (4 octets)
   | noms des classes (2 octets de longueur + UTF-8 chacun) | un SWF complet
```

```js
// fichier : swl.mjs
import zlib from "node:zlib"

/** Le SWF, décompressé, caché dans un SWF ou un SWL. */
export function ouvrirSwl(b) {
  const classes = []
  let o = 0
  if (b[0] === 0x4c) {
    const nombre = b.readInt32BE(6)
    o = 10
    for (let i = 0; i < nombre; i++) {
      const l = b.readUInt16BE(o)
      classes.push(b.toString("utf8", o + 2, o + 2 + l))
      o += 2 + l
    }
  }
  const swf = b.subarray(o)
  const signature = swf.toString("latin1", 0, 3)
  if (signature === "FWS") return { classes, swf }
  if (signature === "CWS") // compressé après les 8 premiers octets
    return { classes, swf: Buffer.concat([Buffer.from("FWS"), swf.subarray(3, 8), zlib.inflateSync(swf.subarray(8))]) }
  throw new Error("Format non pris en charge : " + signature)
}
```

Écris `swf` dans un fichier `.swf` : JPEXS et les autres outils savent alors le lire.

## 3. Images et interface

Avec JPEXS en ligne de commande :

```sh
java -jar ffdec.jar -format frame:svg -export frame sortie/ icone.swf
java -jar ffdec.jar -format sprite:svg,shape:svg -export sprite,shape sortie/ theme.swf
```

Le dessin ne suffit pas. Note aussi, dans un petit JSON à côté, ce que Flash savait :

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

| Donnée | Pourquoi la garder |
|---|---|
| `x`, `y` | Le point d'origine de Flash n'est pas toujours le coin de l'image. Sans lui, tout est décalé |
| `labels` | Les états d'un bouton : normal, survolé, appuyé, désactivé |
| `scale9` | Les bords qui ne doivent pas s'étirer quand un cadre grandit |

Compare quelques résultats avec le jeu d'origine. Les ombres, lueurs et masques sont ce qui se perd le plus souvent.

## 4. Polices

```sh
java -jar ffdec.jar -format font:ttf -export font sortie/ police.swf
```

Si un navigateur refuse la police alors que Windows l'accepte, sa table `cmap` (caractère → dessin) est souvent mal triée. Ouvre-la et enregistre-la de nouveau avec un éditeur comme FontForge, qui la reconstruit.

## 5. Vidéos

```sh
ffmpeg -i intro.flv -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 160k -movflags +faststart intro.mp4
```

`yuv420p` et `+faststart` ne sont pas un détail : sans eux, certaines vidéos restent noires ou attendent la fin du chargement.

## 6. Personnages animés

C'est la partie la plus longue. Exporter chaque image de chaque animation donnerait des millions de fichiers. Garde plutôt la structure de Flash :

1. ouvre le SWL et lis les blocs (« tags ») du SWF ;
2. convertis chaque **forme** une fois, en tracés SVG (`M`, `L`, `Q`) ;
3. pour chaque animation, garde la **liste des changements** image par image : quel dessin, à quelle profondeur, avec quelle position ;
4. compresse le tout, et rejoue la liste dans un `canvas` ou en WebGL.

```json
{
  "frameRate": 25,
  "formes": { "12": { "boite": [0, 0, 640, 900], "traces": [["#8a5a2b", "M0 0L640 0Q700 450 0 900"]] } },
  "animations": {
    "AnimMarche_1": [
      [{ "profondeur": 1, "forme": 12, "matrice": [1, 0, 0, 1, 0, 0] }],
      [{ "profondeur": 1, "matrice": [1, 0, 0, 1, 2, -1] }]
    ]
  }
}
```

Trois pièges :

- Flash compte en **twips** : 20 twips font 1 pixel.
- Un remplissage Flash est décrit par des bords épars, avec une couleur à gauche et une à droite. Il faut les relier bout à bout pour refaire un contour fermé.
- Certaines formes se déforment entre deux dessins (« morph ») : garde le dessin de début et celui de fin.

Commence par **un seul** personnage immobile, puis sa marche. Ne convertis le reste qu'une fois ces deux-là justes.

## 7. Ranger le résultat

Garde le chemin d'origine du jeu, pour que ton client retrouve chaque fichier sans table compliquée :

```text
mon-jeu/
├─ pedbeq-launch.json
├─ dist/                  le client web construit
└─ content/
   ├─ manifest.json
   ├─ data/common/*.d2o
   ├─ data/i18n/*.d2i
   ├─ gfx/items/bitmap/1001.png
   ├─ maps/0/12345.dlm
   ├─ fonts/
   └─ audio/
```

`manifest.json` répond à trois questions :

```json
{
  "paks": { "content/gfx/items/bitmap0.d2p": "gfx/items/bitmap/" },
  "converted": { "gfx/intro.flv": "gfx/intro.mp4", "ui/icone.swf": "ui/icone.svg" },
  "aliases": { "gfx/items/bitmap/1002.png": "gfx/items/bitmap/1001.png" }
}
```

| Clé | Question |
|---|---|
| `paks` | Où est passé le contenu de cette archive ? |
| `converted` | Quel fichier remplace celui-ci ? |
| `aliases` | Quel fichier identique lire à la place ? Beaucoup de jeux ont des doublons |

Le chemin demandé se résout alors ainsi :

```js
const resoudre = (m, chemin) => {
  const converti = m.converted[chemin] ?? chemin
  return m.aliases[converti] ?? converti
}
```

Le launcher n'impose pas ce manifeste : c'est ton client qui le lit. Lui a seulement besoin de `pedbeq-launch.json`.

## 8. Avant de publier

- Ne publie que `dist/` et `content/` : les outils, les sources et les fichiers temporaires restent chez toi (`files` dans la [fiche de lancement](10-releases.md#1-préparer-le-dossier)).
- Linux distingue les majuscules : `Icone.png` et `icone.png` y sont deux fichiers.
- Refais une conversion complète dans un dossier vide de temps en temps, pour être sûr qu'elle marche sans restes.

---

<!-- nav -->
[← 11 · Faire un client web](11-client-web.md) · [Sommaire](../../README.fr.md#sommaire) · [13 · La boutique →](13-boutique.md)
