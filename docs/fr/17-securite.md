# 17 · Sécurité

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../17-security.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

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
joueurs.json
bans.json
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
- Demande le mot de passe actuel avant de [le changer ou de supprimer le compte](08-comptes.md#changer-le-mot-de-passe-supprimer-le-compte).
- Propose la [double authentification](08-comptes.md#la-double-authentification) sur les comptes de jeu, et exige-la de ton équipe.

## L'administration

- Protège ton interface d'administration avec la double authentification.
- N'expose jamais la base de données ni les ports internes sur Internet.
- Note chaque action sensible : qui, quoi, quand.
- Donne à chaque programme son propre utilisateur SQL, avec le minimum de droits.

## Les tickets

Les [six vérifications](06-joueurs-et-sessions.md#les-six-vérifications) sont la porte d'entrée de ton jeu. Teste-les avec de faux tickets : mauvaise signature, autre jeu, ticket expiré, ticket utilisé deux fois. Les quatre doivent donner `401`.

## Les données de tes joueurs

Pedbeq te donne un identifiant et un pseudo pour chaque joueur, jamais son e-mail ni son mot de passe Pedbeq. Tout le reste, c'est **toi** qui le récoltes : tu en es donc responsable.

| Ce que tu gardes sans doute | Conseil |
|---|---|
| Identifiant Pedbeq, pseudo, comptes de jeu | Nécessaires pour jouer |
| Mots de passe | Seulement leur empreinte |
| Adresses IP | Utiles contre les abus. Efface-les après un temps, 30 à 90 jours par exemple |
| Messages du chat, journaux | Pareil. Jamais un jeton ni un mot de passe dans un journal |
| Commandes de la boutique | La loi de ton pays demande souvent de les garder plusieurs années |
| Secrets de double authentification, clés de paiement | Chiffrés, avec la clé en dehors de la base |

- **Récolte peu.** Une donnée que tu n'as pas ne peut pas être volée.
- **Dis-le.** Dans ta documentation, écris ce que tu gardes, pourquoi, combien de temps, et comment te contacter.
- **Limite l'accès.** Un modérateur n'a pas besoin de voir les adresses IP ni les commandes.
- **Réponds aux demandes de suppression.** Vérifie qui demande, supprime les comptes de jeu, puis le lien, les adresses IP et les messages. Garde seulement ce que la loi demande.
- **En cas de fuite** : ferme la porte, change les secrets, puis préviens tes joueurs vite et honnêtement.

> La suppression d'un compte Pedbeq ne supprime rien sur ton serveur. Et `forget-players` veut seulement dire « ferme leurs sessions » : ce n'est pas une demande de suppression.

Si tu as des joueurs en Europe, le RGPD s'applique, même à un serveur gratuit. Cette page n'est pas un conseil juridique.

## Sauvegardes

Une sauvegarde par jour au minimum, avec une copie sur **une autre machine**. Ce script pour un serveur Linux fait tout :

```bash
#!/usr/bin/env bash
# fichier : sauvegarde.sh
set -euo pipefail   # la moindre erreur arrête tout : jamais une moitié de sauvegarde prise pour une bonne
umask 077           # fichiers lisibles par cet utilisateur seulement

GATEWAY=${GATEWAY:-/opt/monjeu/gateway}
DATABASE=${DATABASE:-monjeu}
FOLDER=${FOLDER:-/var/backups/monjeu}
REMOTE=${REMOTE:-offsite:monjeu-backups}      # une destination créée avec « rclone config »
KEY=${KEY:-/root/backup-key.txt}
DAYS=${DAYS:-14}

name=$(date +%Y-%m-%d_%H%M).tar.gz.enc
work=$(mktemp -d)
trap 'rm -rf "$work"' EXIT
mkdir -p "$FOLDER"

# 1. La base, sans arrêter le jeu (tables InnoDB), puis le Gateway sans les gros fichiers du client
mysqldump --single-transaction --routines --events "$DATABASE" > "$work/database.sql"
tar -C "$GATEWAY" --exclude=./stockage/paquets -cf "$work/gateway.tar" .

# 2. Compressé et chiffré, puis relu : un fichier qu'on ne peut pas ouvrir n'est pas une sauvegarde
tar -C "$work" -cz database.sql gateway.tar | openssl enc -aes-256-cbc -pbkdf2 -iter 600000 -salt -pass "file:$KEY" -out "$work/$name"
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -pass "file:$KEY" -in "$work/$name" | tar -tz > /dev/null
mv "$work/$name" "$FOLDER/$name"

# 3. Une copie ailleurs, puis les anciennes d'ici partent
rclone copy "$FOLDER/$name" "$REMOTE"
find "$FOLDER" -name '*.tar.gz.enc' -mtime +"$DAYS" -delete
echo "OK $name"
```

### L'installer

```sh
sudo sh -c 'umask 077; openssl rand -hex 32 > /root/backup-key.txt'   # 1. la clé de chiffrement
sudo rclone config                                                    # 2. la destination distante
sudo install -m 700 sauvegarde.sh /usr/local/bin/sauvegarde.sh
sudo /usr/local/bin/sauvegarde.sh                                     # 3. un premier essai à la main
echo '15 4 * * * root /usr/local/bin/sauvegarde.sh' | sudo tee /etc/cron.d/monjeu-sauvegarde   # 4. chaque nuit à 4 h 15
```

- **Copie la clé ailleurs**, par exemple dans ton gestionnaire de mots de passe. Si le serveur disparaît avec elle, tes sauvegardes ne s'ouvrent plus.
- Mets l'accès à la base dans `/root/.my.cnf` (section `[mysqldump]`), jamais dans la commande : les autres utilisateurs de la machine pourraient le voir.
- Avec MariaDB, la commande s'appelle parfois `mariadb-dump`.
- Le script ne nettoie pas la destination distante. Mets-y une règle d'expiration, par exemple 60 jours.
- Les fichiers du client sont laissés de côté car ils sont gros : garde le dossier d'origine du jeu, et [refabrique la version](10-releases.md) avec.

### Restaurer, avant d'en avoir besoin

Tant que tu ne l'as pas fait, tu ne sais pas si elle marche. Une fois par mois, dans une base de **test** :

```sh
mkdir restauration
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -pass file:/root/backup-key.txt -in 2026-12-28_0415.tar.gz.enc | tar -xz -C restauration
mysql -e "CREATE DATABASE test_restauration"
mysql test_restauration < restauration/database.sql
```

Regarde la date du dernier personnage créé, puis supprime la base de test et le dossier `restauration` : ils contiennent tout. Vérifie aussi de temps en temps que le fichier de la nuit est bien arrivé : une sauvegarde arrêtée depuis trois mois ne fait aucun bruit.

---

<!-- nav -->
[← 16 · Entrer dans l'annuaire](16-publier.md) · [Sommaire](../../README.fr.md#sommaire) · [18 · Dépannage et questions →](18-depannage.md)
