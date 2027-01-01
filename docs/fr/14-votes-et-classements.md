# 14 · Votes et classements

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../14-votes-and-leaderboards.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Tout est facultatif. Sans une de ces parties, réponds `404` et le reste du jeu marche normalement.

## Vote & gagne

<img src="../../images/launcher-votes.webp" alt="La page Vote & gagne d'un jeu" width="900">

### Le déroulement

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Ton Gateway
  participant V as Site de vote
  L->>G: votes/start (compte, site)
  G-->>L: identifiant du vote et page à ouvrir
  L->>V: le joueur vote dans son navigateur
  L->>G: votes/check
  G->>V: ce joueur a-t-il voté ?
  V-->>G: oui
  G->>G: donne la récompense, une seule fois
  G-->>L: vote confirmé
```

| Route | Rôle |
|---|---|
| `GET votes` | Sites, récompenses, votes du mois, prochain vote possible |
| `POST votes/start` | `{ accountId, site }` : commence un vote |
| `POST votes/check` | `{ claimId }` : demande au site si le vote est compté |
| `POST votes/{id}/open` | Ouvre le coffre gagné |
| `GET votes/history` | Les votes du joueur |

Un vote passe par `started`, puis `confirmed` et `final`. Il peut aussi finir en `expired` ou `cancelled`.

### Les règles qui évitent les problèmes

- **C'est ton serveur qui interroge le site de vote.** Ne crois jamais le launcher sur parole : un message « j'ai voté » se fabrique.
- **Une récompense par vote.** Mets une contrainte d'unicité en base sur « site + identifiant du vote ».
- **Le délai suit le site**, pas ton horloge : certains comptent 1 h 30, d'autres 24 h.
- **Compte par compte Pedbeq**, pas par compte de jeu, sinon huit comptes font huit votes.
- Tire le contenu d'un coffre sur le serveur, avec un vrai générateur aléatoire.

## Jeux & lots

Un onglet où les joueurs dépensent les tickets gagnés en votant : une roue (`wheel`), un ticket à gratter (`scratch`), un jackpot (`slots`) et un grand tirage chaque semaine. Il apparaît seulement quand `GET lottery` répond `open: true` ; `404` ou `{ "open": false }` le cache.

| Route | Rôle |
|---|---|
| `GET lottery` | Les jeux, les lots et leurs chances, les tickets du joueur |
| `POST lottery/play` | `{ accountId, game, version }` : joue un tour |
| `POST lottery/turns` | `{ accountId, tickets }` : échange des tickets contre des tours de jackpot |
| `POST lottery/draw` | `{ accountId, version }` : met un ticket dans le grand tirage |
| `POST lottery/gift` | `{ accountId, giftId }` : prend des tickets offerts |
| `GET lottery/history` | Les 50 derniers lots du joueur, et les cadeaux pris (le launcher les montre dans le profil, « Mes gains ») |

`GET lottery` rend :

```json
{
  "open": true, "title": "Jeux & lots", "lead": "…", "image": "", "logo": "",
  "tickets": 3, "turns": 0, "ticketsPerVote": 1,
  "packs": [{ "tickets": 1, "turns": 2 }, { "tickets": 5, "turns": 11 }],
  "games": [{
    "id": "wheel", "version": "a1b2c3",
    "lines": [
      { "kind": "prize", "prize": { "id": 7, "name": "Potion", "image": "/gateway/v1/assets/<sha256>", "big": false }, "chance": 12.5, "soldOut": false },
      { "kind": "nothing", "prize": null, "chance": 87.5, "soldOut": false }
    ]
  }],
  "draw": { "version": "2026-12-28", "at": 1799002800, "prize": { "id": 9, "name": "…", "image": "", "big": true }, "next": null, "mine": 2, "max": 10, "winners": [] },
  "gift": null, "now": 1798800000
}
```

- `kind` : `prize` (un lot), `gift` (un ticket ou un tour offert) ou `nothing`.
- `chance` est en **pour cent**. Le launcher dessine chaque part de la roue avec ce nombre : donne les vraies chances.
- `version` change quand les chances changent. Si celle du joueur est ancienne, réponds `409` avec `lottery-changed` : il ne joue jamais sur des chances qu'il n'a pas vues.
- Les `POST` rendent `{ tickets, turns, play }`. `play` contient `{ id, game, at, kind, prize, delivered }`, ou `null` s'il n'y a pas eu de tour.

Les règles à garder :

- **Ton serveur tire le résultat**, puis le launcher joue l'animation qui y mène. L'inverse se triche.
- **Retire le ticket et enregistre le tour dans la même transaction**, sinon une panne perd un ticket ou donne un lot gratuit.
- **Livre le lot comme un achat**, avec une [référence unique](13-boutique.md#donner-lobjet-une-seule-fois). Livraison impossible ? Garde le lot, réponds `delivered: false` et réessaie.
- **Un ticket ne se vend pas.** Il vient des votes ou d'un cadeau : payer pour un tirage au hasard est un jeu d'argent, réglementé dans beaucoup de pays.

## Classements

| Route | Réponse |
|---|---|
| `GET ladders` | `[{ id, kind, name, stat, breed }]` : les classements proposés |
| `GET ladders/{id}` | `{ name, stat, breed, entries, me }` |
| `GET ladders/votes?period=current` | Les meilleurs votants du mois (`previous` : du mois dernier) |

`kind` vaut `stat` pour des personnages, `group` pour des guildes ou alliances et `votes` pour les votants. `me` est la place du joueur connecté, ou `null`.

<img src="../../images/launcher-ranking.webp" alt="Le classement des personnages par niveau" width="900">

Conseils :

- retire l'équipe du serveur des classements ;
- garde le résultat en mémoire quelques minutes : trier tous les personnages à chaque visite fatigue la base ;
- ne montre pas les noms des comptes de jeu, seulement ceux des personnages.

---

<!-- nav -->
[← 13 · La boutique](13-boutique.md) · [Sommaire](../../README.fr.md#sommaire) · [15 · Tester avant de publier →](15-tester.md)
