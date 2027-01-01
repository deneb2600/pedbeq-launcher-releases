<div align="center">

# Pedbeq

**Focus on your game.**

Un seul launcher pour jouer, discuter et retrouver tous tes serveurs.<br>
Windows · Mac · Linux

<img src="images/flags/fr.svg" width="20" height="14" alt=""> français · <img src="images/flags/en.svg" width="20" height="14" alt=""> anglais · <img src="images/flags/es.svg" width="20" height="14" alt=""> espagnol · <img src="images/flags/pt.svg" width="20" height="14" alt=""> portugais · <img src="images/flags/de.svg" width="20" height="14" alt=""> allemand · <img src="images/flags/ar.svg" width="20" height="14" alt=""> arabe

[<img src="images/flags/en.svg" width="20" height="14" alt=""> English](README.md) · <img src="images/flags/fr.svg" width="20" height="14" alt=""> **Français**

[Télécharger le launcher](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest) · [Site Pedbeq](https://pedbeq.com) · [Guide du joueur](docs/fr/guide-du-joueur.md) · [Connecter mon jeu](docs/fr/02-demarrer.md) · [Sommaire](#sommaire)

<img src="images/launcher-game.webp" alt="La page d'un jeu dans le launcher Pedbeq" width="900">

</div>

Les joueurs ont un seul compte pour tous les serveurs. Les créateurs gardent leur serveur, leurs comptes de jeu et leur boutique : Pedbeq s'y connecte, il ne les remplace pas.

> Tu débutes ? Le [guide du joueur](docs/fr/guide-du-joueur.md) explique comment installer le launcher et créer ton compte.
>
> Tu es créateur et tu veux que ton jeu soit dans le launcher ? Commence par [Par où commencer](docs/fr/02-demarrer.md).

## Ce que le launcher offre aux joueurs

### Plusieurs jeux et plusieurs comptes en même temps

Chaque compte s'ouvre dans son onglet, avec son nom et sa couleur. Deux onglets peuvent se mettre côte à côte, ou sortir dans leur propre fenêtre.

<img src="images/tabs-split.webp" alt="Deux comptes ouverts côte à côte dans la même fenêtre" width="900">

### Un chat commun à tous les serveurs

Salons par langue, messages privés, amis, mentions, GIF et notifications. Le chat s'ouvre par-dessus n'importe quelle page.

<img src="images/launcher-chat.webp" alt="Le chat Pedbeq ouvert à droite de la page Découvrir" width="900">

### Un annuaire de serveurs

« Découvrir » montre les jeux publiés, leur état et leurs joueurs en ligne. Un jeu s'ouvre aussi par son adresse ou par un lien `pedbeq://`.

<img src="images/launcher-discover.webp" alt="La page Découvrir avec plusieurs serveurs" width="900">

### Une page complète pour chaque jeu

| Comptes de jeu | Boutique |
|---|---|
| <img src="images/launcher-accounts.webp" alt="Les comptes de jeu et leurs personnages"> | <img src="images/launcher-shop.webp" alt="La boutique d'un jeu"> |
| **Vote & gagne** | **Classements** |
| <img src="images/launcher-votes.webp" alt="La page de vote et ses récompenses"> | <img src="images/launcher-ranking.webp" alt="Le classement des personnages"> |
| **Aide, documentation et FAQ** | **Profil, niveaux et badges** |
| <img src="images/launcher-help.webp" alt="La page d'aide d'un jeu"> | <img src="images/launcher-profile.webp" alt="Le profil d'un joueur"> |

### Jeux & lots : des tickets en votant, des lots en jeu

Voter rapporte des tickets. Le joueur les dépense dans quatre jeux, et le lot arrive sur son compte de jeu.

<img src="images/launcher-lottery.webp" alt="L'onglet Jeux & lots : la roue, les lots et leurs chances" width="900">

| Jeu | Le principe |
|---|---|
| **La roue** | Chaque part a la taille de la vraie chance |
| **Grattage** | Trois images pareilles sous la couche à gratter : gagné |
| **Jackpot** | Trois images pareilles sur la ligne dorée : gagné |
| **Grand tirage** | Un lot et un seul gagnant chaque semaine |

- **Joueur** : tous les lots et leurs chances sont affichés avant de jouer. [Comment jouer](docs/fr/guide-du-joueur.md#jeux--lots).
- **Créateur** : tu choisis les jeux, les lots et les chances, et ton serveur tire le résultat. [Ouvrir Jeux & lots sur ton serveur](docs/fr/jeux-et-lots.md), avec un exemple complet.

Chaque serveur décide d'ouvrir cet onglet ou non.

### La double authentification pour chaque compte de jeu

Chaque compte de jeu peut avoir **sa propre** double authentification. Tu l'actives compte par compte, sur les serveurs qui la proposent, et elle est toujours facultative.

<img src="images/launcher-two-step.webp" alt="Activer la double authentification dans les paramètres d'un compte de jeu" width="900">

1. Ouvre **Comptes**, puis **Paramètres du compte** et l'onglet **Sécurité**.
2. Scanne le QR code avec une application d'authentification (Google Authenticator ou une autre).
3. Tape les 6 chiffres : elle est activée. Garde les 8 codes de secours affichés à ce moment dans un endroit sûr. Ils ne sont montrés qu'une fois.

| Ce que tu fais | Le code est demandé ? |
|---|---|
| Cliquer sur **Jouer** dans le launcher | Non : le launcher n'utilise pas le mot de passe du compte |
| Ajouter le compte à un compte Pedbeq | Oui |
| Changer son mot de passe ou le supprimer | Oui |
| Désactiver la double authentification | Oui |
| Taper le mot de passe directement dans le jeu, sans le launcher | L'entrée est refusée : le jeu ne peut pas demander le code |

Le code est demandé **à chaque fois** que le mot de passe sert : il n'y a pas de délai pendant lequel il est oublié. Quelqu'un qui vole le mot de passe ne peut donc rien faire avec lui seul.

**Ce qu'elle ne protège pas :** quelqu'un qui utilise ton PC avec le launcher connecté peut cliquer sur Jouer. Sur un PC partagé, déconnecte-toi de Pedbeq.

**Téléphone perdu ?** Tape un code de secours à la place des 6 chiffres. Chacun marche une fois. S'il ne t'en reste plus, contacte l'équipe du serveur.

Ton compte Pedbeq a sa propre double authentification, séparée de celle des comptes de jeu (**Profil → Paramètres → Sécurité**). Son code est demandé quand tu te connectes au launcher.

### Des mises à jour légères et vérifiées

Le launcher télécharge seulement les morceaux qui ont changé, reprend après une coupure et répare un jeu abîmé. Chaque version est signée par le serveur du créateur : une version modifiée en route est refusée.

## Ce que le launcher offre aux créateurs

« Mes serveurs » suit la machine, lance le jeu en local, envoie les nouvelles versions et prévient en cas de panne.

| Suivre le serveur | Envoyer une version |
|---|---|
| <img src="images/creator-general.webp" alt="Mes serveurs, page Général"> | <img src="images/creator-releases.webp" alt="Mes serveurs, page Releases"> |

*Les captures montrent des jeux, des joueurs et des chiffres d'exemple.*

## Sommaire

### Pour les joueurs

| Page | Ce que tu y trouves |
|---|---|
| [Guide du joueur](docs/fr/guide-du-joueur.md) | Installation, compte Pedbeq, points, boutique, votes, Jeux & lots, qualité graphique, vie privée, questions |

### 1. Comprendre et préparer

| Page | Ce que tu y trouves |
|---|---|
| [01 · Comment Pedbeq fonctionne](docs/fr/01-comprendre.md) | Le Hub, le Gateway, le launcher, et qui parle à qui |
| [02 · Par où commencer](docs/fr/02-demarrer.md) | Ce qu'il te faut et la liste des étapes, dans l'ordre |
| [03 · Mettre son Gateway en ligne](docs/fr/03-heberger.md) | Domaine, HTTPS, proxy, Cloudflare |

### 2. Créer son Gateway

| Page | Ce que tu y trouves |
|---|---|
| [04 · Le petit Gateway d'exemple](docs/fr/04-creer-son-gateway.md) | Un serveur qui répond au launcher, sans aucun paquet à installer |
| [05 · Relier le Gateway à Pedbeq](docs/fr/05-relier-au-hub.md) | La clé, le code de liaison et la connexion permanente |
| [06 · Reconnaître les joueurs](docs/fr/06-joueurs-et-sessions.md) | Vérifier un ticket, ouvrir une session |
| [07 · Remplir la page du jeu](docs/fr/07-contenu.md) | Fiche, images, actualités, partage sur Discord, documentation, aide |
| [08 · Les comptes de jeu](docs/fr/08-comptes.md) | Créer, relier, lister les comptes, mot de passe, suppression, bannissement, double authentification |

### 3. Lancer et distribuer le jeu

| Page | Ce que tu y trouves |
|---|---|
| [09 · Lancer le jeu](docs/fr/09-lancer-le-jeu.md) | Arguments, ticket de connexion, Zaap |
| [10 · Publier une version](docs/fr/10-releases.md) | Fiche de lancement, langues du jeu, `.beq-ignore`, découpage, signature |
| [11 · Faire un client web](docs/fr/11-client-web.md) | Un jeu en page web : connexion TCP, fichiers, onglets |
| [12 · Convertir son contenu](docs/fr/12-convertir-le-contenu.md) | D2P, SWF, SWL, polices et vidéos vers des formats web |

### 4. Faire vivre le serveur

| Page | Ce que tu y trouves |
|---|---|
| [13 · La boutique](docs/fr/13-boutique.md) | Catalogue, commandes, paiement, livraison |
| [14 · Votes et classements](docs/fr/14-votes-et-classements.md) | Vote & gagne, récompenses et classements |
| [Jeux & lots](docs/fr/jeux-et-lots.md) | Roue, grattage, jackpot et grand tirage : un exemple complet, les lots, les chances, les règles |
| [15 · Tester avant de publier](docs/fr/15-tester.md) | Essais en local, puis par adresse |
| [16 · Entrer dans l'annuaire](docs/fr/16-publier.md) | Proposer le jeu, états, liens de partage |

### 5. À garder sous la main

| Page | Ce que tu y trouves |
|---|---|
| [17 · Sécurité](docs/fr/17-securite.md) | Ce qui doit rester secret, ce qu'il faut limiter, données des joueurs, sauvegardes |
| [18 · Dépannage et questions](docs/fr/18-depannage.md) | Les erreurs courantes et leur cause |
| [19 · Référence de l'API](docs/fr/19-reference-api.md) | Toutes les routes et tous les messages |
