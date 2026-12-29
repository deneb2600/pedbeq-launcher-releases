# 14 · Votes et classements

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../14-votes-and-leaderboards.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Les deux sont facultatifs. Sans eux, réponds `404` et le reste du jeu marche normalement.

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
