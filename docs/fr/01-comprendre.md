# 01 · Comment Pedbeq fonctionne

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../01-how-it-works.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Trois programmes travaillent ensemble. Tu n'en fournis qu'un : le Gateway, à côté de ton serveur de jeu.

| Programme | À qui il est | Ce qu'il fait |
|---|---|---|
| **Hub** (`https://hub.pedbeq.com`) | Pedbeq | Comptes Pedbeq, annuaire, chat, amis, notifications |
| **Gateway** | Toi | Comptes de jeu, contenu de la page, boutique, votes, versions du jeu, lancement |
| **Launcher** | Le joueur | Affiche tout, installe le jeu et le lance |

```mermaid
flowchart LR
  L[Launcher du joueur]
  H[Hub Pedbeq]
  G[Ton Gateway]
  J[Ton serveur de jeu]
  L -- compte, annuaire, chat --> H
  L -- comptes de jeu, page, versions --> G
  G -- connexion permanente --> H
  G -- crée un compte, donne un objet --> J
  L -- lance le jeu, qui se connecte --> J
```

## Ce qui reste chez toi

- Les mots de passe des comptes de jeu ne passent jamais par le Hub.
- Les fichiers du jeu sont téléchargés depuis ton Gateway.
- L'argent de ta boutique va directement sur ton compte PayPal ou Stripe.

Le Hub reçoit seulement la fiche publique de ton jeu, son état (en ligne, nombre de joueurs), le nombre de comptes de jeu de chaque joueur et, si tu l'envoies, une copie des transactions pour l'historique du joueur.

## Du clic sur « Jouer » à la connexion

```mermaid
sequenceDiagram
  participant L as Launcher
  participant H as Hub
  participant G as Ton Gateway
  participant J as Ton serveur de jeu
  L->>G: GET info (est-ce le bon jeu ?)
  L->>H: donne-moi un ticket pour ce jeu
  H-->>L: ticket signé, valable 60 secondes
  L->>G: POST session (ticket)
  G-->>L: jeton de session
  L->>G: POST launch (compte de jeu)
  G-->>L: adresse, arguments, clé de la partie
  L->>J: le jeu démarre et se connecte
  J->>G: ce jeton de jeu est-il bon ?
```

Le Gateway vérifie le ticket avec la clé publique du Hub, sans l'appeler. Si le joueur est déjà connu sur ce PC, il peut même jouer pendant une panne du Hub (voir la [clé de PC](06-joueurs-et-sessions.md#la-clé-de-pc)).

## Les mots à connaître

| Mot | Sens |
|---|---|
| **Compte Pedbeq** | Le compte du joueur dans le launcher, commun à tous les jeux |
| **Compte de jeu** | Un compte de ton serveur. Un joueur peut en avoir plusieurs |
| **Liaison** | L'opération, faite une fois, qui rattache ton Gateway à ton compte Pedbeq |
| **Ticket** | Un petit texte signé par le Hub : « ce joueur peut entrer dans ce jeu » |
| **Release** | Une version de ton jeu, avec la liste signée de ses fichiers |
| **Zaap** | Le petit service local que le client Dofus 2 interroge pour se connecter sans mot de passe |

## Règles communes aux échanges

- Les routes du Hub commencent par `/hub/v1/`, celles du Gateway par `/gateway/v1/`.
- Le JSON est en `camelCase`. Les dates sont en secondes Unix, sauf indication contraire.
- Une erreur a toujours la même forme : `{ "error": "code", "message": "détail" }`.
- Un champ inconnu est ignoré. Tu peux donc ajouter les tiens sans rien casser.

---

<!-- nav -->
[Sommaire](../../README.fr.md#sommaire) · [02 · Par où commencer →](02-demarrer.md)
