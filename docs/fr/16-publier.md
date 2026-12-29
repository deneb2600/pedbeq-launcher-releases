# 16 · Entrer dans l'annuaire

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../16-publishing.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Tant que tu n'as rien demandé, ton jeu est un brouillon : il marche, mais « Découvrir » ne le montre pas.

## Avant de demander

- [ ] nom, descriptions, icône et couverture en place ;
- [ ] au moins une version installable ;
- [ ] un lien d'aide ou de contact ;
- [ ] les [tests](15-tester.md) réussis, dont celui avec un ami ;
- [ ] des sauvegardes automatiques.

## Demander

Envoie `submit` par la [connexion permanente](05-relier-au-hub.md#la-connexion-permanente) :

```js
envoyer("submit", {})
```

Dans le manager de Pedbeq, c'est le bouton **Proposer à l'annuaire** de la vue d'ensemble.

L'équipe Pedbeq regarde le jeu, puis le Hub envoie `decision` avec l'état et, en cas de refus, la raison. Tu peux corriger et demander de nouveau. `withdraw` retire la demande, ou le jeu de l'annuaire.

## Les états

| État | Dans Découvrir | Jouable par lien direct |
|---|---|---|
| `draft` : brouillon | Non | Oui, avec un bandeau |
| `pending` : en attente | Non | Oui, avec un bandeau |
| `approved` : publié | **Oui** | Oui |
| `rejected` : refusé | Non | Oui, avec un bandeau |
| `removed` : retiré | Non | Oui, avec un bandeau |
| `banned`, `blacklisted` : bloqué | Non | Non |

`profile-missing` veut dire que la fiche n'est pas encore arrivée : envoie `profile` avant `submit`.

## Partager son jeu

| Lien | Ce qu'il ouvre |
|---|---|
| `pedbeq://g/mon-serveur` | La page du jeu |
| `pedbeq://g/mon-serveur/play` | La page, prête à jouer |
| `pedbeq://s/gateway.monjeu.example` | Un jeu par son adresse, même en brouillon |

Certains sites et messageries bloquent les liens `pedbeq://`. Mets alors un lien vers une page de ton site avec un bouton.

## Après la publication

**Mes serveurs → Notifications** te prévient, même launcher fermé, si le jeu s'arrête, si la machine ne répond plus, si le disque ou la mémoire se remplit, ou si une version est prête.

<img src="../../images/creator-alerts.webp" alt="Les notifications d'un serveur dans Mes serveurs" width="900">

Pour les recevoir avec ton propre Gateway, envoie `alert-watch` après `welcome`, puis `server-alert` quand il se passe quelque chose ([référence](19-reference-api.md#connexion-permanente)).

---

<!-- nav -->
[← 15 · Tester avant de publier](15-tester.md) · [Sommaire](../../README.fr.md#sommaire) · [17 · Sécurité →](17-securite.md)
