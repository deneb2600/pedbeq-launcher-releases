# 02 · Par où commencer

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../02-getting-started.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

## Ce qu'il te faut

- un compte Pedbeq, créé dans le launcher ;
- un serveur de jeu qui fonctionne et un client qui s'y connecte (le type de jeu pris en charge aujourd'hui est « Dofus 2 ») ;
- une machine toujours allumée pour le Gateway, souvent celle du serveur de jeu ;
- un nom de domaine avec HTTPS, par exemple `gateway.monjeu.example` ;
- les droits sur les images et le contenu que tu publies.

Pour les exemples, il faut aussi [Node.js](https://nodejs.org) 22 ou plus récent. Ton vrai Gateway peut être écrit dans n'importe quel langage : seules les réponses comptent.

## Les étapes, dans l'ordre

| | Étape | Page | C'est réussi quand |
|---|---|---|---|
| 1 | Faire répondre le Gateway sur ton PC | [04](04-creer-son-gateway.md) | `/gateway/v1/info` affiche ta fiche |
| 2 | Le mettre en ligne en HTTPS | [03](03-heberger.md) | La même page s'ouvre depuis ton téléphone |
| 3 | Le relier à ton compte Pedbeq | [05](05-relier-au-hub.md) | Le jeu apparaît dans **Mes serveurs** |
| 4 | Reconnaître les joueurs | [06](06-joueurs-et-sessions.md) | L'onglet **Comptes** s'ouvre |
| 5 | Brancher tes comptes de jeu | [08](08-comptes.md) | Un compte créé dans le launcher marche en jeu |
| 6 | Préparer le lancement | [09](09-lancer-le-jeu.md) | Le jeu reçoit ses arguments |
| 7 | Publier une version | [10](10-releases.md) | Un autre PC installe le jeu |
| 8 | Remplir la page | [07](07-contenu.md) | Images et actualités s'affichent |
| 9 | Tester, puis proposer le jeu | [15](15-tester.md), [16](16-publier.md) | Le jeu est dans **Découvrir** |

La [boutique](13-boutique.md), les [votes](14-votes-et-classements.md) et [Jeux & lots](jeux-et-lots.md) sont facultatifs. Ajoute-les quand le reste est stable.

## Quel client choisir ?

| Ton client | Ce que tu fais |
|---|---|
| Un `.exe` Dofus 2 qui parle au Zaap | Garde les arguments par défaut ([page 09](09-lancer-le-jeu.md)) |
| Un programme à toi | Choisis tes arguments et lis `{ticket}` |
| Une page web (HTML, JavaScript) | Lis [Faire un client web](11-client-web.md) : le même jeu marche sur Windows, Mac et Linux |

## Où gérer ton jeu

Dans le launcher : ton profil, puis **Mes serveurs**. Tes jeux y apparaissent dès que la liaison est faite.

<img src="../../images/creator-servers.webp" alt="Mes serveurs, dans le profil du launcher" width="900">

## Et le Gateway sur les captures ?

Cette documentation montre aussi des captures du Gateway de Pedbeq et de son manager. Elles servent d'exemple : le programme complet n'est pas fourni ici, et le tien peut avoir une autre interface, ou aucune. Un fichier de réglages suffit pour débuter.

<img src="../../images/gateway-dashboard.webp" alt="Le tableau de bord du manager d'un Gateway" width="900">

---

<!-- nav -->
[← 01 · Comment Pedbeq fonctionne](01-comprendre.md) · [Sommaire](../../README.fr.md#sommaire) · [03 · Mettre son Gateway en ligne →](03-heberger.md)
