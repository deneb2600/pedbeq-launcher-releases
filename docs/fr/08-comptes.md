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

/** Ajoute un compte qui existait déjà : le mot de passe prouve qu'il est au joueur. */
export function relier(pedbeqId, { login, password }) {
  const c = parLogin(login)
  if (!c || !bonMotDePasse(c, password)) return { erreur: "wrong-credentials" }
  if (c.proprietaire && c.proprietaire !== pedbeqId) return { statut: 409, code: "already-linked", erreur: "already-linked" }
  c.proprietaire = pedbeqId
  c.linkedAt = Math.floor(Date.now() / 1000)
  return visible(c)
}

export function personnages(pedbeqId, accountId) {
  if (!possede(pedbeqId, accountId)) return PAS_A_TOI
  return [] // { id, name, level, breed, sex, look } pour chaque personnage
}
```

## La règle à ne jamais oublier

Une session dit **qui** est le joueur, pas ce qu'il possède. Chaque route qui reçoit un `accountId` doit vérifier qu'il est à lui. Sans ça, il suffit de changer un numéro pour jouer avec le compte d'un autre.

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
