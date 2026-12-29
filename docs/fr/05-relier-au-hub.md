# 05 · Relier le Gateway à Pedbeq

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../05-link-to-pedbeq.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

La liaison se fait une seule fois. Elle donne au Gateway son identité et crée ton jeu en **brouillon** : toi seul le vois dans « Mes serveurs ».

```mermaid
sequenceDiagram
  participant T as Toi
  participant G as Ton Gateway
  participant H as Hub
  T->>G: compte Pedbeq (e-mail, mot de passe, code 2FA)
  G->>H: connexion, puis demande d'un code de liaison
  H-->>G: code (10 minutes, une seule utilisation)
  G->>G: crée sa clé privée, qui ne sort jamais
  G->>H: code + clé publique + adresse publique
  H-->>G: gatewayId, gameId, clé publique du Hub
  G->>H: ferme la session Pedbeq
```

## La clé du Gateway

Cette clé prouve que c'est bien ton serveur, et signe les versions de ton jeu. Type : ECDSA P-256.

> **Le piège classique.** Pedbeq attend la signature au format brut `r‖s` (64 octets, dit IEEE P1363). Par défaut, Node, OpenSSL et Java produisent du DER, et la signature est refusée. En Node, l'option est `dsaEncoding: "ieee-p1363"`. En C#, `ECDsa.SignData` donne déjà le bon format.

```js
// fichier : cles.mjs
import crypto from "node:crypto"
import fs from "node:fs"

const FICHIER = "gateway-key.pem"

function clePrivee() {
  if (!fs.existsSync(FICHIER)) {
    const { privateKey } = crypto.generateKeyPairSync("ec", { namedCurve: "P-256" })
    fs.writeFileSync(FICHIER, privateKey.export({ type: "pkcs8", format: "pem" }), { mode: 0o600 })
  }
  return crypto.createPrivateKey(fs.readFileSync(FICHIER))
}

/** La moitié publique, au format attendu par le Hub : SPKI en base64. */
export const clePublique = () => crypto.createPublicKey(clePrivee()).export({ type: "spki", format: "der" }).toString("base64")

/** Signe un texte. encodage : "base64url" pour le Hub, "base64" pour une release. */
export const signer = (texte, encodage) =>
  crypto.sign("sha256", Buffer.from(texte, "utf8"), { key: clePrivee(), dsaEncoding: "ieee-p1363" }).toString(encodage)
```

Sauvegarde `gateway-key.pem` dans un endroit sûr et ne le mets jamais sur GitHub.

## Le programme de liaison

```js
// fichier : relier.mjs
import readline from "node:readline/promises"
import { ADRESSE, HUB, VERSION, ecrire } from "./reglages.mjs"
import { clePublique } from "./cles.mjs"

async function hub(route, corps, jeton) {
  const r = await fetch(`${HUB}/hub/v1/${route}`, {
    method: "POST",
    headers: { "content-type": "application/json", ...(jeton && { authorization: `Bearer ${jeton}` }) },
    body: JSON.stringify(corps),
  })
  const reponse = await r.json().catch(() => ({}))
  if (!r.ok) throw new Error(reponse.message || reponse.error || `HTTP ${r.status}`)
  return reponse
}

const clavier = readline.createInterface({ input: process.stdin, output: process.stdout })
const lignes = clavier[Symbol.asyncIterator]()
const demander = async (question) => { process.stdout.write(question); return (await lignes.next()).value?.trim() ?? "" }

const email = await demander("E-mail Pedbeq : ")
const motDePasse = await demander("Mot de passe (visible à l'écran) : ")

let session
try {
  session = await hub("accounts/login", { email, password: motDePasse, device: "Mon Gateway" })
} catch (e) {
  // Double authentification : l'erreur contient un ticket, à renvoyer avec le code.
  if (!e.message.startsWith("totp-required:")) throw e
  const code = await demander("Code de double authentification : ")
  session = await hub("accounts/totp", { ticket: e.message.slice("totp-required:".length), code })
}

try {
  const { code } = await hub("pairing/codes", {}, session.accessToken)
  const identite = await hub("pairing/claim", {
    code, gatewayPublicKey: clePublique(), gatewayVersion: VERSION, publicAddress: ADRESSE,
  })
  ecrire("liaison.json", { ...identite, status: "draft" })
  console.log(`\nRelié. Identifiant du jeu : ${identite.gameId}`)
} finally {
  await hub("accounts/logout", {}, session.accessToken)
  clavier.close()
}
```

```sh
node relier.mjs
```

Le mot de passe sert une fois et n'est écrit nulle part. Un compte créé avec Google ou Discord a besoin d'un mot de passe Pedbeq pour utiliser ce petit programme.

| Erreur | Cause |
|---|---|
| `invalid-code` | Code expiré, déjà utilisé ou mal recopié |
| `invalid-public-key` | La clé n'est pas en SPKI base64 |
| `too-many-codes`, `too-many-attempts` | Trop d'essais : attends un peu |
| `too-many-games` | Ton compte a atteint son nombre de jeux |

**Relier de nouveau**, à la même adresse publique et avec le même compte, reprend le même jeu : la page et les joueurs restent, et l'ancien Gateway est débranché.

Dans le manager de Pedbeq, la même opération se fait avec le bouton **Se connecter à Pedbeq** :

<img src="../../images/gateway-not-linked.webp" alt="La vue d'ensemble d'un Gateway pas encore relié" width="900">

<img src="../../images/gateway-connect.webp" alt="La fenêtre Se connecter à Pedbeq du manager" width="900">

## La connexion permanente

Après la liaison, le Gateway garde un WebSocket ouvert vers `wss://hub.pedbeq.com/hub/v1/gateway-link`. C'est ce qui affiche ton jeu « en ligne ». Chaque message a la forme `{ "type": "…", "data": { … } }`, 64 Ko au plus.

1. Dans les 10 secondes, envoie `hello`, signé. Le texte signé est `gatewayId|timestamp|nonce`.
2. Attends `welcome`.
3. Envoie `profile` (la fiche du jeu), puis `heartbeat` toutes les 30 secondes.

```js
// fichier : lien.mjs
import crypto from "node:crypto"
import { ADRESSE, HUB, JEU, VERSION, ecrire, liaison } from "./reglages.mjs"
import { signer } from "./cles.mjs"
import { fiche } from "./contenu.mjs"
import * as jeu from "./jeu.mjs"

let socket = null
let attente = 2000

export function envoyer(type, data) {
  if (socket?.readyState === WebSocket.OPEN) socket.send(JSON.stringify({ type, data }))
}

export function demarrerLien() {
  const l = liaison()
  if (!l) return console.log("Pas encore relié : lance node relier.mjs, puis redémarre.")

  const ws = (socket = new WebSocket(HUB.replace(/^http/, "ws") + "/hub/v1/gateway-link"))
  let battement

  ws.onopen = () => {
    const timestamp = Math.floor(Date.now() / 1000)
    const nonce = crypto.randomBytes(16).toString("base64url")
    const signature = signer(`${l.gatewayId}|${timestamp}|${nonce}`, "base64url")
    envoyer("hello", { gatewayId: l.gatewayId, timestamp, nonce, signature, protocolVersion: 1, gatewayVersion: VERSION })
  }

  ws.onmessage = ({ data: texte }) => {
    const { type, data } = JSON.parse(texte)
    if (type === "welcome") {
      attente = 2000
      ecrire("liaison.json", { ...liaison(), status: data.status, hubPublicKey: data.hubPublicKey })
      envoyer("profile", {
        name: fiche.name, slug: fiche.slug, shortDescription: fiche.shortDescription, longDescription: fiche.longDescription,
        gameType: fiche.gameType, language: fiche.language, tags: fiche.tags, themeColor: fiche.themeColor,
        clientVersion: JEU.versionClient, publicAddress: ADRESSE, iconUrl: null, coverUrl: null,
      })
      const battre = () => envoyer("heartbeat", {
        online: jeu.enLigne(), maintenance: false, playersOnline: jeu.joueursEnLigne(), clientVersion: JEU.versionClient,
      })
      battre()
      battement = setInterval(battre, 30_000)
      console.log(`Connecté à Pedbeq (${data.status}).`)
    }
    if (type === "decision") ecrire("liaison.json", { ...liaison(), status: data.status })
    if (type === "result") console.log(`${data.for} : ${data.ok ? "accepté" : data.error}`)
    if (type === "error") console.error(`Refus du Hub : ${data.code} ${data.message}`)
    // Un type inconnu est ignoré : le Hub peut en ajouter.
  }

  ws.onerror = () => {} // onclose suit toujours
  ws.onclose = () => {
    clearInterval(battement)
    setTimeout(demarrerLien, attente)
    attente = Math.min(attente * 2, 60_000)
  }
}
```

À savoir :

- L'horloge de la machine doit être juste : au-delà de 120 secondes d'écart, `hello` est refusé.
- Un `nonce` ne sert qu'une fois.
- Une seule connexion par jeu : la nouvelle remplace l'ancienne. Deux Gateways avec la même clé se débranchent donc l'un l'autre.
- Sans `heartbeat` pendant 90 secondes, le jeu passe « hors ligne ».
- Après une coupure, attends 2 secondes, puis 4, 8… jusqu'à 60.

| Code de refus | Cause |
|---|---|
| `clock` | Horloge de la machine décalée |
| `signature` | Mauvais format (DER) ou mauvaise clé |
| `replay` | Le même `nonce` a déjà servi |
| `unknown-gateway` | Le jeu a été relié ailleurs : relie de nouveau |
| `replaced` | Un autre Gateway du même jeu vient de se connecter |
| `blacklisted` | Le jeu est bloqué |

## La fiche envoyée au Hub

| Champ | Règle |
|---|---|
| `name` | 3 à 40 caractères |
| `slug` | 3 à 48 caractères : `a-z`, `0-9`, tirets. Vide : fait à partir du nom |
| `shortDescription` | 300 caractères au plus |
| `longDescription` | Markdown, 8 000 caractères au plus |
| `tags` | 3 au plus parmi PvM, PvP, Fun, Semi-like, Semi Fun, Cheat, AnkaLike, Héroïque, Temporis |
| `themeColor` | `#rrggbb` |
| `texts` | Facultatif, par langue : `{ "en": { "shortDescription": "…", "longDescription": "…" } }` |

Le Hub répond par `result` avec `for: "profile"`. Erreurs possibles : `invalid-name`, `invalid-slug`, `slug-taken`, `name-blacklisted`, `name-banned-word`.

---

<!-- nav -->
[← 04 · Le petit Gateway d'exemple](04-creer-son-gateway.md) · [Sommaire](../../README.fr.md#sommaire) · [06 · Reconnaître les joueurs →](06-joueurs-et-sessions.md)
