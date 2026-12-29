# 18 · Dépannage et questions

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../18-troubleshooting.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

> Cette page est pour les créateurs. Joueurs : voir le [guide du joueur](guide-du-joueur.md#questions-et-problèmes).

## Mon jeu est « hors ligne »

1. Ouvre `/gateway/v1/health` depuis un autre réseau. Rien ? Le problème est ton domaine, ton pare-feu ou ton proxy ([page 03](03-heberger.md)).
2. Ça répond ? Regarde la [connexion permanente](05-relier-au-hub.md#la-connexion-permanente) dans la console du Gateway.
3. Connecté ? Vérifie que `online` vaut `true` dans `heartbeat` et dans `info`.

## Erreurs fréquentes

| Ce que tu vois | Cause probable | Solution |
|---|---|---|
| `gateway-not-paired` | Liaison pas faite, ou `liaison.json` perdu | [Relier](05-relier-au-hub.md) |
| `clock` | Heure de la machine fausse | Active la synchronisation de l'heure |
| `signature` sur `hello` | Signature en DER | Format `ieee-p1363` |
| `replaced`, en boucle | Deux Gateways avec la même identité | Arrête l'ancien |
| `slug-taken` | Adresse courte déjà prise | Change `slug` |
| `audience` sur un ticket | Mauvais `gameId` | Compare avec `liaison.json` |
| Le launcher dit « introuvable » | `info` rend un autre `gameId` | L'adresse mène à un autre Gateway |
| `release-bad-signature` | Liste changée après la signature, ou autre clé | Refabrique la version |
| `release-unverifiable` | Le launcher n'a pas la clé du Gateway | Relie, puis réessaie |
| `launch-sheet-missing` | Pas de `pedbeq-launch.json` à la racine | [Fiche de lancement](10-releases.md#1-préparer-le-dossier) |
| `launch-sheet-invalid` | JSON faux ou chemin hors du dossier | Vérifie virgules et chemins |
| `launch-program-missing` | Le programme n'est pas dans la version | Regarde `.beq-ignore` |
| `platform-unsupported` | Système absent de la fiche | Ajoute-le, ou c'est voulu |
| Le jeu s'ouvre dans la mauvaise langue, ou sans textes | `languages` absent de la fiche | [Les langues du jeu](10-releases.md#les-langues-du-jeu) |
| Téléchargement qui recommence à zéro | `Range` mal géré | Réponds `206` avec `Content-Range` |
| Page de vérification au lieu du JSON | Cloudflare | Désactive-la sur `/gateway/` |

## Le jeu se lance mais ne se connecte pas

- **Le client affiche l'écran de connexion** : il n'a pas reçu les arguments, ou il ne parle pas au Zaap. Écris les arguments reçus dans un journal, sans le jeton.
- **« Compte invalide »** : le jeton a expiré, a déjà servi, ou ton serveur de jeu ne le demande pas au Gateway.
- **La connexion marche, puis coupe au choix du personnage** : le serveur du monde donne une adresse que le joueur ne peut pas joindre, souvent `127.0.0.1`.

## Mon client web reste noir

- `base: "./"` manque dans Vite.
- Une majuscule est différente dans un nom de fichier (Linux).
- `loading` n'est jamais arrivé à 100.
- L'adresse demandée n'est pas `launch["game.host"]` : la connexion est refusée.

## Questions

**Faut-il donner mes sources à Pedbeq ?** Non. Le Hub ne reçoit que la fiche et l'état du jeu.

**Puis-je écrire mon Gateway en PHP, C#, Go… ?** Oui. Il faut du HTTP, un client WebSocket et ECDSA P-256. En PHP, la connexion permanente demande un petit programme qui reste allumé.

**Puis-je garder mon site et ma boutique actuels ?** Oui. La boutique du launcher est facultative, et un lien vers ton site trouve sa place dans l'aide.

**Mes joueurs doivent-ils recréer un compte ?** Non. Ils ajoutent leur compte existant avec son mot de passe, une seule fois.

**Un même Gateway peut-il servir deux jeux ?** Non : un Gateway, une adresse, un jeu. Lances-en deux, avec deux dossiers et deux adresses.

**Que se passe-t-il si Pedbeq est en panne ?** Les joueurs déjà connus sur leur PC peuvent jouer si tu as fait la [clé de PC](06-joueurs-et-sessions.md#la-clé-de-pc). Ton serveur de jeu, lui, ne dépend pas de Pedbeq.

---

<!-- nav -->
[← 17 · Sécurité](17-securite.md) · [Sommaire](../../README.fr.md#sommaire) · [19 · Référence de l'API →](19-reference-api.md)
