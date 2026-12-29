# 11 · Faire un client web

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../11-web-client.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Un client web est un jeu écrit en HTML, JavaScript et WebGL. Le launcher l'ouvre lui-même dans un onglet : un seul client suffit alors pour Windows, Mac et Linux.

## Pourquoi pas un simple site ?

Une page web normale ne peut pas ouvrir une connexion TCP vers un serveur Dofus, ni lire des milliers de fichiers sur le disque. Le launcher ajoute donc un **pont**, `window.pedbeqHost`, avec juste ce qu'il faut.

```mermaid
flowchart LR
  subgraph Onglet du launcher
    P[Ta page web] --> B[window.pedbeqHost]
  end
  B -- TCP --> S[Serveur de jeu]
  B -- TCP local --> Z[Zaap du launcher]
  B -- lecture --> C[content/ du jeu]
  B -- lecture et écriture --> D[Réglages du joueur]
```

Ta page n'a pas accès à Node. Elle peut joindre le serveur de jeu donné par ton Gateway et le Zaap du launcher par ce pont, rien d'autre.

## Une page complète

```html
<!-- fichier : dist/index.html -->
<!doctype html>
<html lang="fr">
<meta charset="utf-8">
<title>Mon jeu</title>
<style>html, body { margin: 0; height: 100%; background: #0b0b0f; color: #fff; font: 16px system-ui }</style>
<pre id="journal"></pre>
<script src="./jeu.js"></script>
</html>
```

```js
// fichier : dist/jeu.js
const pont = window.pedbeqHost
const journal = (texte) => { document.getElementById("journal").textContent += texte + "\n" }

function demarrer() {
  if (!pont) return journal("Ouvre ce jeu depuis Pedbeq.")
  const { "game.host": hote, "game.port": port, "account.name": compte, language } = pont.launch

  // 1. Lire un fichier du jeu, livré dans content/
  pont.loading(20)
  const brut = pont.fs.read(`app:/textes-${language}.json`) ?? pont.fs.read("app:/textes-fr.json")
  const textes = brut ? JSON.parse(new TextDecoder().decode(brut)) : { bonjour: "Bonjour" }
  journal(`${textes.bonjour} ${compte}`)

  // 2. Retenir un réglage, séparé pour chaque compte
  const reglages = "app-storage:/reglages.json"
  const visites = (pont.fs.exists(reglages) ? JSON.parse(new TextDecoder().decode(pont.fs.read(reglages))).visites : 0) + 1
  pont.fs.write(reglages, new TextEncoder().encode(JSON.stringify({ visites })))
  pont.loading(60)

  // 3. Se connecter au serveur de jeu
  const connexion = pont.tcpConnect(hote, Number(port), {
    onConnect: () => { journal("Connecté."); pont.loading(100) },
    onData: recevoir,
    onClose: () => journal("Connexion fermée."),
    onError: (message) => { journal("Erreur : " + message); pont.loading(100) },
  })
  window.addEventListener("beforeunload", () => connexion.close())
}

// Le réseau coupe où il veut : on garde le reste jusqu'à avoir un message entier.
let reste = new Uint8Array(0)
function recevoir(octets) {
  const tout = new Uint8Array(reste.length + octets.length)
  tout.set(reste)
  tout.set(octets, reste.length)
  let o = 0
  for (;;) {
    const m = lireMessage(tout, o)
    if (!m) break
    journal(`Message ${m.id}, ${m.corps.length} octets`)
    o = m.fin
  }
  reste = tout.slice(o)
}

/** Un message Dofus 2 du serveur : 2 octets (numéro sur 14 bits, taille de la longueur sur 2 bits), longueur, corps. */
function lireMessage(b, o) {
  if (b.length - o < 2) return null
  const entete = (b[o] << 8) | b[o + 1]
  const n = entete & 3
  if (b.length - o < 2 + n) return null
  let longueur = 0
  for (let i = 0; i < n; i++) longueur = longueur * 256 + b[o + 2 + i]
  const debut = o + 2 + n
  if (b.length < debut + longueur) return null
  return { id: entete >> 2, corps: b.slice(debut, debut + longueur), fin: debut + longueur }
}

demarrer()
```

Dans l'autre sens, un message du client a 4 octets de plus après l'en-tête : un compteur qui augmente à chaque envoi.

La fonction `recevoir` règle l'erreur la plus courante : croire qu'un appel à `onData` égale un message. Il peut en contenir la moitié d'un, ou trois.

## Le pont en détail

### Connexion

`tcpConnect(hote, port, { onConnect, onData, onClose, onError })` rend `{ write(octets), close() }`.

- `onData` reçoit un `Uint8Array` et `write` en attend un.
- Seuls le `gameHost` donné par ton Gateway (son nom ou ses adresses IP) et le Zaap sont permis. Toute autre adresse donne une erreur « connection refused by Pedbeq ».
- Si ton serveur de connexion envoie le joueur vers un second serveur (le monde), ce dernier doit être **sur la même machine**, avec un autre port si tu veux.

### Fichiers

| Chemin | Contenu | Droits |
|---|---|---|
| `app:/…` | Le dossier `content` de la fiche de lancement | Lecture |
| `app-storage:/…` | Un dossier par jeu et par compte | Lecture et écriture |

Fonctions de `pont.fs` : `read`, `exists`, `isDirectory`, `list`, `write(chemin, octets, ajouter?)`, `remove`, `mkdir`, `size`, `modified`. Elles sont **synchrones** : lis les gros fichiers pendant un écran de chargement, pas pendant un combat. `read` rend `null` si le fichier n'existe pas.

### Le reste

| Élément | Rôle |
|---|---|
| `launch` | Les valeurs du lancement : `game.host`, `game.port`, `language`, `account.name`, `account.id`, `ticket`, `zaap.port`, `graphics.quality`… Toujours du texte |
| `args` | Les arguments, comme pour un programme : utile à un client Dofus porté sur le web |
| `loading(pourcent?)` | L'écran de chargement du launcher, jusqu'à 100. Sans nombre : chargement sans pourcentage |
| `notify()` | Un point sur l'onglet, par exemple « à ton tour » |
| `exit(code)` | Ferme l'onglet |
| `openUrl(url)` | Ouvre une adresse dans le navigateur du joueur |
| `hash("md5" \| "sha1" \| "sha256", octets)` | Empreinte immédiate |
| `decodeImage(octets)` | `{ width, height, rgba }`, ou `null` |
| `runtime` | Système, architecture et version du navigateur |

`graphics.quality` est le choix du joueur dans le launcher : `low`, `medium`, `high`, ou vide s'il n'a pas choisi. Sers-t'en pour régler tes effets au premier lancement. Si le joueur change ensuite un réglage dans ton jeu, garde le sien tant que la valeur du launcher ne change pas.

Si tu n'appelles jamais `loading`, le jeu s'affiche dès que la page est chargée. Si tu commences à l'appeler, va jusqu'à 100, **même en cas d'erreur**, pour que le joueur voie le message.

## Se connecter au bon serveur

`pont.launch["game.host"]` vient de ton Gateway. Utilise-le toujours, et garde l'adresse de ton `config.xml` seulement pour un lancement sans Pedbeq. Si le client d'origine vérifie une signature de `config.xml`, laisse le fichier intact et remplace l'adresse au moment d'ouvrir la connexion.

Pour l'identification, deux choix, comme pour un programme ([page 09](09-lancer-le-jeu.md)) :

- envoie `launch.ticket` à ton serveur de jeu ;
- ou parle au Zaap avec `tcpConnect("127.0.0.1", Number(launch["zaap.port"]), …)`. Pour que le Zaap démarre, tes arguments de lancement doivent utiliser un connecteur `zaap.`.

## Construire avec Vite

```js
// vite.config.js
export default { base: "./", build: { outDir: "dist" } }
```

`base: "./"` est indispensable : la page est ouverte depuis un dossier du joueur, pas depuis la racine d'un site. Avec `/assets/…`, tu aurais une page noire.

La fiche de lancement :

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

## Ce que la page ne peut pas faire

- naviguer vers une autre page : recharge ton contenu dans la même ;
- ouvrir une fenêtre : un lien `https://` part dans le navigateur du joueur ;
- utiliser le micro, la caméra ou la position ;
- écrire dans `app:/`, ou sortir de ses deux dossiers.

## Travailler sans Pedbeq

Pour développer dans un navigateur, fabrique un faux pont avant de charger le jeu. Il suffit pour l'interface ; pour le réseau, utilise **Mes serveurs → Jeu local**.

```js
window.pedbeqHost ??= {
  launch: { "game.host": "127.0.0.1", "game.port": "5555", "account.name": "test", language: "fr" },
  args: [],
  loading() {}, notify() {}, exit() {}, openUrl: (u) => window.open(u),
  fs: { read: () => null, exists: () => false, write() {}, list: () => [] },
  tcpConnect: (h, p, e) => (setTimeout(() => e.onError("pas de réseau dans le navigateur")), { write() {}, close() {} }),
}
```

La suite : [convertir le contenu du jeu](12-convertir-le-contenu.md) dans des formats qu'une page web sait lire.

---

<!-- nav -->
[← 10 · Publier une version](10-releases.md) · [Sommaire](../../README.fr.md#sommaire) · [12 · Convertir son contenu →](12-convertir-le-contenu.md)
