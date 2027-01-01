# Guide du joueur

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../player-guide.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Installer le launcher, créer ton compte, choisir la bonne qualité, et quoi faire quand quelque chose ne va pas.

- [Installer le launcher](#installer-le-launcher)
- [Ton compte Pedbeq](#ton-compte-pedbeq)
- [Points, niveaux et badges](#points-niveaux-et-badges)
- [Jouer avec plusieurs comptes](#jouer-avec-plusieurs-comptes)
- [Boutique](#boutique)
- [Vote & gagne](#vote--gagne)
- [Jeux & lots](#jeux--lots)
- [Qualité graphique et réglages](#qualité-graphique-et-réglages)
- [Vie privée et signalements](#vie-privée-et-signalements)
- [Questions et problèmes](#questions-et-problèmes)

## Installer le launcher

Il est gratuit. Il te faut Windows 10 ou 11, macOS 12 ou plus récent, ou un Linux 64 bits.

| Ton ordinateur | Fichier |
|---|---|
| Windows | [PedbeqLauncher-Setup.exe](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-Setup.exe) |
| Mac avec une puce Apple (M1 ou plus récent) | [PedbeqLauncher-mac-arm64.dmg](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-mac-arm64.dmg) |
| Mac avec un processeur Intel | [PedbeqLauncher-mac-x64.dmg](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-mac-x64.dmg) |
| Debian, Ubuntu, Linux Mint | [PedbeqLauncher-linux-x86_64.deb](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-linux-x86_64.deb) |
| Fedora, openSUSE, RHEL | [PedbeqLauncher-linux-x86_64.rpm](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-linux-x86_64.rpm) |
| Un autre Linux | [PedbeqLauncher-linux-x86_64.AppImage](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-linux-x86_64.AppImage) |

Tu ne sais pas quel Mac tu as ? Ouvre le menu Pomme, puis **À propos de ce Mac** : il affiche « Puce » ou « Processeur Intel ».

> **Ton système va t'avertir la première fois.** Le launcher n'a pas encore de certificat d'éditeur payant chez Microsoft ou Apple. Télécharge-le seulement depuis cette page ou depuis [pedbeq.com](https://pedbeq.com).

### Windows

1. Double-clique sur `PedbeqLauncher-Setup.exe`.
2. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Le launcher s'installe sans question ni droits administrateur, puis s'ouvre.

### Mac

1. Ouvre le fichier `.dmg` et glisse Pedbeq Launcher sur le dossier **Applications**.
2. Ouvre-le. macOS bloque le premier lancement : clique sur **Terminé**.
3. Ouvre **Réglages Système → Confidentialité et sécurité**, descends en bas et clique sur **Ouvrir quand même**.

Si macOS dit que l'app est « endommagée », c'est toujours ce même blocage. Lance ceci dans le Terminal, puis rouvre le launcher :

```sh
xattr -cr "/Applications/Pedbeq Launcher.app"
```

### Linux

Dans le dossier du fichier téléchargé :

```sh
# Debian, Ubuntu, Linux Mint
sudo apt install ./PedbeqLauncher-linux-x86_64.deb

# Fedora, RHEL (sur openSUSE : zypper install)
sudo dnf install ./PedbeqLauncher-linux-x86_64.rpm

# AppImage : rien à installer
chmod +x PedbeqLauncher-linux-x86_64.AppImage
./PedbeqLauncher-linux-x86_64.AppImage
```

Si l'AppImage ne s'ouvre pas, installe `libfuse2` (`libfuse2t64` sur Ubuntu 24.04).

### Mises à jour

| Système | Ce qui se passe |
|---|---|
| Windows | Le launcher télécharge sa mise à jour, te prévient si un jeu est ouvert, puis redémarre tout seul |
| Mac et Linux | Il te prévient et ouvre le téléchargement. Installe la nouvelle version comme la première fois |

Les jeux se mettent à jour à part, et seuls les morceaux qui ont changé sont téléchargés.

### Désinstaller

- **Windows** : Paramètres → Applications → Pedbeq Launcher → Désinstaller.
- **Mac** : glisse Pedbeq Launcher du dossier Applications vers la Corbeille.
- **Linux** : supprime l'AppImage, ou `sudo apt remove pedbeq-launcher`, ou `sudo dnf remove pedbeq-launcher`.

Pour libérer de la place, désinstalle d'abord tes jeux, depuis les paramètres de chaque jeu.

## Ton compte Pedbeq

Il y a deux sortes de comptes. Les confondre est l'erreur la plus courante.

| | Compte Pedbeq | Compte de jeu |
|---|---|---|
| Sert à | Entrer dans le launcher, chat, amis, profil | Jouer sur un serveur |
| Combien | Un seul pour tout | Un ou plusieurs par serveur |
| Qui le garde | Pedbeq | L'équipe de ce serveur |
| Où | Le premier écran du launcher | L'onglet **Comptes** du jeu |

### Le créer

**Avec un e-mail :** choisis un pseudo et un mot de passe d'au moins 8 caractères, puis tape le code à 6 chiffres reçu. Il marche 15 minutes, et tu peux en demander un autre après une minute. Les adresses jetables sont refusées.

**Avec Google ou Discord :** un clic, sans mot de passe. Ton pseudo est fait avec le prénom que tu as là-bas ; tu peux le changer dans **Profil → Paramètres → Profil**, une fois tous les 30 jours.

Si ton e-mail a déjà un compte Pedbeq, entre d'abord avec ton mot de passe, puis lie Google ou Discord dans les paramètres de sécurité.

### Le protéger

Tout est dans **Profil → Paramètres → Sécurité**.

<img src="../../images/launcher-security.webp" alt="Les paramètres de sécurité d'un compte Pedbeq" width="900">

- **Double authentification** : un code de ton téléphone en plus du mot de passe. Garde les 8 codes de secours ailleurs que sur ton PC.
- **Méthodes de connexion** : lie Google ou Discord. Il te faut toujours au moins une méthode.
- **Mot de passe** : le changer déconnecte tes autres appareils.

Dans **Sessions**, tu vois chaque appareil connecté et tu peux déconnecter ceux que tu ne reconnais pas.

Les comptes de jeu ont leur propre double authentification : [voir la page de présentation](../../README.fr.md#la-double-authentification-pour-chaque-compte-de-jeu).

### Mot de passe oublié

1. Sur l'écran de connexion, clique sur **Mot de passe oublié ?**
2. Tape ton e-mail, puis le code reçu. Si la double authentification est activée, son code est demandé aussi.
3. Choisis un nouveau mot de passe. Tous tes appareils sont déconnectés.

**Tu n'as plus accès à ton e-mail ?** Si la double authentification est activée, ton pseudo et un code de secours suffisent.

### Le supprimer

**Profil → Paramètres → Sécurité → Supprimer le compte.** Il est effacé après 7 jours ; d'ici là, tu peux annuler.

- Ton profil, tes points, badges, cosmétiques, amis et connexions liées sont effacés. Les messages que tu as écrits dans le chat restent, sous un nom anonyme.
- Si tu as créé un jeu encore publié, retire-le d'abord.
- **Tes comptes de jeu ne sont pas supprimés** : ils sont chez chaque serveur. Supprime-les avant, dans l'onglet **Comptes** de chaque jeu, tant que tu peux encore entrer.

## Points, niveaux et badges

Ton compte Pedbeq gagne des points, les mêmes pour tous les serveurs :

- en ouvrant Pedbeq chaque jour ;
- en jouant ;
- en parlant dans le chat ;
- en votant pour Pedbeq ;
- en invitant un joueur, quand il atteint le niveau 2.

**Profil → Mes points** montre combien chacun rapporte, et la limite par jour quand il y en a une. Les points font monter ton niveau et ta place au classement. Ils se dépensent aussi en **cosmétiques** pour ton profil : dépenser ne fait pas baisser ton niveau.

Les **badges** récompensent ce que tu fais. **Mes badges** dit comment obtenir ceux qui te manquent.

Pendant les fêtes, un petit village décore la page Pedbeq : chaque maison est un joueur en ligne. Un bouton le cache.

## Jouer avec plusieurs comptes

Lance un deuxième compte depuis l'onglet **Comptes** : il s'ouvre dans un nouvel onglet de la même fenêtre. Tu peux mettre deux onglets côte à côte, ou en sortir un dans sa propre fenêtre.

Chaque serveur fixe le nombre de comptes ouverts en même temps. Si tu l'atteins, ferme un compte avant d'en ouvrir un autre.

## Boutique

Chaque serveur choisit ce qu'il ouvre : si l'onglet **Boutique**, **Vote & gagne** ou **Jeux & lots** n'est pas là, ce n'est pas un problème de ton launcher.

- **Chercher** : tape un nom dans la barre de recherche, au-dessus des catégories. Seuls les articles trouvés s'affichent. Un serveur peut retirer cette barre.
- **Un article** : clique dessus pour voir ce qu'il contient avant de payer.
- **Deux prix** : certains articles se paient en argent ou avec la monnaie du jeu. Tu choisis en achetant.
- **Payer** : selon le serveur, par carte bancaire, Google Pay, Apple Pay ou PayPal. Le paiement s'ouvre dans ton navigateur, puis le launcher se met à jour tout seul.
- **Un badge de couleurs** : l'objet prend les couleurs de ton personnage.

Tes commandes sont dans **Profil → Mes achats**.

## Vote & gagne

1. Choisis le compte de jeu qui reçoit la récompense.
2. Clique sur **Voter** : le site de vote s'ouvre dans ton navigateur. S'il demande un code, il est déjà copié : colle-le.
3. Reviens dans le launcher. Ton vote est vérifié et la récompense part sur ton compte.

Un compte à rebours dit quand tu peux revoter. Selon le serveur, tu trouves aussi :

| | Ce que c'est |
|---|---|
| **Coffre surprise** | Une récompense tirée au hasard, à ouvrir après ton vote |
| **Série** | Voter plusieurs jours d'affilée donne des récompenses en plus. Un **bouclier** sauve ta série si tu rates un jour |
| **Objectif du serveur** | Les votes de tous les joueurs s'additionnent : chaque palier récompense ceux qui ont assez voté, avec leur vote suivant |
| **Podium du mois** | Les meilleurs votants du mois gagnent un prix, donné avec leur premier vote du mois suivant |

## Jeux & lots

Quatre jeux où tu dépenses des **tickets** pour gagner des lots dans le jeu.

<img src="../../images/launcher-lottery.webp" alt="L'onglet Jeux & lots : la roue, les lots et leurs chances" width="900">

### Comment jouer

1. **Gagne des tickets** en votant pour ce serveur. Le bouton **Voter**, en haut, dit combien un vote en donne.
2. **Choisis le compte de jeu** qui reçoit les lots.
3. **Choisis un jeu** et regarde la liste **Les lots** : chaque lot y est avec sa chance.
4. **Joue.** Ton lot part aussitôt sur le compte choisi.

| Jeu | Prix | Comment gagner |
|---|---|---|
| **La roue** | 1 ticket | Clique au centre. Chaque part a la taille de la vraie chance |
| **Grattage** | 1 ticket | Gratte avec la souris, ou clique sur **Tout gratter**. Trois images pareilles : tu gagnes ce lot |
| **Jackpot** | 1 tour | Échange des tickets contre des tours, puis tire le levier. Trois images pareilles sur la ligne dorée : tu gagnes |
| **Grand tirage** | 1 ticket par chance | Un lot et un seul gagnant chaque semaine. Mets plusieurs tickets pour augmenter tes chances, jusqu'à la limite affichée |

Plus tu prends de tours de jackpot à la fois, plus tu en reçois : chez Arcana, 1 ticket en donne 2, 5 tickets en donnent 11 et 10 tickets en donnent 23.

### Ce que tu peux voir

| À l'écran | Ce que ça veut dire |
|---|---|
| **1 ticket offert**, **1 tour gratuit** | Pas de lot, mais ce que tu as joué t'est rendu |
| **Aucun gain** | Perdu cette fois |
| **Épuisé** | Ce lot a déjà été assez gagné pour le moment. Il peut revenir |
| Un cadeau en haut de l'onglet | L'équipe du serveur t'offre des tickets. Il se prend une fois |
| « Ton lot est gardé » | Le serveur de jeu ne répond pas. Ton lot arrivera tout seul, tu n'as rien à faire |

### Retrouver ses gains

**Profil → Mes gains** garde tes lots, tes cadeaux et tes récompenses de vote. **Livré** : c'est sur ton compte de jeu. **En attente** : ça va arriver.

### Les questions courantes

**Est-ce que mon PC ou ma façon de jouer change le résultat ?** Non. Le serveur tire le résultat avant l'animation. Tirer le levier plus fort ou cliquer au bon moment ne change rien.

**Je n'ai pas gagné depuis longtemps, ma chance augmente ?** Non. Chaque tour est indépendant, et 1 % ne veut pas dire « un lot tous les 100 tours ».

**Puis-je acheter des tickets ?** Non, ils se gagnent en votant ou se reçoivent en cadeau.

**Mes tickets marchent-ils sur un autre serveur ?** Non, chaque serveur a les siens. Ils sont liés à ton compte Pedbeq : tous tes comptes de jeu de ce serveur les partagent.

**J'ai gagné le grand tirage, que dois-je faire ?** Rien : le lot part sur le compte choisi quand tu as mis tes tickets.

**Mon lot n'arrive pas.** Regarde **Mes gains**. S'il est marqué **Livré** mais que tu ne le trouves pas, contacte l'équipe de ce serveur avec le nom du lot et l'heure.

### Les points rouges

Un point rouge montre ce qui est nouveau ou ce qui t'attend, par exemple un vote possible ou un cadeau.

## Qualité graphique et réglages

Au premier démarrage, le launcher regarde ton PC et te conseille une qualité.

<img src="../../images/launcher-quality.webp" alt="Choisir la qualité graphique" width="900">

| Choix | Pour | Ce qu'il fait |
|---|---|---|
| **Petit PC** | 4 Go de RAM ou moins, carte intégrée ou ancienne | La fluidité d'abord : sans animations ni effets lourds |
| **PC moyen** | 8 Go de RAM, carte récente | Les animations, sans les effets les plus lourds |
| **Gros PC** | 16 Go de RAM ou plus, carte graphique puissante | Tous les effets |

- **Pour tout** : **Paramètres → Qualité graphique → Changer**.
- **Pour un seul jeu** : les paramètres de ce jeu, page **Graphismes**.
- Le changement s'applique au prochain lancement du jeu. Un jeu peut ignorer ce choix si son créateur ne l'a pas prévu.
- Sur un PC avec deux cartes graphiques, la même fenêtre permet de choisir celle des jeux.

D'autres réglages utiles :

| Réglage | Utilité |
|---|---|
| **Langue** | Celle du launcher, et celle du jeu s'il l'a |
| **Vitesse de téléchargement** | Maximale, jusqu'à 5 Mo/s, ou jusqu'à 1,5 Mo/s pour garder la connexion libre |
| **Mode performance**, **Réduire les animations** | Une interface plus légère |
| **Dossier des jeux** | Où s'installent les nouveaux jeux |

## Vie privée et signalements

### Ce que les autres voient

| Tu veux | Où |
|---|---|
| Apparaître hors ligne pour les autres | **Profil → Paramètres → Social**, statut **Hors ligne** |
| Cacher tes jeux | Même page, **Masquer « Mes jeux » sur mon profil** |
| Choisir ce que montre Discord | **Profil → Paramètres → Présence Discord** |
| Ne plus voir de notification en jouant | **Profil → Paramètres → Notifications**, **Ne pas déranger pendant que je joue** |

### Ce qu'un serveur reçoit

Quand tu ouvres un jeu, son serveur reçoit ton pseudo Pedbeq et un identifiant. Il ne reçoit **ni** ton e-mail **ni** ton mot de passe Pedbeq. Comme tout site que tu visites, il voit ton adresse IP.

Le mot de passe du compte de jeu, lui, va à ce serveur. **Prends un mot de passe différent sur chaque serveur**, et jamais celui de Pedbeq.

### Bloquer ou signaler

| | Comment |
|---|---|
| Un message | Ouvre son menu, puis **Signaler**. Une copie du message part à l'équipe Pedbeq |
| Une personne | Ouvre le menu sur son nom, puis **Signaler** ou **Bloquer**. Bloquer arrête les messages privés entre vous |
| Un jeu | Sur sa page, **Signaler ce jeu**. Une fois par jour et par jeu |

<img src="../../images/launcher-report.webp" alt="Signaler un jeu" width="900">

Explique en quelques mots ce qui s'est passé : un signalement précis est mieux traité. Le créateur du jeu apprend que son jeu a été signalé et pourquoi, pas par qui.

Pour un problème **dans** un jeu (triche, insultes, objet perdu), contacte l'équipe de ce serveur, dans son onglet **Aide & FAQ**. Pedbeq ne voit pas ce qui s'y passe.

## Questions et problèmes

**Je ne reçois pas le code par e-mail.** Regarde dans tes spams et vérifie l'adresse. Après une minute, demande un autre code : le précédent ne marche alors plus.

**J'ai oublié le mot de passe d'un compte de jeu.** Contacte l'équipe de ce serveur : Pedbeq ne connaît pas ce mot de passe. Tu peux toujours cliquer sur **Jouer** si le compte est déjà dans ton launcher.

**Un jeu affiche « Indisponible ».** Son créateur ne l'a pas publié pour ton système. Passe la souris sur le bouton pour voir lequel manque.

**Le téléchargement s'est arrêté.** Clique sur **Reprendre** : il continue où il en était. Vérifie aussi la place libre sur ton disque.

**Le jeu se ferme au démarrage.** Ouvre les paramètres du jeu et clique sur **Réparer** : chaque fichier est contrôlé, et seuls ceux qui sont abîmés sont retéléchargés. S'il se ferme encore, essaie une qualité plus basse.

**Le jeu est lent.** Choisis une qualité plus basse pour ce jeu, et regarde quelle carte graphique il utilise.

**Le jeu est hors ligne ou en maintenance.** Son équipe l'a arrêté ou y travaille : tu pourras jouer à son retour. Regarde les actualités du jeu ou son Discord.

**J'ai payé et je n'ai rien reçu.** Regarde **Profil → Mes achats**. L'argent va au créateur du jeu, pas à Pedbeq : contacte l'équipe de ce serveur avec la date et le nom de l'article.

**Je ne trouve pas un serveur dans Découvrir.** Il n'est peut-être pas dans l'annuaire. Demande à son équipe son adresse ou son lien `pedbeq://`.

**Un serveur m'a banni.** La raison est affichée sur la page du jeu. Seule l'équipe de ce serveur peut lever le bannissement ; tes autres jeux ne sont pas touchés.

**L'alerte de mon antivirus ou de Windows est-elle normale ?** Celle qui parle d'éditeur inconnu, oui. Si ton antivirus nomme une menace précise, ne force pas : supprime le fichier et retélécharge-le depuis la page officielle.

---

[← Présentation et sommaire](../../README.fr.md#sommaire)
