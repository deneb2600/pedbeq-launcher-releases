# 15 · Tester avant de publier

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../15-testing.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Teste dans cet ordre. Chaque étape vérifie une seule chose, donc une panne est facile à situer.

## 1. Le Gateway tout seul

```sh
curl http://127.0.0.1:8080/gateway/v1/health
curl http://127.0.0.1:8080/gateway/v1/info
```

Vérifie aussi un refus : `GET accounts` sans jeton doit répondre `401`, et une route inventée `404`.

## 2. Le jeu tout seul, en local

Dans le launcher, **Mes serveurs → ton jeu → Jeu local** lance ton dossier de travail sur le serveur de ton PC. Rien n'est publié et personne d'autre ne le voit.

<img src="../../images/creator-local.webp" alt="La page Jeu local de Mes serveurs" width="900">

1. Choisis le dossier du jeu.
2. Écris l'adresse du serveur, par exemple `127.0.0.1:5555`, puis clique sur **Tester**.
3. Clique sur **Lancer en local**.

| Réponse du test | Sens |
|---|---|
| Connecté | Le serveur a répondu et parlé en premier, comme un serveur Dofus |
| Quelque chose répond, mais pas le serveur du jeu | Mauvais port, ou serveur encore en démarrage |
| Aucun serveur | Ton serveur de jeu n'est pas lancé |
| Pas de réponse | Pare-feu ou mauvaise adresse |

## 3. Le Gateway en ligne

Depuis un autre réseau, ouvre `https://…/gateway/v1/info`. `gameId` ne doit plus être `null`.

## 4. Tout le parcours, comme un joueur

Ton jeu est encore en brouillon, mais il s'ouvre par son adresse : **Découvrir**, puis écris l'adresse du Gateway et clique sur **Ouvrir par adresse**. Un bandeau rappelle qu'il n'est pas dans l'annuaire.

Demande à un ami, sur un PC qui n'a jamais eu ton jeu :

- [ ] ouvrir la page, voir les images et les textes ;
- [ ] créer un compte de jeu ;
- [ ] ajouter un compte qui existait déjà ;
- [ ] installer le jeu depuis zéro ;
- [ ] jouer, fermer, rejouer ;
- [ ] ouvrir deux comptes en même temps.

Si tu les as ouverts :

- [ ] boutique : acheter avec les clés de test, recevoir l'objet une seule fois ;
- [ ] votes : voter, recevoir la récompense, puis voir le compte à rebours ;
- [ ] Jeux & lots : suivre [sa propre liste](jeux-et-lots.md#avant-douvrir).

## 5. Une mise à jour

- [ ] change un petit fichier, publie, vérifie que le téléchargement est petit ;
- [ ] coupe Internet pendant le téléchargement, puis reprends ;
- [ ] abîme un fichier installé, puis utilise **Réparer** ;
- [ ] retire la version et vérifie que la précédente revient.

## 6. Les pannes

- [ ] redémarre le Gateway pendant qu'un joueur a la page ouverte : elle doit revenir seule ;
- [ ] arrête le serveur de jeu : la page doit dire « hors ligne » ;
- [ ] mets le jeu en maintenance : **Jouer** doit être bloqué ;
- [ ] vérifie que ta sauvegarde se restaure vraiment, sur une autre machine.

---

<!-- nav -->
[← Jeux & lots](jeux-et-lots.md) · [Sommaire](../../README.fr.md#sommaire) · [16 · Entrer dans l'annuaire →](16-publier.md)
