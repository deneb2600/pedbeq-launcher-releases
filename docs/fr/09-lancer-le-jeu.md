# 09 · Lancer le jeu

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../09-launching-the-game.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Quand le joueur clique sur **Jouer**, le launcher envoie `POST launch` avec le compte choisi. Ta réponse dit où se connecter et avec quels arguments démarrer.

## Deux façons de connecter le joueur

| | `{ticket}` | Zaap |
|---|---|---|
| Pour qui | Ton propre client | Un client Dofus 2 qui parle déjà au Zaap |
| Comment | Le jeton arrive dans les arguments | Le client demande le jeton à un service local du launcher |
| À faire dans le client | Lire un argument | Rien |

Dans les deux cas, le client envoie à ton serveur de jeu un **jeton à usage unique**, jamais le mot de passe.

<img src="../../images/gateway-settings-game.webp" alt="Le type de jeu et l'adresse de connexion dans le manager" width="900">

## Les arguments

Écris-les une fois par système. Les mots entre accolades sont remplacés par le launcher :

| Connecteur | Valeur |
|---|---|
| `{game.host}`, `{game.port}` | Adresse et port du serveur de jeu |
| `{language}` | La langue d'ouverture : celle du joueur si ton jeu l'a ([comment elle est choisie](10-releases.md#les-langues-du-jeu)) |
| `{account.name}`, `{account.id}` | Compte de jeu |
| `{ticket}` | Jeton de connexion à usage unique (10 minutes) |
| `{folder}` | Dossier d'installation |
| `{zaap.port}`, `{zaap.instanceId}`, `{zaap.hash}` | Pour le Zaap |

Pour un client à toi :

```text
--host={game.host} --port={game.port} --user={account.name} --ticket={ticket}
```

Pour un client Dofus 2 avec Zaap (la valeur par défaut) :

```text
--port={zaap.port} --gameName=dofus --gameRelease=main --instanceId={zaap.instanceId} --hash={zaap.hash} --canLogin=true
```

À savoir :

- La ligne est découpée **avant** le remplacement : une valeur avec des espaces reste un seul argument.
- Les guillemets gardent les espaces : `--titre="Mon jeu"`. Pour un vrai guillemet, écris `\"`.
- Il n'y a pas de shell : `&&`, `|` et `%VAR%` ne veulent rien dire.
- Un connecteur inconnu annule le lancement.
- Le Zaap ne démarre que si la ligne utilise un connecteur `zaap.`.

<img src="../../images/gateway-launch.webp" alt="Les arguments de lancement par système dans le manager" width="900">

## Le code

```js
// fichier : lancement.mjs
import crypto from "node:crypto"
import { ADRESSE, JEU } from "./reglages.mjs"
import { PAS_A_TOI, possede } from "./jeu.mjs"

const ARGUMENTS = "--host={game.host} --port={game.port} --user={account.name} --ticket={ticket}"
const parties = new Map() // accountId → la partie lancée
const jetons = new Map() // jeton → { accountId, login, fin }
const maintenant = () => Math.floor(Date.now() / 1000)
let instance = crypto.randomInt(1000, 100_000)

function nouveauJeton(partie, secondes) {
  for (const [j, v] of jetons) if (v.fin < maintenant()) jetons.delete(j)
  const jeton = crypto.randomBytes(24).toString("hex")
  jetons.set(jeton, { accountId: partie.accountId, login: partie.login, fin: maintenant() + secondes })
  return jeton
}

export function lancer(pedbeqId, { accountId, language }) {
  const compte = possede(pedbeqId, accountId)
  if (!compte) return PAS_A_TOI
  const enCours = [...parties.values()].filter((p) => p.pedbeqId === pedbeqId && p.accountId !== accountId).length
  if (enCours >= JEU.maxClients) return { erreur: "too-many-clients" }

  const partie = {
    pedbeqId, accountId, login: compte.login, language: language ?? "fr",
    instanceId: ++instance, hash: crypto.randomUUID(), session: null, le: maintenant(),
  }
  parties.set(accountId, partie)
  return {
    instanceId: partie.instanceId, hash: partie.hash, role: compte.role, language: partie.language,
    gameHost: JEU.hote, gamePort: JEU.port, chatPort: 0, publicAddress: ADRESSE,
    gameName: "dofus", release: "main", accountName: compte.login,
    arguments: { windows: ARGUMENTS, mac: ARGUMENTS, linux: ARGUMENTS },
    ticket: nouveauJeton(partie, 600),
  }
}

export function terminer(pedbeqId, { accountId }) {
  if (parties.get(accountId)?.pedbeqId === pedbeqId) parties.delete(accountId)
  return { ok: true }
}

/** Pour le serveur de jeu : le compte de ce jeton, ou null. Un jeton ne sert qu'une fois. */
export function echangerJeton(login, jeton) {
  const j = jetons.get(jeton)
  jetons.delete(jeton)
  const bon = j && j.fin >= maintenant() && j.login.toLowerCase() === String(login ?? "").toLowerCase()
  return bon ? j.accountId : null
}

/** Un appel du client au Zaap, transmis par le launcher. La réponse est toujours du texte. */
export function zaap(pedbeqId, methode, a) {
  const miennes = [...parties.values()].filter((p) => p.pedbeqId === pedbeqId)
  if (methode === "connect") { // gameName, release, instanceId, hash
    const p = miennes.find((x) => x.instanceId === Number(a[2]) && x.hash === a[3])
    if (!p || (!p.session && maintenant() - p.le > 600)) return { erreur: "unknown-instance" }
    p.session ??= crypto.randomBytes(16).toString("hex")
    return { result: p.session }
  }
  const p = miennes.find((x) => x.session && x.session === a[0])
  if (!p) return { erreur: "unknown-session" }
  if (methode === "userInfo_get") return { result: JSON.stringify({ login: p.login }) }
  if (methode === "auth_getGameToken") return { result: nouveauJeton(p, 120) }
  if (methode === "updater_isUpdateAvailable") return { result: "false" }
  if (methode === "settings_get") {
    const valeurs = { autoConnectType: "2", language: p.language, connectionPort: String(JEU.port) }
    return { result: JSON.stringify([valeurs[a[1]] ?? null]) }
  }
  return { erreur: "unknown-method" }
}
```

## Du côté du serveur de jeu

Ton serveur reçoit un nom de compte et un jeton. Il demande au Gateway si le jeton est bon, par une petite porte interne qui n'écoute que sur la machine :

```js
// fichier : interne.mjs
import crypto from "node:crypto"
import http from "node:http"
import { echangerJeton } from "./lancement.mjs"

const SECRET = process.env.SECRET_INTERNE
const PORT = Number(process.env.PORT_INTERNE ?? 8081)
const empreinte = (t) => crypto.createHash("sha256").update(String(t ?? "")).digest()

// POST /jeton { "login": "…", "jeton": "…" } → { "accountId": 12 } ou { "accountId": null }
if (SECRET) http.createServer(async (req, res) => {
  const bon = crypto.timingSafeEqual(empreinte(req.headers["x-secret"]), empreinte(SECRET))
  if (!bon || req.method !== "POST" || req.url !== "/jeton") return res.writeHead(404).end()
  let texte = ""
  for await (const m of req) if ((texte += m).length > 4096) return res.destroy()
  try {
    const { login, jeton } = JSON.parse(texte)
    res.writeHead(200, { "content-type": "application/json" }).end(JSON.stringify({ accountId: echangerJeton(login, jeton) }))
  } catch { res.writeHead(400).end() }
}).listen(PORT, "127.0.0.1")
```

`SECRET_INTERNE` est un long texte aléatoire connu de ces deux programmes seulement. Sans lui, la porte reste fermée.

## Comment marche le Zaap du launcher

Le launcher ouvre un service sur `127.0.0.1`, à partir du port 26200. Il parle Thrift binaire, comme celui que les clients Dofus 2 attendent, et transmet chaque appel à ton Gateway par `POST zaap/{méthode}`.

```mermaid
sequenceDiagram
  participant C as Client du jeu
  participant Z as Zaap du launcher
  participant G as Ton Gateway
  participant S as Serveur de jeu
  C->>Z: connect(gameName, release, instanceId, hash)
  Z->>G: POST zaap/connect
  G-->>C: session
  C->>Z: userInfo_get, settings_get
  C->>Z: auth_getGameToken
  G-->>C: jeton valable 2 minutes
  C->>S: nom de compte + jeton
  S->>G: ce jeton est-il bon ?
  G-->>S: accountId
```

Deux réponses surprennent souvent :

- `settings_get` rend un **tableau JSON écrit en texte** : `["fr"]`, pas `"fr"` ;
- `userInfo_get` rend un **objet JSON écrit en texte** : `{"login":"kerubim"}`.

## La fin d'une partie

Quand le jeu se ferme, le launcher envoie `POST launch/end`. Un PC éteint d'un coup ne l'envoie pas : relancer le même compte remplace donc l'ancienne partie, comme dans l'exemple.

---

<!-- nav -->
[← 08 · Les comptes de jeu](08-comptes.md) · [Sommaire](../../README.fr.md#sommaire) · [10 · Publier une version →](10-releases.md)
