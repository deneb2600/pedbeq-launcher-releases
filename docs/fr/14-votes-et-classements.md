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

`votes/start` rend un vote : `{ id, site, siteName, code, codeExpiresAt, votePage, status, gifts, … }`. Si le site demande un code (`usesCode`), le launcher le copie pour le joueur avant d'ouvrir `votePage`.

### Les récompenses

`GET votes` remplit toute la page :

```json
{
  "sites": [{ "id": "mon-site", "name": "Mon site de vote", "votePage": "https://…", "usesCode": false, "intervalSeconds": 5400, "nextAt": 0, "pending": null }],
  "rewards": [
    { "kind": "fixed", "rarity": "common", "quantity": 1, "chance": 100, "item": { "gid": 0, "name": "Ticket", "iconId": 0, "gives": "tickets" } },
    { "kind": "chest", "rarity": "rare", "quantity": 5, "chance": 20, "item": { "gid": 1001, "name": "Potion", "iconId": 1001 } },
    { "kind": "streak", "goal": 7, "rarity": "epic", "quantity": 1, "chance": 100, "item": { "gid": 2002, "name": "Chapeau", "iconId": 2002 } }
  ],
  "monthVotes": 12,
  "streak": { "days": 5, "shields": 1, "today": false, "maxShields": 3, "shieldEvery": 7 },
  "goal": { "total": 812, "minVotes": 3 },
  "podiumWaiting": 0, "now": 1798800000
}
```

| `kind` | Quand le joueur la reçoit |
|---|---|
| `fixed` | À chaque vote |
| `daily` | Au premier vote du jour |
| `chest` | Dans le coffre, selon `chance` en pour cent |
| `streak` | Après `goal` jours de suite. Un bouclier (`shields`) remplace un jour raté |
| `goal` | Avec un vote, quand tous les joueurs ont fait `goal` votes ce mois, et lui au moins `minVotes` |
| `podium` | Avec son premier vote du mois suivant, s'il a fini à la place `goal`. D'ici là, `podiumWaiting` donne sa place |

- `rarity` donne la couleur : `common`, `rare`, `epic` ou `legendary`.
- `item.gives` vaut `tickets` pour des tickets de [Jeux & lots](jeux-et-lots.md) : le launcher dessine leur image.
- Un coffre peut porter `state` : `hidden` (contenu encore secret), `waiting` (gagné, à ouvrir) ou `found` (déjà ouvert). Avec `waiting`, `claims` liste les votes concernés : le joueur ouvre le coffre par `POST votes/{id}/open`.
- `multiVote: true` sur un site laisse le bouton **Voter** pendant le compte à rebours.
- `nextAt` et `now` sont en secondes. Le compte à rebours suit l'heure de ton serveur.

### Les règles qui évitent les problèmes

- **C'est ton serveur qui interroge le site de vote.** Ne crois jamais le launcher sur parole : un message « j'ai voté » se fabrique.
- **Une récompense par vote.** Mets une contrainte d'unicité en base sur « site + identifiant du vote ».
- **Le délai suit le site**, pas ton horloge : certains comptent 1 h 30, d'autres 24 h.
- **Compte par compte Pedbeq**, pas par compte de jeu, sinon huit comptes font huit votes.
- Tire le contenu d'un coffre sur le serveur, avec un vrai générateur aléatoire.

## Jeux & lots

Les tickets gagnés en votant se dépensent dans un onglet à part : une roue, un ticket à gratter, un jackpot et un grand tirage chaque semaine.

[La page Jeux & lots](jeux-et-lots.md) explique comment l'ouvrir, avec un exemple complet, les lots, les chances et les règles à garder.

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
[← 13 · La boutique](13-boutique.md) · [Sommaire](../../README.fr.md#sommaire) · [Jeux & lots →](jeux-et-lots.md)
