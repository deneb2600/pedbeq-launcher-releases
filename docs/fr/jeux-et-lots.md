# Jeux & lots

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../games-and-prizes.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Un onglet de ton jeu où les joueurs dépensent les tickets gagnés en votant. Il donne une raison de voter chaque jour, et tu choisis tout : les jeux, les lots et leurs chances.

<img src="../../images/launcher-lottery.webp" alt="L'onglet Jeux & lots : la roue, les lots et leurs chances" width="900">

Le launcher dessine les jeux, les animations et les sons. Ton Gateway décide du résultat et donne les lots.

| Jeu | Identifiant | Ce que fait le joueur | Ce que ça coûte |
|---|---|---|---|
| La roue | `wheel` | Il la fait tourner. Chaque part a la taille de la vraie chance | 1 ticket |
| Grattage | `scratch` | Il gratte à la souris. Trois images pareilles : gagné | 1 ticket |
| Jackpot | `slots` | Il tire le levier. Trois images pareilles sur la ligne dorée : gagné | 1 tour, échangé contre des tickets |
| Grand tirage | `draw` | Il met des tickets en jeu. Un seul gagnant par semaine | 1 ticket par chance |

Tu peux ouvrir un seul jeu ou les quatre.

## Le déroulement

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Ton Gateway
  participant J as Serveur de jeu
  L->>G: lottery
  G-->>L: jeux, lots, chances, tickets du joueur
  L->>G: lottery/play (compte, jeu, version)
  G->>G: retire le ticket, tire le résultat, l'enregistre
  G->>J: donne le lot, avec une référence unique
  G-->>L: résultat et tickets restants
  L->>L: joue l'animation qui mène à ce résultat
```

L'onglet apparaît quand `GET lottery` répond `open: true`. Avec `404` ou `{ "open": false }`, il n'existe pas.

## Décider avant d'ouvrir

1. **Combien de tickets par vote ?** Un seul suffit : un ticket vaut un tour de roue ou deux tours de jackpot.
2. **Quels lots ?** Beaucoup de petits lots utiles, quelques beaux, un ou deux gros. Évite ce qui casse ton économie ou donne un avantage en combat.
3. **Quelles chances ?** Compte large : avec 300 votes par jour et un lot à 1 %, tu en donnes environ 3 par jour, soit 90 par mois.
4. **Que se passe-t-il quand on perd ?** Un petit cadeau (un ticket ou un tour offert) adoucit la perte. Plus de 20 % de cadeaux allonge beaucoup les parties.
5. **Quel lot pour le grand tirage ?** Le plus beau : il n'y en a qu'un par semaine.

## L'exemple

Ce fichier complète le [petit Gateway](04-creer-son-gateway.md). Il ouvre les quatre jeux, tire les résultats, donne les lots et réessaie ceux qui ne sont pas passés.

```js
// fichier : lots.mjs
import crypto from "node:crypto"
import { raisonDuBan } from "./bans.mjs"
import * as jeu from "./jeu.mjs"
import { ecrire, lire } from "./reglages.mjs"

// ─── À toi de choisir ───
const OUVERT = true // false : l'onglet disparaît
const TICKETS_PAR_VOTE = 1
const PAQUETS = [{ tickets: 1, turns: 2 }, { tickets: 5, turns: 11 }, { tickets: 10, turns: 23 }] // tours de jackpot
const MAX_TIRAGE = 10 // tickets d'un joueur dans un même tirage

/** image : "/gateway/v1/assets/<sha256>", sans fond. big : gros lot, mis en avant. donne : ce que reçoit le compte de jeu.
    Ne supprime pas un lot déjà gagné : retire-le des jeux. */
const LOTS = {
  1: { name: "10 potions", image: "", big: false, donne: { objet: 1001, quantite: 10 } },
  2: { name: "Chapeau rare", image: "", big: false, donne: { objet: 2002, quantite: 1 } },
  3: { name: "Monture dorée", image: "", big: true, donne: { objet: 3003, quantite: 1 } },
}
/** Les chances en pour cent, deux décimales au plus. cadeau : un ticket (ou un tour) offert. Le reste ne gagne rien. */
const JEUX = {
  wheel: { lots: { 1: 25, 2: 8, 3: 1 }, cadeau: 12 },
  scratch: { lots: { 1: 20, 2: 6, 3: 0.5 }, cadeau: 15 },
  slots: { lots: { 1: 12, 2: 3, 3: 0.25 }, cadeau: 15 },
}
const SEMAINE = 7 * 86400
const PREMIER = Date.UTC(2027, 0, 3, 19) / 1000 // un dimanche à 19 h UTC, puis chaque semaine
const LOTS_DU_TIRAGE = [3, 2] // semaine après semaine, puis on recommence
const CADEAUX = [{ id: 1, name: "Cadeau de Noël", title: "Joyeuses fêtes !", text: "Un cadeau de toute l'équipe.", tickets: 3, theme: "noel" }]

/** À remplacer par ton serveur de jeu. Il doit ignorer une référence déjà reçue, sans erreur. Si rien n'est donné, cette fonction doit échouer. */
async function donner(accountId, donne, reference) {
  console.log(`À donner au compte ${accountId} : ${donne.quantite} × objet ${donne.objet} (${reference})`)
}

// ─── Le moteur ───
const etat = lire("lots.json", { joueurs: {}, parties: [], entrees: {}, tirages: [] })
const sauver = () => ecrire("lots.json", etat)
const maintenant = () => Math.floor(Date.now() / 1000)
const non = (code, statut = 400) => ({ statut, code, erreur: code })
const joueurDe = (pedbeqId) => (etat.joueurs[pedbeqId] ??= { tickets: 0, turns: 0, cadeaux: [] })
const montrer = (id) => ({ id: Number(id), name: LOTS[id].name, image: LOTS[id].image, big: LOTS[id].big })
const cadeauPour = (j) => CADEAUX.find((c) => !j.cadeaux.some((pris) => pris.id === c.id)) ?? null

function lignes(nom) {
  const l = Object.entries(JEUX[nom].lots).map(([id, chance]) => ({ kind: "prize", prize: montrer(id), chance, soldOut: false }))
  if (JEUX[nom].cadeau) l.push({ kind: "gift", prize: null, chance: JEUX[nom].cadeau, soldOut: false })
  const reste = Math.round((100 - l.reduce((t, x) => t + x.chance, 0)) * 100) / 100
  if (reste < 0) throw new Error(`Les chances de ${nom} dépassent 100 %`)
  return reste > 0 ? [...l, { kind: "nothing", prize: null, chance: reste, soldOut: false }] : l
}
/** Change dès qu'un lot ou une chance change. */
const versionDe = (nom) => crypto.createHash("sha256").update(JSON.stringify(lignes(nom))).digest("hex").slice(0, 12)

const prochainTirage = () => PREMIER + Math.max(0, Math.floor((maintenant() - PREMIER) / SEMAINE) + 1) * SEMAINE
const lotDuTirage = (at) => LOTS_DU_TIRAGE[((at - PREMIER) / SEMAINE) % LOTS_DU_TIRAGE.length]

function noter(pedbeqId, accountId, game, kind, lot = 0) {
  const p = { id: etat.parties.length + 1, pedbeqId, accountId, game, at: maintenant(), kind, lot, delivered: false }
  etat.parties.push(p)
  return p
}
const montrerPartie = (p) => ({ id: p.id, game: p.game, at: p.at, kind: p.kind, prize: p.lot ? montrer(p.lot) : null, delivered: p.delivered })

const enCours = new Set()
async function livrer(p) {
  if (p.kind !== "prize" || p.delivered || enCours.has(p.id)) return
  enCours.add(p.id)
  try {
    await donner(p.accountId, LOTS[p.lot].donne, "lot-" + p.id)
    p.delivered = true
    sauver()
  } catch (e) { console.error(`Lot ${p.id} non donné, nouvel essai dans une minute :`, e.message) } finally { enCours.delete(p.id) }
}

const ACTIONS = {
  async play(s, j, { accountId, game, version }) {
    if (!Object.hasOwn(JEUX, game)) return non("lottery-closed")
    if (version !== versionDe(game)) return non("lottery-changed", 409)
    const prix = game === "slots" ? "turns" : "tickets"
    if (j[prix] < 1) return non("not-enough-" + prix)
    let hasard = crypto.randomInt(10_000)
    const sortie = lignes(game).find((l) => (hasard -= Math.round(l.chance * 100)) < 0)
    if (sortie.kind !== "gift") j[prix]-- // un cadeau rend ce que le tour a coûté
    const partie = noter(s.pedbeqId, accountId, game, sortie.kind, sortie.prize?.id)
    sauver() // le ticket et le résultat ensemble, AVANT de donner le lot
    await livrer(partie)
    return { play: montrerPartie(partie) }
  },
  turns(s, j, { tickets }) {
    const paquet = PAQUETS.find((p) => p.tickets === tickets)
    if (!paquet) return non("no-such-pack")
    if (j.tickets < tickets) return non("not-enough-tickets")
    j.tickets -= tickets
    j.turns += paquet.turns
    sauver()
  },
  draw(s, j, { accountId, version }) {
    const at = prochainTirage()
    if (version !== String(at)) return non("lottery-changed", 409)
    const entree = (etat.entrees[at] ??= {})[s.pedbeqId] ?? { tickets: 0 }
    if (entree.tickets >= MAX_TIRAGE) return non("draw-full", 409)
    if (j.tickets < 1) return non("not-enough-tickets")
    j.tickets--
    etat.entrees[at][s.pedbeqId] = { nom: s.nom, accountId, tickets: entree.tickets + 1 }
    sauver()
  },
  gift(s, j, { giftId }) {
    const c = cadeauPour(j)
    if (c?.id !== giftId) return non("no-such-gift")
    j.tickets += c.tickets
    j.cadeaux.push({ id: c.id, at: maintenant() })
    sauver()
  },
}

/** POST lottery/{play|turns|draw|gift} */
export async function agir(s, action, corps) {
  if (!OUVERT) return non("lottery-closed")
  if (!jeu.possede(s.pedbeqId, corps.accountId)) return jeu.PAS_A_TOI
  const j = joueurDe(s.pedbeqId)
  const r = (await ACTIONS[action](s, j, corps)) ?? { play: null }
  return r.erreur ? r : { tickets: j.tickets, turns: j.turns, ...r }
}

/** GET lottery */
export function vue(s) {
  if (!OUVERT) return { open: false }
  const j = joueurDe(s.pedbeqId)
  const at = prochainTirage()
  return {
    open: true, title: "Jeux & lots", lead: "Vote, gagne des tickets et tente ta chance.", image: "", logo: "",
    tickets: j.tickets, turns: j.turns, ticketsPerVote: TICKETS_PAR_VOTE, packs: PAQUETS,
    games: Object.keys(JEUX).map((id) => ({ id, version: versionDe(id), lines: lignes(id) })),
    draw: {
      version: String(at), at, prize: montrer(lotDuTirage(at)), next: montrer(lotDuTirage(at + SEMAINE)),
      mine: etat.entrees[at]?.[s.pedbeqId]?.tickets ?? 0, max: MAX_TIRAGE,
      winners: etat.tirages.slice(-5).reverse().map((t) => ({ nickname: t.nom, at: t.at, prize: montrer(t.lot) })),
    },
    gift: cadeauPour(j), now: maintenant(),
  }
}

/** GET lottery/history : les lots gagnés et les cadeaux pris, du plus récent au plus ancien. */
export function gains(s) {
  const pris = joueurDe(s.pedbeqId).cadeaux.map(({ id, at }) => {
    const c = CADEAUX.find((x) => x.id === id)
    return { id, game: "gift", at, kind: "gift", name: c?.name ?? "", tickets: c?.tickets ?? 0, delivered: true }
  })
  return [...etat.parties.filter((p) => p.pedbeqId === s.pedbeqId && p.kind === "prize").map(montrerPartie), ...pris].sort((a, b) => b.at - a.at).slice(0, 300)
}

/** À appeler quand un site confirme un vote, une seule fois par vote. */
export function donnerTickets(pedbeqId, nombre = TICKETS_PAR_VOTE) {
  joueurDe(pedbeqId).tickets += nombre
  sauver()
}

/** Chaque minute : les tirages dont l'heure est passée, même pendant un arrêt, puis les lots à redonner. */
function chaqueMinute() {
  for (const cle of Object.keys(etat.entrees)) {
    const at = Number(cle)
    if (at > maintenant()) continue
    const entrees = Object.entries(etat.entrees[cle]).filter(([id]) => raisonDuBan(id) === null)
    const total = entrees.reduce((t, [, e]) => t + e.tickets, 0)
    if (total > 0) {
      let hasard = crypto.randomInt(total) // un ticket parmi tous : deux tickets, deux fois plus de chances
      const [pedbeqId, gagnant] = entrees.find(([, e]) => (hasard -= e.tickets) < 0)
      noter(pedbeqId, gagnant.accountId, "draw", "prize", lotDuTirage(at))
      etat.tirages.push({ at, nom: gagnant.nom, lot: lotDuTirage(at) })
    }
    delete etat.entrees[cle]
    sauver()
  }
  for (const p of etat.parties) livrer(p)
}
chaqueMinute()
setInterval(chaqueMinute, 60_000)
```

Puis, dans `serveur.mjs`, une ligne avec les autres `import` et trois avec les routes des joueurs :

```js
import * as lots from "./lots.mjs"

  if (route === "GET lottery") return json(lots.vue(joueur(req)))
  if (route === "GET lottery/history") return json(lots.gains(joueur(req)))
  if ((m = /^POST lottery\/(play|turns|draw|gift)$/.exec(route))) { const s = autorise(req); return json(verifie(await lots.agir(s, m[1], await corps(req)))) }
```

Pour essayer sans voter, prends le cadeau de l'exemple : il donne 3 tickets.

Comme le reste de l'exemple, il garde tout dans un fichier JSON. En production, mets les tickets et les parties en base, et fais chaque tour dans **une transaction**.

## Donner des tickets

Quand un site confirme un vote, appelle `donnerTickets`. Montre aussi le ticket parmi les récompenses de [`GET votes`](14-votes-et-classements.md#les-récompenses), avec `gives: "tickets"` : le launcher dessine lui-même son image.

Un **cadeau** donne des tickets une seule fois par joueur, pour une fête ou une excuse après une panne. Le bouton apparaît en haut de l'onglet et ouvre un paquet animé. `theme` choisit l'animation : `noel` est la seule pour l'instant, et un thème inconnu joue celle-là.

## Les champs

| Champ de `GET lottery` | À quoi il sert |
|---|---|
| `title`, `lead` | Le titre et la phrase en haut de l'onglet |
| `image`, `logo` | Facultatifs : le grand fond et le logo du haut |
| `tickets`, `turns` | Ce que le joueur possède |
| `ticketsPerVote` | Écrit sur le bouton **Voter** |
| `packs` | Ce que coûtent les tours de jackpot |
| `games[].version` | L'empreinte des chances montrées |
| `games[].lines[]` | `kind` (`prize`, `gift` ou `nothing`), `prize`, `chance` en **pour cent**, `soldOut` |
| `draw` | Le grand tirage : date `at` en secondes, lot, lot suivant, tes tickets `mine` sur `max`, derniers gagnants. `null` : pas de tirage |
| `gift` | Le cadeau à prendre, ou `null` |
| `now` | L'heure de ton serveur : le compte à rebours la suit, même si le PC est mal réglé |

Une image de lot se voit mieux **sans fond**, en carré. Vide, le launcher montre un jeton.

`soldOut: true`, avec `chance: 0`, montre un lot **Épuisé**. C'est utile pour limiter les gros lots du mois : sa chance passe alors dans les tours qui ne gagnent rien.

`GET lottery/history` remplit la page **Mes gains** du profil.

| Erreur | Code HTTP | Quand |
|---|---|---|
| `lottery-changed` | 409 | Les chances ou le lot du tirage ont changé. Le launcher relit la page |
| `draw-full` | 409 | Le joueur a déjà mis son maximum |
| `not-enough-tickets`, `not-enough-turns` | 400 | Il n'en a plus |
| `lottery-closed`, `no-such-pack`, `no-such-gift` | 400 | Jeu fermé, paquet ou cadeau inconnu |
| `not-your-account`, `banned-by-creator` | 403 | Comme [pour les comptes](08-comptes.md) |

## Les règles à garder

- **Ton serveur tire, le launcher montre.** Un résultat envoyé par le launcher se fabrique.
- **Montre les vraies chances.** La liste des lots et les parts de la roue viennent de `chance` : le tirage doit utiliser les mêmes nombres.
- **Refuse une ancienne `version`.** Un joueur ne joue jamais sur des chances qu'il n'a pas vues.
- **Retire le ticket et écris le résultat ensemble**, puis donne le lot. Une panne ne fait alors perdre ni ticket, ni lot.
- **Donne avec une référence unique**, comme [un achat](13-boutique.md#donner-lobjet-une-seule-fois). Si ça échoue, réponds `delivered: false` : le joueur lit que son lot est gardé.
- **Compte les tickets par compte Pedbeq**, pas par compte de jeu.
- **Utilise un vrai générateur aléatoire** (`crypto.randomInt`), pas `Math.random`.
- **Ne change pas le lot d'un tirage** quand des joueurs ont déjà mis des tickets.
- **Ne vends jamais de tickets**, même dans un pack de la boutique. Payer pour un tirage au hasard est un jeu d'argent, réglementé dans beaucoup de pays. Même gratuits, renseigne-toi sur les règles des jeux et concours chez toi.

## Avant d'ouvrir

- [ ] les lots arrivent bien sur le compte de jeu choisi ;
- [ ] serveur de jeu arrêté, le lot est gardé puis donné au retour ;
- [ ] deux clics très rapides avec un seul ticket : un seul tour joué ;
- [ ] après un changement de chances, un launcher resté ouvert reçoit `lottery-changed` ;
- [ ] la date du grand tirage est la bonne, aussi après le changement d'heure.

---

<!-- nav -->
[← 14 · Votes et classements](14-votes-et-classements.md) · [Sommaire](../../README.fr.md#sommaire) · [15 · Tester avant de publier →](15-tester.md)
