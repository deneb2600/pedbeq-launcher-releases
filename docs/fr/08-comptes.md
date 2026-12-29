# 08 · Les comptes de jeu

[English](../08-accounts.md) · **Français**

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
