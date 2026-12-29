# 08 · Les comptes de jeu

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../08-accounts.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Un joueur Pedbeq peut avoir plusieurs comptes sur ton serveur. Ton Gateway garde le lien « ce joueur Pedbeq possède ces comptes de jeu » ; ton serveur de jeu garde les comptes eux-mêmes.

<img src="../../images/launcher-accounts.webp" alt="Les comptes de jeu d'un joueur dans le launcher" width="900">

## Le pont vers ton serveur de jeu

Mets tout ce qui dépend de ton émulateur dans **un seul fichier**. Le reste du Gateway ne connaît alors ni tes tables, ni ton émulateur, et tu peux en changer sans tout réécrire.

Cet exemple garde les comptes en mémoire. Remplace le contenu de chaque fonction par un appel à ta base ou à ton serveur.

```js
// fichier : jeu.mjs
import crypto from "node:crypto"
import * as double from "./double-auth.mjs"

const comptes = new Map() // accountId → compte
let suivant = 1

const hacher = (motDePasse, sel = crypto.randomBytes(16)) => ({ sel, hash: crypto.scryptSync(motDePasse, sel, 32) })
const bonMotDePasse = (c, essai) => crypto.timingSafeEqual(hacher(String(essai ?? ""), c.secret.sel).hash, c.secret.hash)
const parLogin = (login) => [...comptes.values()].find((c) => c.login.toLowerCase() === String(login ?? "").toLowerCase())

/** Ce que le launcher a le droit de voir : jamais le mot de passe ni son empreinte. */
const visible = (c) => ({
  accountId: c.accountId, login: c.login, nickname: c.nickname, role: c.role,
  playing: c.playing, createdHere: c.createdHere, linkedAt: c.linkedAt,
})

export const enLigne = () => true
export const joueursEnLigne = () => [...comptes.values()].filter((c) => c.playing).length
export const comptesDe = (pedbeqId) => [...comptes.values()].filter((c) => c.proprietaire === pedbeqId).map(visible)

/** Le compte, seulement s'il appartient à ce joueur. À appeler dans CHAQUE route qui reçoit un accountId. */
export function possede(pedbeqId, accountId) {
  const c = comptes.get(accountId)
  return c && c.proprietaire === pedbeqId ? c : null
}
export const PAS_A_TOI = { statut: 403, code: "not-your-account", erreur: "not-your-account" }

export function creer(pedbeqId, { login, password, nickname }) {
  if (!/^[A-Za-z0-9_-]{3,20}$/.test(login ?? "")) return { erreur: "invalid-login" }
  if (String(password ?? "").length < 8) return { erreur: "invalid-password" }
  if (!/^[A-Za-z0-9_-]{3,20}$/.test(nickname ?? "")) return { erreur: "invalid-nickname" }
  if (parLogin(login)) return { erreur: "login-taken" }
  if (comptesDe(pedbeqId).length >= 8) return { erreur: "too-many-accounts" }
  const c = {
    accountId: suivant++, login, nickname, role: 1, playing: false, createdHere: true,
    linkedAt: Math.floor(Date.now() / 1000), proprietaire: pedbeqId, secret: hacher(password),
  }
  comptes.set(c.accountId, c)
  return visible(c)
}

/** Le mot de passe, puis le code si ce compte en demande un : null si tout va bien. */
function refus(c, password, code) {
  if (!c || !bonMotDePasse(c, password)) return { erreur: "wrong-credentials" }
  return double.verifierCode(c.accountId, code)
}

/** Ajoute un compte qui existait déjà : le mot de passe prouve qu'il est au joueur. */
export function relier(pedbeqId, { login, password, code }) {
  const c = parLogin(login)
  const non = refus(c, password, code)
  if (non) return non
  if (c.proprietaire && c.proprietaire !== pedbeqId) return { statut: 409, code: "already-linked", erreur: "already-linked" }
  c.proprietaire = pedbeqId
  c.linkedAt = Math.floor(Date.now() / 1000)
  return visible(c)
}

/** Un nouveau mot de passe : l'ancien, puis le code. */
export function changerMotDePasse(pedbeqId, { accountId, currentPassword, newPassword, code }) {
  const c = possede(pedbeqId, accountId)
  if (!c) return PAS_A_TOI
  if (typeof newPassword !== "string" || newPassword.length < 8) return { erreur: "invalid-password" }
  const non = refus(c, currentPassword, code)
  if (non) return non
  c.secret = hacher(newPassword)
  return { ok: true }
}

/** Effacé pour de bon : le mot de passe et le code sont redemandés. */
export function supprimer(pedbeqId, { accountId, password, code }) {
  const c = possede(pedbeqId, accountId)
  if (!c) return PAS_A_TOI
  if (c.playing) return { erreur: "account-in-game" }
  const non = refus(c, password, code)
  if (non) return non
  comptes.delete(accountId)
  double.desactiver(accountId)
  return { ok: true }
}

export const etatDoubleAuth = (pedbeqId, accountId) => (possede(pedbeqId, accountId) ? double.etat(accountId) : PAS_A_TOI)

export function doubleAuth(pedbeqId, action, { accountId, password, code }) {
  const c = possede(pedbeqId, accountId)
  if (!c) return PAS_A_TOI
  if (action === "begin") return double.commencer(accountId, c.login)
  if (action === "enable") return double.activer(accountId, code)
  return refus(c, password, code) ?? double.desactiver(accountId)
}

export function personnages(pedbeqId, accountId) {
  if (!possede(pedbeqId, accountId)) return PAS_A_TOI
  return [] // { id, name, level, breed, sex, look } pour chaque personnage
}
```

## La règle à ne jamais oublier

Une session dit **qui** est le joueur, pas ce qu'il possède. Chaque route qui reçoit un `accountId` doit vérifier qu'il est à lui. Sans ça, il suffit de changer un numéro pour jouer avec le compte d'un autre.

## Changer le mot de passe, supprimer le compte

Le launcher a les deux écrans, dans les paramètres du compte. Ton Gateway répond à `POST accounts/password` et `POST accounts/delete` avec les deux fonctions ci-dessus.

| Point | Pourquoi |
|---|---|
| Demande le mot de passe actuel, même avec une session ouverte | Quelqu'un qui passe devant le PC ne doit pas pouvoir prendre ou supprimer le compte |
| Demande ensuite le code de double authentification | Sinon elle ne protège rien |
| Compte aussi les mauvais mots de passe ici | Ces routes permettraient de deviner sans limite |
| Refuse de supprimer un compte en jeu (`account-in-game`) | Le serveur de jeu le réécrirait à la sauvegarde suivante |
| Tu peux refuser un compte qui a encore des personnages (`account-has-characters`) | Le joueur les supprime d'abord en jeu : moins d'accidents |

Deux autres cas :

- **Retirer n'est pas supprimer.** `POST accounts/unlink` coupe seulement le lien avec le joueur Pedbeq. Le compte reste dans le jeu et peut être ajouté de nouveau avec son mot de passe.
- **Mot de passe oublié.** Cette route demande l'ancien. Donne à ton équipe un moyen d'en mettre un nouveau, une fois sûre de la personne.

## Bannir un joueur

Un bannissement vise le **joueur Pedbeq** sur ton jeu. Il voit encore ta page, avec la raison, mais ne peut plus créer un compte, en ajouter un ni jouer. Ses autres jeux ne sont pas touchés.

```js
// fichier : bans.mjs
import { ecrire, lire } from "./reglages.mjs"

const maintenant = () => Math.floor(Date.now() / 1000)
const bans = () => lire("bans.json", {}) // pedbeqId → { raison, le }

/** La raison, ou null quand ce joueur est le bienvenu. */
export const raisonDuBan = (pedbeqId) => bans()[pedbeqId]?.raison ?? null

export const bannir = (pedbeqId, raison) => ecrire("bans.json", { ...bans(), [pedbeqId]: { raison, le: maintenant() } })
export function lever(pedbeqId) {
  const { [pedbeqId]: retire, ...autres } = bans()
  ecrire("bans.json", autres)
}

/** Qui est venu, et quand : sans cette liste, tu ne saurais pas quel identifiant bannir. */
export const joueurs = () => lire("joueurs.json", {})
export const retenir = (pedbeqId, nom) => ecrire("joueurs.json", { ...joueurs(), [pedbeqId]: { nom, vuLe: maintenant() } })
```

```js
// fichier : bannir.mjs
import { bannir, joueurs, lever } from "./bans.mjs"

const [qui, raison] = process.argv.slice(2)
if (!qui) console.table(joueurs())
else if (!joueurs()[qui]) console.error("Joueur inconnu : " + qui)
else if (raison === "--lever") lever(qui)
else bannir(qui, raison ?? "")
```

```sh
node bannir.mjs                            # qui est venu, avec les identifiants
node bannir.mjs usr_abc "Vente de comptes" # bannir
node bannir.mjs usr_abc --lever            # lever le bannissement
```

L'effet est immédiat, sans redémarrer le Gateway. Deux réponses portent le bannissement :

- `POST session` donne `"banned": { "reason": "…" }` : le launcher montre la raison et grise le bouton ;
- `accounts/create`, `accounts/link` et `launch` répondent `403` avec `banned-by-creator` et la raison dans `message`.

**Ce que ce bannissement ne fait pas :**

- Il ne ferme pas un jeu déjà ouvert. Déconnecte aussi le joueur de ton serveur de jeu.
- Il n'empêche pas de revenir avec un autre compte Pedbeq. Dans un cas grave, bannis aussi ses **comptes de jeu** dans ton émulateur.
- Il ne vaut que pour ton jeu. Pour signaler quelqu'un à Pedbeq, utilise **Signaler** dans le launcher.

Écris une raison que le joueur peut comprendre : il va la lire. Et garde une note de qui a banni, quand et pourquoi.

## La double authentification

Chaque compte de jeu a **la sienne** : son secret, ses codes, ses codes de secours. Il n'y a pas de réglage global pour tous les comptes d'un joueur, et elle reste facultative. Le launcher a déjà les écrans (**Paramètres du compte → Sécurité**) ; ton Gateway répond à quelques routes et fait une vérification.

<img src="../../images/launcher-two-step.webp" alt="Activer la double authentification dans les paramètres d'un compte de jeu" width="900">

### Quand demander le code

| Situation | Code ? |
|---|---|
| `POST accounts/link`, `accounts/password`, `accounts/delete`, `accounts/totp/disable` | Oui, à chaque fois |
| Entrer dans ton administration avec un compte de jeu | Oui |
| `POST launch` (le bouton **Jouer**) | Non : aucun mot de passe ne sert, la session prouve déjà qui est le joueur |
| Le mot de passe tapé dans le jeu lui-même | Refuse l'entrée : l'écran du jeu ne peut pas demander le code |

La règle simple : **partout où le mot de passe est accepté, le code est vérifié juste après.** Une seule porte oubliée rend toutes les autres inutiles.

Le launcher envoie d'abord le mot de passe seul. Si tu réponds `totp-required`, il montre le champ du code et renvoie la même demande avec `code`.

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Ton Gateway
  L->>G: accounts/link { login, password }
  G-->>L: 403 totp-required
  Note over L: le joueur tape le code
  L->>G: accounts/link { login, password, code }
  G-->>L: le compte
```

### Le code

```js
// fichier : double-auth.mjs
import crypto from "node:crypto"

const etats = new Map() // accountId → { secret, active, secours, derniere }
const mauvaisCodes = new Map() // accountId → heures des mauvais codes
const LETTRES = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567"
const maintenant = () => Math.floor(Date.now() / 1000)
const empreinte = (t) => crypto.createHash("sha256").update(t).digest("hex")
const refuser = (statut, code) => ({ statut, code, erreur: code })

/** Base32 : la façon dont les applications d'authentification lisent un secret. */
function base32(octets) {
  const bits = [...octets].map((b) => b.toString(2).padStart(8, "0")).join("")
  return bits.match(/.{1,5}/g).map((b) => LETTRES[parseInt(b.padEnd(5, "0"), 2)]).join("")
}

/** Les 6 chiffres d'une tranche de 30 secondes (RFC 6238). */
function codeDe(secret, tranche) {
  const compteur = Buffer.alloc(8)
  compteur.writeBigUInt64BE(BigInt(tranche))
  const h = crypto.createHmac("sha1", secret).update(compteur).digest()
  return String((h.readUInt32BE(h[19] & 15) & 0x7fffffff) % 1_000_000).padStart(6, "0")
}

/** La tranche de ce code, celle d'avant et d'après comprises (les horloges se décalent), ou null. */
function trancheDe(secret, code) {
  const chiffres = String(code ?? "").replace(/\D/g, "")
  const actuelle = Math.floor(maintenant() / 30)
  return [actuelle - 1, actuelle, actuelle + 1].find((p) => codeDe(secret, p) === chiffres) ?? null
}

export function etat(accountId) {
  const s = etats.get(accountId)
  return { on: !!s?.active, recoveryLeft: s?.active ? s.secours.length : 0 }
}

/** Étape 1 : un nouveau secret. Rien n'est encore demandé : le joueur doit d'abord prouver que son application l'a. */
export function commencer(accountId, login) {
  if (etats.get(accountId)?.active) return refuser(409, "totp-already-on")
  const secret = crypto.randomBytes(20)
  etats.set(accountId, { secret, active: false, secours: [], derniere: 0 })
  const texte = base32(secret)
  return { secret: texte, uri: `otpauth://totp/MonJeu:${encodeURIComponent(login)}?secret=${texte}&issuer=MonJeu&digits=6&period=30` }
}

/** Étape 2 : le premier bon code l'active. Les codes de secours ne sont montrés qu'ici. */
export function activer(accountId, code) {
  const s = etats.get(accountId)
  if (!s) return refuser(409, "totp-not-started")
  if (s.active) return refuser(409, "totp-already-on")
  const tranche = trancheDe(s.secret, code)
  if (tranche === null) return refuser(403, "wrong-code")
  const recoveryCodes = Array.from({ length: 8 }, () => crypto.randomBytes(4).toString("hex").replace(/^(.{4})/, "$1-"))
  Object.assign(s, { active: true, derniere: tranche, secours: recoveryCodes.map(empreinte) })
  return { recoveryCodes }
}

/** À appeler après CHAQUE bon mot de passe : null si tout va bien, sinon le refus. */
export function verifierCode(accountId, code) {
  const s = etats.get(accountId)
  if (!s?.active) return null
  if (!String(code ?? "").trim()) return refuser(403, "totp-required")
  const recents = (mauvaisCodes.get(accountId) ?? []).filter((t) => t > maintenant() - 600)
  if (recents.length >= 5) return refuser(429, "too-many-attempts")

  const tranche = trancheDe(s.secret, code)
  if (tranche !== null && tranche > s.derniere) { s.derniere = tranche; return null } // un code ne sert qu'une fois
  const place = s.secours.indexOf(empreinte(String(code).trim().toLowerCase()))
  if (tranche === null && place >= 0) { s.secours.splice(place, 1); return null } // un code de secours aussi
  mauvaisCodes.set(accountId, [...recents, maintenant()])
  return refuser(403, "wrong-code")
}

export function desactiver(accountId) {
  etats.delete(accountId)
  return { ok: true }
}
```

### Les points faciles à oublier

- **Le mot de passe d'abord, le code ensuite.** Réponds `totp-required` seulement après un bon mot de passe. Sinon, n'importe qui peut savoir quels comptes sont protégés.
- **Un code ne sert qu'une fois.** Il reste valable environ une minute : sans `derniere`, quelqu'un qui le voit peut le réutiliser.
- **Limite les mauvais codes par compte.** Six chiffres se devinent vite sans limite.
- **N'active qu'après un premier bon code.** Sinon, un QR code mal scanné enfermerait le joueur dehors.
- **Garde le secret chiffré** dans ta base, et seulement l'empreinte des codes de secours. Cet exemple garde tout en mémoire : remplace `etats` par une table.
- **Ferme la porte du jeu.** Si un mot de passe ouvre aussi le jeu sans le launcher, ton serveur de connexion doit le refuser pour un compte protégé. Le [jeton à usage unique](09-lancer-le-jeu.md) continue de marcher.
- **Prévois le téléphone perdu.** Ton administration doit pouvoir la désactiver pour un joueur, une fois sûr que c'est bien lui.

> Le PC d'un joueur avec le launcher connecté peut lancer le jeu sans code. La double authentification protège le mot de passe du compte, pas une session déjà ouverte.

## Ce que ton pont doit savoir faire

| Besoin | Obligatoire ? | Utilisé par |
|---|---|---|
| Serveur en ligne, nombre de joueurs | Oui | Page du jeu, annuaire |
| Créer un compte, vérifier un mot de passe | Oui | Onglet Comptes |
| Échanger un ticket de jeu contre un compte | Oui | [Lancement](09-lancer-le-jeu.md) |
| Lister les personnages | Conseillé | Onglet Comptes, classements |
| Offrir un objet, ajouter de la monnaie | Pour la boutique et les votes | [13](13-boutique.md), [14](14-votes-et-classements.md) |
| Bannir, déconnecter, envoyer un message | Conseillé | Ton administration |

## Deux conseils

**Utilise le hachage de ton émulateur.** Le compte créé ici doit marcher en jeu, donc les deux programmes doivent écrire le mot de passe de la même façon. Si ton émulateur garde les mots de passe en clair ou en MD5, corrige-le d'abord.

**N'écris pas directement dans la base d'un monde allumé.** Le serveur de jeu garde souvent les personnages en mémoire et effacerait ton changement à la prochaine sauvegarde. Passe par une petite API interne de ton serveur de jeu, écoutée seulement sur `127.0.0.1`.

---

<!-- nav -->
[← 07 · Remplir la page du jeu](07-contenu.md) · [Sommaire](../../README.fr.md#sommaire) · [09 · Lancer le jeu →](09-lancer-le-jeu.md)
