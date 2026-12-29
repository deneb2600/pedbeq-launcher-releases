# 06 · Reconnaître les joueurs

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../06-players-and-sessions.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Le joueur n'a pas de mot de passe à donner à ton Gateway. Le launcher apporte un **ticket** signé par le Hub ; tu le vérifies et tu ouvres une session.

## Ce que contient un ticket

Un ticket est un JWT signé en ES256, valable 60 secondes :

```json
{ "sub": "usr_abc", "aud": "game_xyz", "name": "Kerubim", "iat": 1800000000, "exp": 1800000060, "jti": "identifiant-unique", "scp": "play" }
```

## Les six vérifications

Il les faut **toutes**. En oublier une ouvre une porte.

| | Vérifier | Sinon |
|---|---|---|
| 1 | L'en-tête est exactement celui attendu | Un ticket sans signature (`alg: none`) pourrait passer |
| 2 | La signature, avec la clé publique du Hub | N'importe qui fabrique un ticket |
| 3 | `aud` est ton `gameId` | Le ticket d'un autre jeu ouvre le tien |
| 4 | `scp` vaut `play` ou est absent | Un ticket de publication ouvrirait une session |
| 5 | `iat` et `exp`, avec 60 secondes de tolérance | Un vieux ticket resterait bon |
| 6 | `jti` n'a jamais servi | Un ticket volé serait rejoué |

```js
// fichier : sessions.mjs
import crypto from "node:crypto"
import { raisonDuBan, retenir } from "./bans.mjs"
import { liaison } from "./reglages.mjs"

const EN_TETE = Buffer.from('{"alg":"ES256","typ":"JWT"}').toString("base64url")
const TOLERANCE = 60
const DUREE = 12 * 3600
const dejaVus = new Map() // jti → expiration
const sessions = new Map() // empreinte du jeton → session
const maintenant = () => Math.floor(Date.now() / 1000)
const empreinte = (texte) => crypto.createHash("sha256").update(texte).digest("hex")

export function verifierTicket(ticket, clePubliqueHub, gameId, scope = "play", heure = maintenant()) {
  const parties = String(ticket ?? "").split(".")
  if (parties.length !== 3 || parties[0] !== EN_TETE) return { erreur: "malformed" }

  const cle = crypto.createPublicKey({ key: Buffer.from(clePubliqueHub, "base64"), format: "der", type: "spki" })
  const bonne = crypto.verify("sha256", Buffer.from(parties[0] + "." + parties[1]),
    { key: cle, dsaEncoding: "ieee-p1363" }, Buffer.from(parties[2], "base64url"))
  if (!bonne) return { erreur: "signature" }

  const t = JSON.parse(Buffer.from(parties[1], "base64url").toString("utf8"))
  if (t.aud !== gameId) return { erreur: "audience" }
  if ((t.scp ?? "play") !== scope) return { erreur: "scope" }
  if (t.exp + TOLERANCE < heure) return { erreur: "expired" }
  if (t.iat - TOLERANCE > heure) return { erreur: "not-yet-valid" }

  for (const [id, fin] of dejaVus) if (fin < heure) dejaVus.delete(id)
  if (dejaVus.has(t.jti)) return { erreur: "replayed" }
  dejaVus.set(t.jti, t.exp + TOLERANCE)
  return { ticket: t }
}

export function ouvrirSession(ticket) {
  const l = liaison()
  if (!l) return { statut: 503, code: "gateway-not-paired", erreur: "gateway-not-paired" }
  const r = verifierTicket(ticket, l.hubPublicKey, l.gameId)
  if (r.erreur) return { statut: 401, code: "unauthorized", erreur: r.erreur }

  const jeton = crypto.randomBytes(32).toString("base64url")
  const expires = maintenant() + DUREE
  sessions.set(empreinte(jeton), { pedbeqId: r.ticket.sub, nom: r.ticket.name, expires })
  retenir(r.ticket.sub, r.ticket.name)
  const raison = raisonDuBan(r.ticket.sub)
  return { token: jeton, expires, banned: raison === null ? null : { reason: raison }, pcKey: null, limited: false }
}

/** La session d'un en-tête « Authorization: Bearer … », ou null. */
export function sessionDe(autorisation) {
  const jeton = /^Bearer (.+)$/i.exec(autorisation ?? "")?.[1]
  const s = jeton && sessions.get(empreinte(jeton))
  return s && s.expires > maintenant() ? s : null
}
```

Le launcher envoie ensuite `Authorization: Bearer <token>`. S'il reçoit un `401`, il demande un nouveau ticket et essaie encore une fois : un redémarrage du Gateway passe donc inaperçu.

## La réponse de `POST session`

| Champ | Sens |
|---|---|
| `token`, `expires` | Le jeton et sa fin, en secondes Unix |
| `banned` | `null`, ou `{ "reason": "…" }` si tu as [banni ce joueur](08-comptes.md#bannir-un-joueur). Le launcher montre la raison |
| `pcKey` | Facultatif, voir ci-dessous |
| `limited` | `true` si la session ne donne accès qu'à un seul compte de jeu |

Retiens toujours le joueur par `sub`, son identifiant. Son nom peut changer.

## La clé de PC

Elle permet de jouer même quand le Hub ne répond pas.

1. Le launcher envoie `POST session` avec `"remember": true` et le nom du PC.
2. Tu réponds avec `pcKey`, un secret aléatoire. Garde seulement son empreinte SHA-256.
3. La fois suivante, le launcher envoie `POST session/key` avec `{ "key": "…" }`. Même réponse que `session`.
4. Clé inconnue ou expirée : réponds `401`, le launcher reprendra un ticket.
5. `POST session/key/forget` : le joueur s'est déconnecté, efface la clé.

Une durée de 7 jours après la dernière utilisation est un bon réglage. Si le Hub t'envoie `forget-players` par la [connexion permanente](05-relier-au-hub.md#la-connexion-permanente), ferme les sessions et efface les clés des joueurs indiqués.

---

<!-- nav -->
[← 05 · Relier le Gateway à Pedbeq](05-relier-au-hub.md) · [Sommaire](../../README.fr.md#sommaire) · [07 · Remplir la page du jeu →](07-contenu.md)
