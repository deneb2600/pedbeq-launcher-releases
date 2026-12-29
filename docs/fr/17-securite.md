# 17 · Sécurité

[English](../17-security.md) · **Français**

## Ce qui doit rester secret

| Élément | Si quelqu'un l'obtient |
|---|---|
| `gateway-key.pem` | Il se fait passer pour ton Gateway et signe des versions à ta place |
| Clés PayPal et Stripe, secrets de webhook | Il crée de faux paiements ou des remboursements |
| Mots de passe de la base | Il lit et change tout |
| Sauvegardes | La même chose que la base |

Ajoute-les à ton `.gitignore` **avant** ton premier commit :

```gitignore
gateway-key.pem
liaison.json
.env
stockage/
*.sql
```

Un secret envoyé une fois sur GitHub est perdu, même supprimé ensuite : change-le.

**Si ta clé de Gateway est volée** : arrête le Gateway, supprime `gateway-key.pem`, puis [relie de nouveau](05-relier-au-hub.md) à la même adresse. Une nouvelle clé remplace l'ancienne, qui est refusée. Refabrique ensuite ta version, pour la signer avec la nouvelle clé.

## Sur chaque route

- [ ] vérifie la session, puis **à qui appartient** le compte demandé ;
- [ ] limite la taille du corps reçu ;
- [ ] utilise des requêtes SQL préparées, jamais un texte assemblé ;
- [ ] ne rends jamais une erreur interne telle quelle : elle peut montrer un chemin ou une requête.

## Limiter les essais

| Action | Limite de départ raisonnable |
|---|---|
| Mot de passe d'un compte de jeu | 5 essais en 10 minutes, par compte **et** par adresse IP |
| Code de double authentification d'un compte de jeu | 5 mauvais codes en 10 minutes, par compte |
| Création de compte | 5 par heure et par adresse IP |
| Tickets refusés | 20 en 10 minutes par adresse IP |

Une limite par adresse seulement ne suffit pas : un attaquant en a beaucoup. Et rends le même message pour « compte inconnu » et « mauvais mot de passe ».

## Mots de passe

- Hache avec scrypt, bcrypt ou Argon2. MD5 et SHA-1 seuls ne protègent pas.
- Ne les écris jamais dans un journal, même pendant un essai.
- Propose la [double authentification](08-comptes.md#la-double-authentification) sur les comptes de jeu, et exige-la de ton équipe.

## L'administration

- Protège ton interface d'administration avec la double authentification.
- N'expose jamais la base de données ni les ports internes sur Internet.
- Note chaque action sensible : qui, quoi, quand.
- Donne à chaque programme son propre utilisateur SQL, avec le minimum de droits.

## Les tickets

Les [six vérifications](06-joueurs-et-sessions.md#les-six-vérifications) sont la porte d'entrée de ton jeu. Teste-les avec de faux tickets : mauvaise signature, autre jeu, ticket expiré, ticket utilisé deux fois. Les quatre doivent donner `401`.

## Sauvegardes

Une sauvegarde par jour au minimum, dont une copie sur **une autre machine**. Restaure-en une de temps en temps : tant que tu ne l'as pas fait, tu ne sais pas si elle marche.

---

<!-- nav -->
[← 16 · Entrer dans l'annuaire](16-publier.md) · [Sommaire](../../README.fr.md#sommaire) · [18 · Dépannage et questions →](18-depannage.md)
