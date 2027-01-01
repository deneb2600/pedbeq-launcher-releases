# 04 · Le petit Gateway d'exemple

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../04-build-your-gateway.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Un Gateway est un serveur web qui répond en JSON. Celui-ci tient en quelques petits fichiers, sans paquet à installer. Il sert à comprendre et à tester ; [ce qui lui manque](#ce-qui-manque-pour-la-production) est listé en bas.

## Les fichiers

Crée un dossier, puis copie chaque bloc dans le fichier indiqué sur sa première ligne.

| Fichier | Rôle | Page |
|---|---|---|
| `reglages.mjs` | Adresses et stockage | ici |
| `serveur.mjs` | Les routes HTTP | ici |
| `cles.mjs`, `relier.mjs`, `lien.mjs` | L'identité et la connexion au Hub | [05](05-relier-au-hub.md) |
| `sessions.mjs` | Tickets et sessions | [06](06-joueurs-et-sessions.md) |
| `contenu.mjs` | La fiche et les textes | [07](07-contenu.md) |
| `jeu.mjs` | Le pont vers ton serveur de jeu | [08](08-comptes.md) |
| `double-auth.mjs` | La double authentification des comptes de jeu | [08](08-comptes.md#la-double-authentification) |
| `bans.mjs`, `bannir.mjs` | Bannir un joueur | [08](08-comptes.md#bannir-un-joueur) |
| `lancement.mjs`, `interne.mjs` | Lancement, Zaap et échange du jeton | [09](09-lancer-le-jeu.md) |
| `release.mjs` | Fabriquer une version | [10](10-releases.md) |
| `discord.mjs` | Facultatif : partager les actualités sur Discord | [07](07-contenu.md#partager-sur-discord) |
| `lots.mjs` | Facultatif : la roue, le grattage, le jackpot et le grand tirage | [Jeux & lots](jeux-et-lots.md) |
| `sauvegarde.sh` | Les sauvegardes automatiques | [17](17-securite.md#sauvegardes) |

## Les réglages

```js
// fichier : reglages.mjs
import fs from "node:fs"

export const HUB = process.env.PEDBEQ_HUB ?? "https://hub.pedbeq.com"
export const ADRESSE = process.env.GATEWAY_ADRESSE ?? "https://gateway.monjeu.example"
export const PORT = Number(process.env.GATEWAY_PORT ?? 8080)
export const VERSION = "1.0.0"

export const JEU = { hote: "jeu.monjeu.example", port: 5555, versionClient: "2.68", maxClients: 8 }

/** Lit un fichier JSON, ou rend la valeur par défaut s'il n'existe pas encore. */
export function lire(fichier, defaut) {
  try { return JSON.parse(fs.readFileSync(fichier, "utf8")) } catch (e) { if (e.code === "ENOENT") return defaut; throw e }
}

/** Écrit à côté puis renomme : une coupure ne laisse jamais un fichier à moitié écrit. */
export function ecrire(fichier, valeur) {
  fs.writeFileSync(fichier + ".tmp", JSON.stringify(valeur, null, 2), { mode: 0o600 })
  fs.renameSync(fichier + ".tmp", fichier)
}

/** Ce que la liaison a donné : { gatewayId, gameId, hubPublicKey, status }, ou null avant elle. */
export const liaison = () => lire("liaison.json", null)
```

## Les routes

```js
// fichier : serveur.mjs
import fs from "node:fs"
import http from "node:http"
import path from "node:path"
import { ADRESSE, JEU, PORT, VERSION, liaison } from "./reglages.mjs"
import { ouvrirSession, sessionDe } from "./sessions.mjs"
import * as contenu from "./contenu.mjs"
import * as jeu from "./jeu.mjs"
import * as lancement from "./lancement.mjs"
import { raisonDuBan } from "./bans.mjs"
import { demarrerLien } from "./lien.mjs"
import "./interne.mjs"

class Refus extends Error {
  constructor(statut, code, message = code) { super(message); this.statut = statut; this.code = code }
}
const PREFIXE = "/gateway/v1/"

async function corps(req) {
  const morceaux = []
  let taille = 0
  for await (const m of req) {
    if ((taille += m.length) > 64 * 1024) throw new Refus(413, "bad-request", "body-too-large")
    morceaux.push(m)
  }
  try { return JSON.parse(Buffer.concat(morceaux).toString("utf8") || "{}") } catch { throw new Refus(400, "bad-request", "body") }
}

function joueur(req) {
  const s = sessionDe(req.headers.authorization)
  if (!s) throw new Refus(401, "unauthorized", "session")
  return s
}

/** Pareil, sauf si tu as banni ce joueur : pour créer, relier et jouer. */
function autorise(req) {
  const s = joueur(req)
  const raison = raisonDuBan(s.pedbeqId)
  if (raison !== null) throw new Refus(403, "banned-by-creator", raison)
  return s
}

/** Un résultat { erreur } devient une réponse d'erreur, le reste passe. */
function verifie(r) {
  if (r?.erreur) throw new Refus(r.statut ?? 400, r.code ?? "bad-request", r.erreur)
  return r
}

function info() {
  const l = liaison()
  return {
    gameId: l?.gameId ?? null, status: l?.status ?? null,
    card: contenu.fiche, assets: contenu.images(),
    online: jeu.enLigne(), maintenance: false, playersOnline: jeu.joueursEnLigne(),
    clientVersion: JEU.versionClient, release: contenu.release(), systems: [],
    protocol: 1, gatewayVersion: VERSION,
  }
}

/** Envoie un fichier, en entier ou seulement les octets demandés (Range). */
function fichier(req, res, chemin, type) {
  if (!fs.existsSync(chemin)) throw new Refus(404, "not-found")
  const total = fs.statSync(chemin).size
  const m = /^bytes=(\d+)-(\d*)$/.exec(req.headers.range ?? "")
  const debut = m ? Number(m[1]) : 0
  const fin = m && m[2] ? Math.min(Number(m[2]), total - 1) : total - 1
  if (m && debut > fin) return res.writeHead(416, { "content-range": `bytes */${total}` }).end()
  res.writeHead(m ? 206 : 200, {
    "content-type": type, "content-length": fin - debut + 1, "accept-ranges": "bytes",
    ...(m && { "content-range": `bytes ${debut}-${fin}/${total}` }),
  })
  fs.createReadStream(chemin, { start: debut, end: fin }).pipe(res)
}

async function repondre(req, res) {
  const url = new URL(req.url, "http://gateway")
  if (!url.pathname.startsWith(PREFIXE)) throw new Refus(404, "not-found", "route")
  const route = req.method + " " + url.pathname.slice(PREFIXE.length)
  const json = (valeur, statut = 200) =>
    res.writeHead(statut, { "content-type": "application/json; charset=utf-8" }).end(JSON.stringify(valeur))
  let m

  // Public
  if (route === "GET health") return json({ ok: true, version: VERSION, protocol: 1 })
  if (route === "GET info") return json(info())
  if (route === "GET news") return json(contenu.actualites(url.searchParams))
  if (route === "GET patch-notes") return json(contenu.notes)
  if (route === "GET help") return json(contenu.aide)
  if (route === "GET spaces") return json(contenu.espaces)
  if (route === "GET docs") return json(contenu.menuDocs(url.searchParams.get("space")))
  if ((m = /^GET docs\/([a-z0-9-]+)$/.exec(route))) return json(verifie(contenu.pageDoc(m[1])))
  if ((m = /^GET assets\/([0-9a-f]{64})$/.exec(route))) return fichier(req, res, path.join("stockage", "images", m[1]), "image/webp")

  // Versions du jeu
  if (route === "GET releases/latest") return json(verifie(contenu.derniereRelease()))
  if (route === "GET releases/current") {
    const liste = path.join("stockage", "release.json.gz")
    if (!fs.existsSync(liste)) throw new Refus(404, "not-found", "no-release")
    return res.writeHead(200, { "content-type": "application/json", "content-encoding": "gzip" }).end(fs.readFileSync(liste))
  }
  if ((m = /^GET bundles\/([0-9a-f]{64})$/.exec(route))) return fichier(req, res, path.join("stockage", "paquets", m[1]), "application/octet-stream")

  // Joueurs
  if (route === "POST session") return json(verifie(ouvrirSession((await corps(req)).ticket)))
  if (route === "GET accounts") return json(jeu.comptesDe(joueur(req).pedbeqId))
  if (route === "POST accounts/create") { const s = autorise(req); return json(verifie(jeu.creer(s.pedbeqId, await corps(req))), 201) }
  if (route === "POST accounts/link") { const s = autorise(req); return json(verifie(jeu.relier(s.pedbeqId, await corps(req)))) }
  if (route === "POST accounts/password") { const s = joueur(req); return json(verifie(jeu.changerMotDePasse(s.pedbeqId, await corps(req)))) }
  if (route === "POST accounts/delete") { const s = joueur(req); return json(verifie(jeu.supprimer(s.pedbeqId, await corps(req)))) }
  if ((m = /^GET accounts\/(\d+)\/characters$/.exec(route))) return json(verifie(jeu.personnages(joueur(req).pedbeqId, Number(m[1]))))
  if ((m = /^GET accounts\/(\d+)\/totp$/.exec(route))) return json(verifie(jeu.etatDoubleAuth(joueur(req).pedbeqId, Number(m[1]))))
  if ((m = /^POST accounts\/totp\/(begin|enable|disable)$/.exec(route))) { const s = joueur(req); return json(verifie(jeu.doubleAuth(s.pedbeqId, m[1], await corps(req)))) }
  if (route === "POST launch") { const s = autorise(req); return json(verifie(lancement.lancer(s.pedbeqId, await corps(req)))) }
  if (route === "POST launch/end") { const s = joueur(req); return json(lancement.terminer(s.pedbeqId, await corps(req))) }
  if ((m = /^POST zaap\/(\w+)$/.exec(route))) { const s = joueur(req); return json(verifie(lancement.zaap(s.pedbeqId, m[1], (await corps(req)).arguments ?? []))) }

  throw new Refus(404, "not-found", "route")
}

http.createServer((req, res) => {
  repondre(req, res).catch((e) => {
    if (!(e instanceof Refus)) console.error(e)
    if (res.headersSent) return res.destroy()
    const { statut, code, message } = e instanceof Refus ? e : { statut: 500, code: "internal", message: "internal" }
    res.writeHead(statut, { "content-type": "application/json" }).end(JSON.stringify({ error: code, message }))
  })
}).listen(PORT, "127.0.0.1", () => console.log(`Gateway prêt : http://127.0.0.1:${PORT}${PREFIXE}info (public : ${ADRESSE})`))

demarrerLien()
```

## Essayer

Quand tous les fichiers sont copiés :

```sh
node serveur.mjs
```

Ouvre `http://127.0.0.1:8080/gateway/v1/info`. `gameId` vaut `null` : c'est normal, le Gateway n'est pas encore relié.

## Les deux réponses les plus importantes

**`GET info`** est la première demande du launcher. S'il reçoit un autre `gameId` que celui attendu, il s'arrête : aucun ticket n'est envoyé au mauvais serveur.

**`GET releases/current`** donne la liste signée des fichiers du jeu. Sans elle, le bouton d'installation ne peut rien faire.

## Ce qui manque pour la production

- une vraie base de données à la place des fichiers JSON et de la mémoire ;
- une limite du nombre d'essais par adresse IP et par compte ([page 17](17-securite.md)) ;
- une page d'administration : ici, un bannissement se tape en ligne de commande ;
- la boutique et les votes, si tu les veux ;
- des [sauvegardes automatiques](17-securite.md#sauvegardes), surtout de `gateway-key.pem` et `liaison.json`.

---

<!-- nav -->
[← 03 · Mettre son Gateway en ligne](03-heberger.md) · [Sommaire](../../README.fr.md#sommaire) · [05 · Relier le Gateway à Pedbeq →](05-relier-au-hub.md)
